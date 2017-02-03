# Decorating Your Controllers in Web API

Decorate your ``ApiController`` action methods. All the usual rules having to do with routing and controller actions apply. Adding the decoration enables performance measurement filtering.

We have made an effort to provide a filter whose inputs are consistent with [ad-hoc instrumentation](/mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation). However, make no mistake, this is a different class.

```C#
[PerformanceMeasurementFilter(
    categoryType: typeof(WebApiPerformanceCounterCategoryAdapter)
    , adapterType: typeof(CurrentConcurrentCountPerformanceCounterAdapter)
    , otherAdapterTypes: new[] {typeof(TotalMemberAccessesPerformanceCounterAdapter)}
    , PublishCounters = true, PublishEvent = true, ThrowPublishErrors = true
    )]
public IEnumerable<int> Get()
{
    return OddValues.ToArray();
}
```

In this case, we organize a category via the type ``MyPerformanceCounterCategoryAdapter`` and with two counter adapters, ``CurrentConcurrentCountPerformanceCounterAdapter`` and ``TotalMemberAccessesPerformanceCounterAdapter``. Several flags are also indicated.

The *Web API* filter is similar to the *MVC* filter but not quite the same, and both are very similar to the [ad-hoc](/mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation) attribute. The *Web API* only knows about action boundaries. Maybe *Web API* could/should know about result boundaries as well, but this is well beyond the scope of these documents.

Synchronous as well as asynchronous methods are also supported.
