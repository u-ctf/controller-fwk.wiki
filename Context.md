# Context: Concurrency-Safe Resource Management

The Context component is the heart of how the Controller Framework handles your custom resources safely. Think of it as a smart wrapper that not only gives you access to your custom resource, but also handles all the tricky concurrency and status patching logic that Kubernetes controllers need.

## Why Context Exists

Building Kubernetes controllers properly is harder than it looks. You're dealing with concurrent reconciliation loops, complex status patching requirements, and the need to share data between different steps in your reconciliation process.

**The concurrency problem** is real, multiple reconciliation requests can be running at the same time for different resources, and even for the same resource in some cases. Without careful management, you end up with race conditions where one reconciliation overwrites changes from another, or worse, corrupts the resource state entirely.

**Status patching** is another headache. Kubernetes wants you to patch the status subresource rather than just updating the whole object, which means you need to track what the resource looked like originally versus what changes you've made. Getting this wrong leads to lost status updates or conflicts with other controllers.

**Sharing data between steps** becomes essential as your controller grows more sophisticated. Maybe you need to validate something with an external API in one step, then use that validation result in three other steps. Without a clean way to pass data around, you end up with messy global variables or repeated expensive operations.

## How Context Solves These Problems

The Framework's Context handles all of this complexity behind the scenes. When you call `ctx.GetCustomResource()`, you're getting concurrency-safe access to your resource without worrying about concurrent modifications. The Context automatically tracks the original "clean" state of your resource so that when you're ready to update the status, it can generate the perfect patch for you. And if you need to share data between steps, Context provides a type-safe way to do that without breaking the abstraction.

## Architecture Overview

```go
type Context[K client.Object] interface {
    context.Context                    // Standard Go context
    ImplementsCustomResource[K]        // Custom resource management
}

type ContextWithData[K client.Object, D any] struct {
    Context[K]                         // All Context functionality
    data D
}

func (c *ContextWithData[K, D]) Data() D {
    return c.data
}
```

The Context wraps a standard Go `context.Context` and embeds `CustomResource[K]` for resource management. When you need additional data, `ContextWithData` extends this with type-safe access to your custom data through the `Data()` method.

## Fully Generic Design

The Framework now uses a fully generic approach where both the custom resource type `K` and the data type `D` are carried through the type system. This means that when you create a `ContextWithData[*MyResource, *MyDataType]`, every function that accepts this context gets complete compile-time type safety for both the resource and the data.

Unlike the previous design that required runtime type conversions, the new approach gives you direct access to your typed data without any reflection or type assertions. When you call `ctx.Data()`, you get back exactly the type you specified, and the compiler enforces this throughout your entire reconciliation pipeline.

## Type Alias Recommendation

Using the full generic types everywhere is possible, but it's highly encouraged to define type aliases in your API package to simplify usage throughout your codebase. You can define three key alias types that make working with the Framework much cleaner:

```go
// In your api/v1/types.go or similar
package v1

import ctrlfwk "github.com/u-ctf/controller-fwk"

// MyAppContext is the context type used for MyApp controllers
// This is an alias to simplify usage in other packages
type MyAppContext = *ctrlfwk.ContextWithData[*MyApp, *MyAppData]

// MyAppDependency is the dependency type used for MyApp controllers
// This is an alias to simplify usage in other packages
type MyAppDependency = ctrlfwk.GenericDependency[*MyApp, MyAppContext]

// MyAppResource is the resource type used for MyApp controllers
// This is an alias to simplify usage in other packages
type MyAppResource = ctrlfwk.GenericResource[*MyApp, MyAppContext]
```

With these aliases, you can write clean, readable code throughout your controller:

```go
func (r *MyAppReconciler) GetResources(ctx MyAppContext, req ctrl.Request) ([]MyAppResource, error) {
    // Clean, typed access to both resource and data
    myApp := ctx.GetCustomResource()
    myData := ctx.Data()
    
    // Your logic here...
}

func validateStep() ctrlfwk.Step[*MyApp] {
    return ctrlfwk.Step[*MyApp]{
        Name: "validate",
        Step: func(ctx MyAppContext, logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            // Direct typed access - no conversions needed
            resource := ctx.GetCustomResource()
            data := ctx.Data()
            
            // Your validation logic...
        },
    }
}
```

## Starting Simple: Basic Context Usage

Most controllers start simple, and Context makes that easy. When you create a new Framework context from your standard Go context, you're getting all the concurrency safety and status patching capabilities without any additional complexity.

```go
func (reconciler *WebAppReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // Create framework context from standard Go context
    fwkCtx := ctrlfwk.NewContext[*appsv1alpha1.WebApp](ctx, reconciler)
    
    // Use in stepper
    stepper := ctrlfwk.NewStepperFor(fwkCtx, logger).
        WithStep(ctrlfwk.NewFindControllerCustomResourceStep(fwkCtx, reconciler)).
        WithStep(myCustomStep()).
        Build()
    
    return stepper.Execute(fwkCtx, req)
}
```

Once you have a Framework context, accessing your custom resource is straightforward:

```go
func myValidationStep() ctrlfwk.Step[*appsv1alpha1.WebApp] {
    return ctrlfwk.Step[*appsv1alpha1.WebApp]{
        Name: "validate-webapp",
        Step: func(ctx ctrlfwk.Context[*appsv1alpha1.WebApp], logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            // Concurrency-safe access to the custom resource
            webapp := ctx.GetCustomResource()
            
            // Modify the resource safely
            webapp.Status.Ready = false
            
            // The framework handles concurrency internally
            return ctrlfwk.ResultSuccess()
        },
    }
}
```

The real magic happens when you need to update the status. Context has been tracking your changes behind the scenes, so generating the right patch is effortless:

```go
func updateStatusStep(reconciler *WebAppReconciler) ctrlfwk.Step[*appsv1alpha1.WebApp] {
    return ctrlfwk.Step[*appsv1alpha1.WebApp]{
        Name: "update-status",
        Step: func(ctx ctrlfwk.Context[*appsv1alpha1.WebApp], logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            webapp := ctx.GetCustomResource()
            
            // Modify status
            webapp.Status.Ready = true
            webapp.Status.Replicas = webapp.Spec.Replicas
            
            // Patch status using tracked changes
            if err := ctrlfwk.PatchStatus(ctx, reconciler, webapp); err != nil {
                return ctrlfwk.ResultInError(err)
            }
            
            return ctrlfwk.ResultSuccess()
        },
    }
}
```

## Growing Into Complexity: Context with Custom Data

As your controller becomes more sophisticated, you'll find yourself needing to share information between steps. Maybe you're validating with multiple external APIs, or you need to coordinate several resource creations, or you want to collect metrics throughout the reconciliation process. This is where `ContextWithData` comes in.

The idea is simple: alongside your custom resource, you can attach any data structure you want to the context. This data travels with the context through all your steps, giving you a clean way to share state without resorting to global variables or complex parameter passing.

```go
// Define your shared data structure
type ReconciliationData struct {
    DatabaseConnection *sql.DB
    ExternalAPIClient  *http.Client
    ValidationResults  map[string]bool
    ProcessingStats    struct {
        StartTime    time.Time
        StepsExecuted int
        ErrorCount   int
    }
}
```

Here's how you set up a context with your custom data:

```go
func (reconciler *WebAppReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    // Initialize your shared data
    data := &ReconciliationData{
        DatabaseConnection: reconciler.dbConnection,
        ExternalAPIClient:  reconciler.apiClient,
        ValidationResults:  make(map[string]bool),
        ProcessingStats: struct {
            StartTime    time.Time
            StepsExecuted int
            ErrorCount   int
        }{
            StartTime: time.Now(),
        },
    }
    
    // Create context with custom data
    fwkCtx := ctrlfwk.NewContextWithData(ctx, reconciler, data)
    
    stepper := ctrlfwk.NewStepperFor(fwkCtx, logger).
        WithStep(ctrlfwk.NewFindControllerCustomResourceStep(fwkCtx, reconciler)).
        WithStep(validateWithExternalAPIStep()).
        WithStep(processWithDatabaseStep()).
        WithStep(recordStatsStep()).
        Build()
    
    return stepper.Execute(fwkCtx, req)
}
```

In your steps, accessing this shared data is now fully typed and requires no conversions:

```go
// Define a type alias for cleaner signatures
type WebAppContextWithData = *ctrlfwk.ContextWithData[*appsv1alpha1.WebApp, *ReconciliationData]

func validateWithExternalAPIStep() ctrlfwk.Step[*appsv1alpha1.WebApp] {
    return ctrlfwk.Step[*appsv1alpha1.WebApp]{
        Name: "validate-external-api",
        Step: func(ctx WebAppContextWithData, logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            // Direct access to both custom resource and shared data - no conversions needed
            webapp := ctx.GetCustomResource()
            data := ctx.Data()
            
            // Use shared data
            client := data.ExternalAPIClient
            resp, err := client.Get(fmt.Sprintf("/validate/%s", webapp.Spec.Image))
            if err != nil {
                data.ProcessingStats.ErrorCount++
                return ctrlfwk.ResultInError(err)
            }
            defer resp.Body.Close()
            
            // Store validation result for other steps
            data.ValidationResults["image"] = resp.StatusCode == 200
            data.ProcessingStats.StepsExecuted++
            
            return ctrlfwk.ResultSuccess()
        },
    }
}

func processWithDatabaseStep() ctrlfwk.Step[*appsv1alpha1.WebApp] {
    return ctrlfwk.Step[*appsv1alpha1.WebApp]{
        Name: "process-database",
        Step: func(ctx WebAppContextWithData, logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            // Direct typed access - no conversions or type assertions
            webapp := ctx.GetCustomResource()
            data := ctx.Data()
            
            // Use validation results from previous step
            if !data.ValidationResults["image"] {
                logger.Info("Skipping database processing due to failed validation")
                return ctrlfwk.ResultSuccess()
            }
            
            // Use shared database connection
            _, err := data.DatabaseConnection.Exec(
                "INSERT INTO deployments (name, image, replicas) VALUES (?, ?, ?)",
                webapp.Name, webapp.Spec.Image, webapp.Spec.Replicas,
            )
            if err != nil {
                data.ProcessingStats.ErrorCount++
                return ctrlfwk.ResultInError(err)
            }
            
            data.ProcessingStats.StepsExecuted++
            return ctrlfwk.ResultSuccess()
        },
    }
}
```

## What's Safe and What Isn't

Understanding the concurrency safety guarantees helps you write confident controller code. Within a single reconciliation run, you can modify your custom resource freely, the Context ensures you're always working with the same instance, and different reconciliation runs are completely isolated from each other.

The "clean" resource that Context maintains is your safety net for status patching. Every time you call `GetCleanCustomResource()`, you get a deep copy of how the resource looked when the reconciliation started. This means you can't accidentally modify it, and the Framework can always generate accurate patches by comparing your current resource state with this clean baseline.

Custom data follows the same isolation rules. Within one reconciliation, all your steps share the same data instance, so you don't need any locking or synchronization. Different reconciliations get completely separate data instances, so there's no cross-talk between different resource processing.

The Context still behaves like a normal Go context for everything else, cancellation, deadlines, and context values all work exactly as you'd expect.

## Making Good Choices

**Start simple.** If your controller only needs basic custom resource access, stick with the basic Context. You can always upgrade to ContextWithData later when your needs grow. There's no point in over-engineering from day one.

**Think about your data structure.** When you do need custom data, organize it thoughtfully. Group related things together, separate external dependencies from processing state, and avoid the temptation to stuff everything into one giant interface{}. Future you will thank present you for the clarity.

**Initialize everything upfront.** Don't create your custom data structure with half the fields nil and hope you remember to initialize them later. Set up maps, slices, and external connections right when you create the context data. This prevents confusing nil pointer panics deep in your step functions.

```go
// Initialize all necessary fields
func (r *MyReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    data := &ReconciliationData{
        APIClients:        make(map[string]*http.Client),
        ValidationResults: make(map[string]ValidationResult),
        ResourceStates:   make(map[string]ResourceState),
        Metrics: ProcessingMetrics{
            StartTime: time.Now(),
        },
        Trace: make([]StepTrace, 0),
    }
    
    // Populate external dependencies
    data.APIClients["auth"] = r.authClient
    data.APIClients["billing"] = r.billingClient
    
    fwkCtx := ctrlfwk.NewContextWithData(ctx, reconciler, data)
    // ...
}
```

**Use consistent context types.** With the new fully generic approach, you should be consistent about which context type your steps expect. If you create a `ContextWithData`, all your steps should expect the same typed context:

```go
// Define your context type alias once
type MyResourceContextWithData = *ctrlfwk.ContextWithData[*MyResource, *ReconciliationData]

func stepThatUsesData() ctrlfwk.Step[*MyResource] {
    return ctrlfwk.Step[*MyResource]{
        Name: "data-aware-step", 
        Step: func(ctx MyResourceContextWithData, logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            resource := ctx.GetCustomResource()
            data := ctx.Data()
            
            // Direct access to both resource and data - no type assertions needed
            logger.Info("Using custom data", "stepCount", data.Metrics.StepsExecuted)
            
            return ctrlfwk.ResultSuccess()
        },
    }
}
```

## Patterns That Work Well

**Progressive enhancement** is your friend. Start with the basic Context, add shared state when you need it, then evolve into richer data structures as your controller grows. There's no shame in refactoring your context usage as requirements change.

**External resource management** is a great use case for custom data. Instead of passing database connections and API clients through individual function parameters, stick them in the context data where all your steps can reach them easily:

```go
type ExternalResources struct {
    S3Client     *s3.S3
    DatabaseConn *sql.DB
    CacheClient  *redis.Client
}

func (r *MyReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
    resources := &ExternalResources{
        S3Client:     r.s3Client,
        DatabaseConn: r.dbConnection,
        CacheClient:  r.redisClient,
    }
    
    fwkCtx := ctrlfwk.NewContextWithData(ctx, reconciler, resources)
    // Steps can now access all external resources safely
}
```

**Conditional processing coordination** becomes much cleaner when you can set flags in early steps and check them in later steps:

```go
type ProcessingFlags struct {
    SkipValidation bool
    ForceUpdate    bool
    DryRun         bool
    DebugMode      bool
}

// Define context type alias
type MyResourceWithFlags = *ctrlfwk.ContextWithData[*MyResource, *ProcessingFlags]

// Early step sets flags
func analyzeResourceStep() ctrlfwk.Step[*MyResource] {
    return ctrlfwk.Step[*MyResource]{
        Name: "analyze",
        Step: func(ctx MyResourceWithFlags, logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            resource := ctx.GetCustomResource()
            flags := ctx.Data()
            
            // Set flags based on resource annotations
            flags.DebugMode = resource.Annotations["debug"] == "true"
            flags.DryRun = resource.Annotations["dry-run"] == "true"
            
            return ctrlfwk.ResultSuccess()
        },
    }
}

// Later steps use flags
func processResourceStep() ctrlfwk.Step[*MyResource] {
    return ctrlfwk.Step[*MyResource]{
        Name: "process",
        Step: func(ctx MyResourceWithFlags, logger logr.Logger, req ctrl.Request) ctrlfwk.StepResult {
            flags := ctx.Data()
            
            if flags.DryRun {
                logger.Info("Dry run mode, skipping actual processing")
                return ctrlfwk.ResultSuccess()
            }
            
            // Normal processing...
            return ctrlfwk.ResultSuccess()
        },
    }
}
```

## When Things Go Wrong

The most common mistake is inconsistent context types. If you create a `ContextWithData[*MyResource, *MyDataType]` but your steps expect a basic `Context[*MyResource]`, you'll get compilation errors. Make sure all your steps that work together use the same context type signature.

Another frequent issue is forgetting to initialize your custom data properly. Passing `nil` as your data will cause problems later when steps try to use it. Even if you're not sure what data you need yet, create an empty struct, you can always add fields later.

```go
// Wrong - passing nil data
fwkCtx := ctrlfwk.NewContextWithData(ctx, reconciler, nil) // Will cause panics later

// Right - initialize empty data structure
data := &ReconciliationData{
    ValidationResults: make(map[string]bool),
    ProcessingStats:   ProcessingStats{},
}
fwkCtx := ctrlfwk.NewContextWithData(ctx, reconciler, data)
```

Finally, don't mix up the clean resource with the current resource. The clean resource is read-only and exists purely for patch generation. The current resource is what you modify. Trying to modify the clean resource won't work and will confuse you when your changes don't stick.

```go
// Wrong, modifying the clean resource
clean := ctx.GetCleanCustomResource()
clean.Status.Ready = true // This won't persist

// Right, modifying the current resource
current := ctx.GetCustomResource()
current.Status.Ready = true // This will be included in status patches
```

Context is designed to grow with your needs. Start simple with basic typed contexts, add custom data when you need to share state between steps, and use type aliases to keep your code clean and readable. The fully generic design ensures you get compile-time safety throughout your reconciliation pipeline while the Framework handles all the hard concurrency and patching problems behind the scenes. With this foundation, you can focus on your business logic rather than wrestling with Kubernetes controller mechanics.
