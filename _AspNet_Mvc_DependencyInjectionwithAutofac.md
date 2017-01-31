# Background and ASP.NET migration paths

I have decided to support through ASP.NET MVC 5 at the moment. I am looking forward to the v.Next Core re-factoring. I think that's ASP.NET MVC 6, but I could be wrong. The team working on the whole Core re-factoring has been working and the effort just looks like a mess of confusion right now. Until it is released and the dust has settled a bit, I can't stop for that.

# Dependency Injection with Autofac

Exposing performance measurement into ASP.NET MVC via Autofac is just a bit different than with [Castle Windsor](http://www.castleproject.org/projects/windsor/).

<table>
  <tr>
    <th>Package</th>
    <th>References</th>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.AspNet.Mvc.Autofac">MeasureIt.AspNet.Mvc.Autofac</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/Microsoft.AspNet.Mvc">Microsoft.AspNet.Mvc</a>
<a href="http://www.nuget.org/packages/Autofac">Autofac</a>
<a href="http://www.nuget.org/packages/Kingdom.AspNet.Mvc.Core">Kingdom.AspNet.Mvc.Core</a>
<a href="http://www.nuget.org/packages/MeasureIt.AspNet.Mvc.Core">MeasureIt.AspNet.Mvc.Core</a></pre></td>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.AspNet.Mvc.Core">MeasureIt.AspNet.Mvc.Core</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/Microsoft.AspNet.Mvc">Microsoft.AspNet.Mvc</a>
<a href="http://www.nuget.org/packages/Kingdom.AspNet.Mvc.Core">Kingdom.AspNet.Mvc.Core</a>
<a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a></pre></td>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a></pre></td>
    <td />
  </tt>
</table>

## Decorate your classes

Decorate your ``Controller`` action methods. All the usual rules having to do with routing and controller actions applies. Adding the decoration enables performance measurement filtering.

We can leverage some language features to make our lives a bit easier.

```C#
using static Discovery.MeasurementBoundary;
```

We have made an effort to provide a filter whose inputs are consistent with [ad-hoc instrumentation](/mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation). However, make no mistake, this is a different class.

```C#
[PerformanceMeasurementFilter(
    categoryType: typeof(MyPerformanceCounterCategoryAdapter)
    , adapterType: typeof(AverageTimePerformanceCounterAdapter)
    , otherAdapterTypes: new[] {typeof(TotalMemberAccessesPerformanceCounterAdapter)}
    , PublishCounters = true, PublishEvent = true, ThrowPublishErrors = true
    , Boundary = new[] {BeginAction, EndAction}
)]
public ActionResult Index()
{
    return View();
}
```

In this case, we organize a category via the type ``MyPerformanceCounterCategoryAdapter`` and with two counter adapters, ``AverageTimePerformanceCounterAdapter`` and ``TotalMemberAccessesPerformanceCounterAdapter``. Several flags are also indicated, as well as the ``Boundary``.

The *MVC* filter is a bit different from both the [ad-hoc](/mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation) as well as [Web API](/mwpowellhtx/MeasureIt/wiki/_AspNet_WebApi_DependencyInjectionwithAutofac) filter in that *action* and *result* boundaries are supported.

Synchronous as well as asynchronous methods are also supported.

## Wire up your measurement filters

Feel free to review the [Global.asax.cs](/mwpowellhtx/MeasureIt/blob/master/src/MeasureIt.AspNet.Mvc.Autofac.Website/Global.asax.cs) example, which is beyond the immediate scope of this documentation. You have to still do all the normal things you would do connecting your filters, routes, bundles, and so on. Additionally, some specific *Autofac* things:

Starting from the ``ContainerBuilder``.

```C#
ContainerBuilder Builder { get; }
```

```C#
Builder = new ContainerBuilder();
```

Register the required services with the container.

```C#
Builder.RegisterRequiredServices<AutofacDependencyResolver>();
```

You may get more specific with that if you care to. However, the default ``TInvoker`` is the ``AutofacControllerActionInvoker``, which we provide for you.

```C#
public static ContainerBuilder RegisterRequiredServices<TInvoker, TResolver>(
    this ContainerBuilder builder)
    where TInvoker : class, IAutofacControllerActionInvoker
    where TResolver : class, IDependencyResolver;
```

You have to register your controllers as well. While we are there, we also want to ``InjectActionInvoker``.

```C#
Builder.RegisterControllers(new [] {typeof(HomeController).Assembly}).InjectActionInvoker();
```

Now the most important step to instrumentation is to wire up the required discovery services and options.

```C#
Builder.EnableMvcMeasurements<
    IMvcActionInstrumentationDiscoveryService
    , MvcActionInstrumentationDiscoveryService>()
;
```

The basic form is fairly self-explanatory, with more specific versions also available. The default options factory provides the default options.

```C#
public static ContainerBuilder EnableMvcMeasurements<TInterface, TService>(
    this ContainerBuilder builder
    , Func<InstrumentationDiscoveryOptions> createOptions = null
    , Action<InstrumentationDiscoveryOptions> optionsActivated = null)
    where TInterface : class, IMvcActionInstrumentationDiscoveryService
    where TService : class, TInterface;

public static ContainerBuilder EnableMvcMeasurements<TInterface, TService, TOptions>(
    this ContainerBuilder builder
    , Func<TOptions> createOptions = null
    , Action<TOptions> optionsActivated = null)
    where TInterface : class, IMvcActionInstrumentationDiscoveryService
    where TService : class, TInterface
    where TOptions : class, IInstrumentationDiscoveryOptions, new();

public static ContainerBuilder EnableMvcMeasurements<TInterface, TService, TOptions, TProvider>(
    this ContainerBuilder builder
    , Func<TOptions> createOptions = null
    , Action<TOptions> optionsActivated = null)
    where TInterface : class, IMvcActionInstrumentationDiscoveryService
    where TService : class, TInterface
    where TOptions : class, IInstrumentationDiscoveryOptions, new()
    where TProvider : class, ITwoStageMeasurementProvider;
```

After you have built the ``container``, then you must resolve a couple of issues prior to running your instrumented web site.

```C#
DependencyResolver.SetResolver(container.Resolve<IDependencyResolver>());
```

Installing your discovery service context is critical, otherwise measurement will fail since there are no registered resources to back up the performance counter claims. I recommend considering some sort of installation procedure, but this will work for test purposes in the ``Global`` warm up.

```C#
using (var context = container.Resolve<IInstallerInstrumentationDiscoveryService>()
    .GetInstallerContext())
{
    context.Install();
}
```

And that's it. Happy measuring!