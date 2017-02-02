# Background and ASP.NET migration paths

See [ASP.NET migration path](/mwpowellhtx/MeasureIt/wiki/_AspNet_MigrationPath) for further details. I should think that the Web API migration path is similar, if not the same, as that of the MVC migration path; but I could be wrong about that.

# Dependency Injection with Castle Windsor

Exposing performance measurement into ASP.NET Web API via [Castle Windsor](http://www.castleproject.org/projects/windsor/) is just a bit different than with [Autofac](http://autofac.org/).

<table>
  <tr>
    <th>Package</th>
    <th>References</th>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.AspNet.WebApi.Castle.Windsor">MeasureIt.AspNet.WebApi.Castle.Windsor</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/Castle.Windsor">Castle.Windsor</a>
<a href="http://www.nuget.org/packages/MeasureIt.AspNet.WebApi.Core">MeasureIt.AspNet.WebApi.Core</a></pre></td>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.AspNet.WebApi.Core">MeasureIt.AspNet.WebApi.Core</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/Microsoft.AspNet.WebApi.Core">Microsoft.AspNet.WebApi.Core</a>
<a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a></pre></td>
  </tr>
  <tr valign="top">
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a></pre></td>
    <td />
  </tt>
</table>

## Decorate your classes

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

## Wire up your measurement filters

Feel free to review the [Global.asax.cs](/mwpowellhtx/MeasureIt/blob/master/src/MeasureIt.AspNet.Mvc.Castle.Windsor.Website/Global.asax.cs) example, which is beyond the immediate scope of this documentation. Whether you run with a self-hosted server, you have to still do all the normal things you would do connecting your filters, routes, bundles, and so on. Additionally, some specific *Castle Windsor* things:

With Web API you generally require an [``HttpConfiguration``](http://msdn.microsoft.com/en-us/library/system.web.http.httpconfiguration.aspx). I've cooked up a couple of self-hosted examples (see: [Castle Windsor self-hosted unit tests](/mwpowellhtx/MeasureIt/tree/master/src/MeasureIt.Web.Http.Castle.Windsor.Tests).

Starting from the ``IWindsorContainer``.

```C#
IWindsorContainer Container { get; }
```

```C#
Container = new WindsorContainer();
```

There are several things that need to occur besides the basics of connecting routes with controllers and actions.

First install the *Web API* services using, in this case, the [``StartupFixture``](/mwpowellhtx/MeasureIt/blob/master/src/MeasureIt.Web.Http.Castle.Windsor.Tests/StartupFixture.cs) to identify the assembly (or assemblies when ``otherTypes`` is specified) from which to identify ``ApiController`` types.

```C#
Container.InstallApiServices<StartupFixture>(config);
```

Then tell the ``config`` to use the ``Container`` as the dependency resolver.

```C#
config.UseWindsorDependencyResolver(Container);
```

```C#
Container.EnableApiMeasurements<
    IHttpActionInstrumentationDiscoveryService
    , HttpActionInstrumentationDiscoveryService>(GetDiscoveryOptions);
```

With default discovery options provided:

```C#
protected virtual InstrumentationDiscoveryOptions GetDiscoveryOptions()
{
    return new InstrumentationDiscoveryOptions
    {
        ThrowOnInstallerFailure = false,
        ThrowOnUninstallerFailure = false,
        Assemblies = new[]
        {
            typeof(MeasuredController).Assembly
            , typeof(AverageTimePerformanceCounterAdapter).Assembly
        }
    };
}
```

Measurements may be enabled in a couple different ways with increasing specificity.

```C#
public static IWindsorContainer EnableApiMeasurements<TInterface, TService>(
    this IWindsorContainer container
    , Func<InstrumentationDiscoveryOptions> createOptions = null)
    where TInterface : class, IHttpActionInstrumentationDiscoveryService
    where TService : class, TInterface
```

```C#
public static IWindsorContainer EnableApiMeasurements<TInterface, TService, TOptions>(
    this IWindsorContainer container
    , Func<TOptions> createOptions = null)
    where TInterface : class, IHttpActionInstrumentationDiscoveryService
    where TService : class, TInterface
    where TOptions : class, IInstrumentationDiscoveryOptions, new()
```

```C#
public static IWindsorContainer EnableApiMeasurements<TInterface, TService, TOptions, TProvider>(
    this IWindsorContainer container
    , Func<TOptions> createOptions = null)
    where TInterface : class, IHttpActionInstrumentationDiscoveryService
    where TService : class, TInterface
    where TOptions : class, IInstrumentationDiscoveryOptions, new()
    where TProvider : class, ITwoStageMeasurementProvider
```

Then the categories must be installed. In a production environment, something like this might be done via some sort of installation procedure.

```C#
private void Install<TDiscoveryService>()
    where TDiscoveryService : class, IInstallerInstrumentationDiscoveryService
{
    // Where the Container may be found in the calling scope.
    var discoveryService = Container.Resolve<TDiscoveryService>();

    using (var context = discoveryService.GetInstallerContext())
    {
        context.Install();
    }
}
```

In the case of the unit testing, I install a couple different ways:

```C#
Install<IInstallerInstrumentationDiscoveryService>();
Install<IHttpActionInstrumentationDiscoveryService>();
```

And that's it. Happy measuring!