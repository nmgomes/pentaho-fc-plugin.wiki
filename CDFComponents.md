# Summary #
The Fusion Chart Plugin provides CDF components that can be used like any other CDF component. There are 2 type of components:

* XDashFusionChartsComponent - The first component that was created which uses the synchronous version of CDF and has more built in functionality such as the fusioncharts.properties settiings and works mostly server side.
* XDashFusionChartComponentAsync - The component created afterwards that uses CDF asynchronous version and has less built functionality but works on the client side and enables taking full advantage of FusionCharts features. 

# XDashFusionChartsComponent

## How to use ##
To use this component you have to create a CDF component with the following type: "XDashFusionChartComponent".

When defining a chart in the context of a dashboard you can define the chart parameters in a .xFusion file (local properties) or define them in the metalayer (instance properties). These two ways of defining the chart parameters can be associated to the FusionChart components by setting the _path_ property with the .xFusion file path and by setting the _chartDefinition_ property with the metalayer, respectively. You can see a chart definition below and find some examples in the path _bi-developers/fusion-samples/Dashboards_, or _public/plugin-samples/fusion-samples/Dashboards_ (Pentaho 5.0+).
The global properties file stored on the plugin's root folder is still loaded at the beginning as in a standalone chart.

### Example ###
```
var msColumnChart = {
    name: "columnChart",
    solution: "bi-developers",
    path: "fusion-charts/Fusion Charts Free",
    action: "MSColumnChart3D.xfusion",
    executeAtStart: true,
    htmlObject: "msColumnChart",
    chartDefinition: MetaLayerCharts.msColumnChartDef,
    type: "XDashFusionChartComponent",
    postExecution: function(){
    }
}

var MetaLayerFusionCharts={
    msColumnChartDef: {
        width: "400",
        height: "150",
        chartType: "MSColumn3D",
        cdaDataAccessId:"2"
    }
}
```

# XDashFusionChartComponentAsync

## How to use ##

To use the Async Component you have to create a CDF component with the type: "XDashFusionChartComponentAsync". You need to bear in mind that the list of supported charts is separate so please check the page [https://github.com/xpandit/pentaho-fc-plugin/wiki/SupportedCharts](SupportedCharts) on the correct section. 

In terms of parameters this component no longer supports the .xfusion files but instead allows you to leverage all FusionCharts functionality including themes. For more information on how to use the configuration check the correct section on [https://github.com/xpandit/pentaho-fc-plugin/wiki/SupportedParameters](SupportedParameters)

### Example ###
```javascript
var DragNode = {
        name            : "DragNode",
        htmlObject      : "DragNode",
        chartDefinition : MetaLayerCharts_xt.DragNode,
        executeAtStart  : true,
        type            : "XDashFusionChartComponentAsync",
    }
...

var MetaLayerFusionCharts={
  DragNode: {
  		height       : "600",
  		width        : "900",
  		chartType    : "DragNode",
  		path         : "/public/plugin-samples/fusion-charts/Fusion Charts/DragNodeChart.cda",
  		dataAccessId : "1",
  		chartProperties: {
  			palette: "2",
  			xaxisminvalue: "0",
  			xaxismaxvalue: "100",
  			yaxisminvalue: "0",
  			yaxismaxvalue: "100",
  			is3d: "0",
  			showformbtn: "0",
  			viewmode: "0",
  		},
  		dataSetProperties : {...},
      connectorsProperties: {...},
      ...
}
```

