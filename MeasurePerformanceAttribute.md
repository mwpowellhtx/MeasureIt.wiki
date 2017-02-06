## ``MeasureIt.MeasurePerformanceAttribute``

The [``MeasurePerformanceAttribute``](/mwpowellhtx/MeasureIt/blob/HEAD/src/MeasureIt.Core/Attributes/MeasurePerformanceAttribute.cs) exposes several constructor parameters as well as properties.

### Attribute usage

Parameter / Attribute | Values
--- | ---
validOn | [AttributeTargets](http://msdn.microsoft.com/en-us/library/system.attributetargets.aspx).Method
AllowMultiple | true
Inherited | true (default)

### Constructor parameters

Parameter | Type | Description
--- | --- | ---
counterName | ``System.String`` | Counter name
categoryType | ``System.Type`` | Performance counter category type
adapterType | ``System.Type`` | Performance counter adapter type
otherAdapterTypes | ``System.Type[]`` (``params``) | Additional performance counter adapter types

### Properties

Property | Type | Default | Description
--- | --- | --- | ---
ReadOnly | ``System.Boolean`` (underlying, ``System.Nullable<System.Boolean>`` | false |
InstanceLifetime | [``System.Diagnostics.PerformanceCounterInstanceLifetime``](http://msdn.microsoft.com/en-us/library/system.diagnostics.performancecounterinstancelifetime.aspx) | ``Process`` |
PublishCounters | ``System.Boolean`` | true |
ThrowPublishErrors | ``System.Boolean`` | false |
PublishEvent | ``System.Boolean`` | true |
MayProceedUnabated | ``System.Boolean`` | ``PublishCounter || PublishEvent`` |
SampleRate | ``System.Double`` | ``1.0`` |

### Remarks

Multiple performance measurements may decorate a single method. Additionally, the measurement discovery agent should overshadow discovered decorations found in the same performance counter category adapter.
