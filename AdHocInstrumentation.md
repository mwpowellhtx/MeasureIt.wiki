# Ad-Hoc Instrumentation

For simple applications, then this is probably sufficient for you.

## NuGet packages

Reference either ``MeasureIt.Castle.Interception`` when you want ad-hoc instrumentation.

<table>
  <tr>
    <th>Package</th>
    <th>References</th>
  </tr>
  <tr>
    <td valign="top"><pre><a href="http://www.nuget.org/packages/MeasureIt.Castle.Interception">MeasureIt.Castle.Interception</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a><br/><a href="http://www.nuget.org/packages/Castle.Core">Castle.Core</a></pre></pre></td>
  </tr>
  <tr><td><pre><a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a></pre></td><td/></tr>
</table>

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

## Wire up the object to be measured

Any class object will do.

```C#
class MyObject()
{
    [MeasurePerformance(...)]
    public void MyMeasuredCall()
    {
    }
}
```

And starting from an instance.

```C#
var myObj = new MyObject();
```

Then you need a measurement provider. This assumes that you have prepared a ``IRuntimeInstrumentationDiscoveryService`` and ``IInstrumentationDiscoveryOptions`` instances. Depending on the circumstance, you may want to use the ``IInstallerInstrumentationDiscoveryService`` instead to also install and/or uninstall the your categories. Under dependency injection scenarios, these should be connected for you. But under ad-hoc conditions, that preparation is up to you.

```C#
var measurementProvider = new InterceptionMeasurementProvider(
    discoveryOptions, discoveryService);
```

Now connect measurement to the instance and call the measured method.

```C#
var wiredObj = myObj.MeasureInstance(measurementProvider);
wiredObj.MyMeasuredCall();
```

Happy measuring! Cheers!
