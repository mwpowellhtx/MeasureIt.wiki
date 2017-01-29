# Ad-Hoc Instrumentation

For simple applications, then this is probably sufficient for you.

## Decorate your classes

Decorate your methods as such. Parameters are fine, as well as asynchronous methods.

```C#
[MeasurePerformance(
    categoryType: typeof(DefaultPerformanceCounterCategoryAdapter)
    , adapterType: typeof(TotalMemberAccessesPerformanceCounterAdapter)
    )]
public void YourMethod()
{
}
```

In this case, the category is identified by the ``DefaultPerformanceCounterCategoryAdapter`` category adapter and we would like to measure using the ``TotalMemberAccessesPerformanceCounterAdapter`` counter adapter.

Feel free to explore the options of the [MeasurePerformanceAttribute](/mwpowellhtx/MeasureIt/wiki/MeasurePerformanceAttribute) at your convenience.

## NuGet Packages

Reference either ``MeasureIt.Castle.Windsor`` or ``MeasureIt.Autofac`` when you want ad-hoc instrumentation.

| Package | References |
| --- | --- |
| ``MeasureIt.Castle.Windsor`` | <ul><li>``Castle.Windsor``</li><li>``MeasureIt.Castle.Interception``</li></ul> |
| ``MeasureIt.Autofac`` | <ul><li>``MeasureIt.Castle.Interception``</li><li>``Autofac.Extras.DynamicProxy``</li></ul> |
| ``MeasureIt.Castle.Interception`` | <ul><li>``MeasureIt.Core``</li></ul> |
| ``MeasureIt.Core`` | |
