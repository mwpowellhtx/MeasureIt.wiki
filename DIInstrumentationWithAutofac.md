# Autofac reasoning

I am using [Autofac](http://autofac.org/) for a number of projects whereby I would benefit from exposing diagnostic performance measurements. Thus, the reason why I am providing Autofac support out of the gate.

# Dependency Injected Instrumentation with Autofac

The basics exposing performance measurements via Autofac are a bit different from [Castle Windsor](http://www.castleproject.org/projects/windsor/) in that first a ``ContainerBuilder`` is prepared, through which necessary services are registered, then followed on up by resolution via ``IContainer`` of said services, either explicitly by user request or implicitly via constructor, property, or other injection.

Otherwise, the fundamentals are the same as with [ad-hoc instrumentation](/mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation). The only difference is, you are telling [Autofac](http://autofac.org/) that measurements should be enabled.

<table>
  <tr>
    <th>Package</th>
    <th>References</th>
  </tr>
  <tr>
    <td valign="top">
      <pre><a href="http://www.nuget.org/packages/MeasureIt.Autofac">MeasureIt.Autofac</a></pre>
    </td>
    <td>
      <pre><a href="http://www.nuget.org/packages/Autofac.Extras.DynamicProxy">Autofac.Extras.DynamicProxy</a><br/><a href="http://www.nuget.org/packages/MeasureIt.Castle.Interception">MeasureIt.Castle.Interception</a></pre>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <pre><a href="http://www.nuget.org/packages/MeasureIt.Castle.Interception">MeasureIt.Castle.Interception</a></pre>
    </td>
    <td>
      <pre><a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a><br/><a href="http://www.nuget.org/packages/Castle.Core">Castle.Core</a></pre>
    </td>
  </tr>
</table>

There are a couple things that you can do once you adopt this library. We will discuss each one briefly.

## Enabling the measurements

You have a couple different choices available to you from which to decide, depending on how specific you want to be when enabling measurements.

The first choice assumes ``InstrumentationDiscoveryOptions`` and ``MeasurementInterceptor`` as default options and interceptor. For most runtime usage you will want the ``IRuntimeInstrumentationDiscoveryService`` and ``RuntimeInstrumentationDiscoveryService``, but there may be times when you also want the ``IInstallerInstrumentationDiscoveryService`` and ``InstallerInstrumentationDiscoveryService``. You may provide an options factory as necessary, the default for which simply creates a new default instance.

```C#
public static ContainerBuilder EnableMeasurements<TInterface, TService>(
    this ContainerBuilder builder
    , Func<InstrumentationDiscoveryOptions> createOptions = null)
    where TInterface : class, IRuntimeInstrumentationDiscoveryService
    where TService : class, TInterface;
```

This version allows you to also specify the ``TOptions``.

```C#
public static ContainerBuilder EnableMeasurements<TInterface, TService, TOptions>(
    this ContainerBuilder builder
    , Func<TOptions> createOptions = null)
    where TInterface : class, IRuntimeInstrumentationDiscoveryService
    where TService : class, TInterface
    where TOptions : class, IInstrumentationDiscoveryOptions, new()'
```

Last but not least, you may also specify the ``TInterceptor``.

```C#
public static ContainerBuilder EnableMeasurements<TInterface, TService, TOptions, TInterceptor>(
    this ContainerBuilder builder
    , Func<TOptions> createOptions = null)
    where TInterface : class, IRuntimeInstrumentationDiscoveryService
    where TService : class, TInterface
    where TOptions : class, IInstrumentationDiscoveryOptions, new()
    where TInterceptor : class, IMeasurementInterceptor;
```

Example:

```C#
ContainerBuilder Builder { get; }
```

That you have initialized:

```C#
Builder = new ContainerBuilder();
```

Now you want to enable measurements:

```C#
Builder.EnableMeasurements<IRuntimeInstrumentationDiscoveryService
    , RuntimeInstrumentationDiscoveryService
    , InstrumentationDiscoveryOptions
    , MeasurementInterceptor>();
```

And since this is Autofac you are using, don't forget to build the ``IContainer``.

```C#
IContainer Container { get; set; }
```

```C#
Container = Builder.Build();
```

With this, now your container will be configured with the necessary resources to support measuring performance.

## Then register your injectible services

This will register your service type with the ``builder`` as well as the interception plumbing that is required to support interception.

```C#
public static ContainerBuilder EnableMeasurementInterception<TInterface, TService, TInterceptor>(
    this ContainerBuilder builder
    , Func<AutofacProxyGenerationOptions> createGeneratorOptions = null)
    where TInterface : class
    where TService : class, TInterface
    where TInterceptor : class, IMeasurementInterceptor;
```

When you resolve the service ``TInterface``, then you will have a service instance wired for interception.

## Measure free standing instances

Although most times you will want to leverage your container, sometimes you may have a free standing instance.

In this case, you need to know your ``container`` and have the ``obj`` instance in hand. After that, you may optionally specify the ``ProxyGenerationOptions``.

```C#
public static T AsMeasuredInstance<T, TInterceptor>(this IContainer container, T obj
    , Func<ProxyGenerationOptions> createGeneratorOptions = null)
    where T : class
    where TInterceptor : class, IMeasurementInterceptor;
```

Now you may measure your instance.

Example:

```C#
var service = Container.Resolve<MyService>();
```

And now connect the measurement with the service.

```C#
service = service.MeasureInstance();
```

Or with more specificity if you prefer:

```C#
service = service.MeasureInstance<MyService, MeasurementInterceptor>();
```
