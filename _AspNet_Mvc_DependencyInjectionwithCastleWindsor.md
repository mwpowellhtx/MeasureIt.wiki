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

See [Decorating Your Controllers in ASP.NET MVC](/mwpowellhtx/MeasureIt/wiki/_AspNet_Mvc_DecoratingYourControllers).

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