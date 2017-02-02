# Background and ASP.NET migration paths

See [ASP.NET migration path](/mwpowellhtx/MeasureIt/wiki/_AspNet_MigrationPath) for further details.

# Dependency Injection with Castle Windsor

Exposing performance measurement into ASP.NET MVC via [Castle Windsor](http://www.castleproject.org/projects/windsor/) is just a bit different than with [Autofac](http://autofac.org/).

<table>
  <tr>
    <th>Package</th>
    <th>References</th>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.AspNet.Mvc.Castle.Windsor">MeasureIt.AspNet.Mvc.Castle.Windsor</a></pre></td>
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

The *MVC* filter is similar to the *Web API* filter but not quite the same, and both are very similar to the [ad-hoc](/mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation) attribute. The *MVC* filter adds the ability to specify boundaries around *action* and/or *result*.

Synchronous as well as asynchronous methods are also supported.

## Wire up your measurement filters

Feel free to review the [Global.asax.cs](/mwpowellhtx/MeasureIt/blob/master/src/MeasureIt.AspNet.Mvc.Castle.Windsor.Website/Global.asax.cs) example, which is beyond the immediate scope of this documentation. You have to still do all the normal things you would do connecting your filters, routes, bundles, and so on. Additionally, some specific *Autofac* things:

Starting from the ``IWindsorContainer``.

```C#
IWindsorContainer Container { get; }
```

```C#
Container = new WindsorContainer();
```

There are several things going on with this chain of extension methods.

```C#
Container.InstallMvcServices<HomeController>(typeof(MeasurementContext))
    .UseDependencyResolver()
    .EnableMvcMeasurements<
        IMvcActionInstrumentationDiscoveryService
        , MvcActionInstrumentationDiscoveryService
        , InstrumentationDiscoveryOptions>(CreateOptions)
    ;
```

Install the *MVC* services provided by ``Kingdom.AspNet.Mvc.Castle.Windsor``. The known service requirements are registered with the resolver, as are the controllers. The same is true for ``UseDependencyResolver``.

Installing your discovery service context is critical, otherwise measurement will fail since there are no registered resources to back up the performance counter claims. I recommend considering some sort of installation procedure, but this will work for test purposes in the ``Global`` warm up.

```C#
using (var context = container.Resolve<IInstallerInstrumentationDiscoveryService>()
    .GetInstallerContext())
{
    context.Install();
}
```

And that's it. Happy measuring!