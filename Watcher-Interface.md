# Watcher Interface

The watcher integration lets the framework register watches dynamically for resource types discovered during reconciliation.

This removes most manual `.Owns(...)` and `.Watches(...)` calls when you use the framework's built-in resource and dependency steps.

## Core types

```go
type Watcher interface {
	ctrl.Manager

	AddWatchSource(key WatchCacheKey)
	IsWatchingSource(key WatchCacheKey) bool
	GetController() controller.TypedController[reconcile.Request]
}

type WatchCache struct {
	cache      map[WatchCacheKey]bool
	controller controller.TypedController[reconcile.Request]
	ctrl.Manager
}
```

Create it with:

```go
WatchCache: ctrlfwk.NewWatchCache(mgr),
```

## Reconciler setup

Embed `WatchCache` and implement `ReconcilerWithWatcher[K]`.

```go
type WidgetReconciler struct {
	client.Client
	ctrlfwk.WatchCache
	RuntimeScheme *runtime.Scheme
}

var _ ctrlfwk.ReconcilerWithWatcher[*myv1.Widget] = &WidgetReconciler{}
```

In `SetupWithManager`, use `Build` so you can save the controller back to the watch cache:

```go
func (reconciler *WidgetReconciler) SetupWithManager(mgr ctrl.Manager) error {
	ctrler, err := ctrl.NewControllerManagedBy(mgr).
		For(&myv1.Widget{}).
		Named("widget").
		Build(reconciler)
	if err != nil {
		return err
	}

	reconciler.WatchCache.SetController(ctrler)
	return nil
}
```

## How dynamic watches are added

The framework calls `SetupWatch(...)` from built-in steps:

- `NewReconcileResourceStep` registers watches for managed resources.
- `NewResolveDependencyStep` registers watches for dependencies only when managed-by annotations are enabled.

Watches are deduplicated by `WatchCacheKey`, which is built from the GVK and the watch type.

## Metadata-only watching

Watches are registered against `metav1.PartialObjectMetadata`, not full objects.

That keeps the cache lighter and avoids holding entire resource specs in memory for every watched type.

The default predicate only reacts to meaningful changes:

- update when `resourceVersion` changes
- delete always
- create never

## Dependencies vs resources

Managed resources and dependencies are wired differently:

- Managed resources enqueue owner requests.
- Dependencies enqueue requests by reading the `dependencies.ctrlfwk.com/managed-by` annotation.

That means dependency-triggered reconciles only work when the dependency was configured with `WithAddManagedByAnnotation(true)`.

## Example reconciliation pipeline

```go
func (reconciler *WidgetReconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	logger := logf.FromContext(ctx)
	fwkCtx := ctrlfwk.NewContext[*myv1.Widget](ctx, reconciler)

	stepper := ctrlfwk.NewStepperFor[*myv1.Widget](fwkCtx, logger).
		WithStep(ctrlfwk.NewFindControllerCustomResourceStep(fwkCtx, reconciler)).
		WithStep(ctrlfwk.NewResolveDynamicDependenciesStep(fwkCtx, reconciler)).
		WithStep(ctrlfwk.NewReconcileResourcesStep(fwkCtx, reconciler)).
		WithFinalStep(ctrlfwk.NewReadyConditionFinalStep(fwkCtx, reconciler, ctrlfwk.SetReadyConditionFromResult(reconciler))).
		Build()

	return stepper.Execute(fwkCtx, req)
}
```

## Practical rules

- Use `Build`, not `Complete`, when you need to call `WatchCache.SetController`.
- Dependencies only become watch sources when managed-by annotations are enabled.
- Resource watches work automatically once the reconciler implements `ReconcilerWithWatcher[K]`.