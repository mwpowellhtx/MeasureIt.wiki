# Dependency Injected Instrumentation with Castle Windsor

The fundamentals are the same as with [ad-hoc instrumentation](mwpowellhtx/MeasureIt/wiki/AdHocInstrumentation). The only difference is, you are telling [Castle Windsor](http://www.castleproject.org/projects/windsor/) that measurements should be enabled.

<table>
  <tr>
    <th>Package</th>
    <th>References</th>
  </tr>
  <tr>
    <td valign="top"><pre><a href="http://www.nuget.org/packages/MeasureIt.Castle.Windsor">MeasureIt.Castle.Windsor</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.Castle.Interception">MeasureIt.Castle.Interception</a><br/><a href="http://www.nuget.org/packages/Castle.Windsor">Castle.Windsor</a></pre></pre></td>
  </tr>
  <tr>
    <td valign="top"><pre><a href="http://www.nuget.org/packages/MeasureIt.Castle.Interception">MeasureIt.Castle.Interception</a></pre></td>
    <td><pre><a href="http://www.nuget.org/packages/MeasureIt.Core">MeasureIt.Core</a><br/><a href="http://www.nuget.org/packages/Castle.Core">Castle.Core</a></pre></pre></td>
  </tr>
</table>

There are several things that you can do once you adopt this library. We will discuss each one briefly.
