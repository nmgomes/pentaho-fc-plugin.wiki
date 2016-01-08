# Summary #
The Fusion Chart Plugin provides CDF component that can be used like any other CDF component.

# How to use #
To use this component you have to create a CDF component with the following type: "XDashFusionChartComponent".

When defining a chart in the context of a dashboard you can define the chart parameters in a .xFusion file (local properties) or define them in the metalayer (instance properties). These two ways of defining the chart parameters can be associated to the FusionChart components by setting the _path_ property with the .xFusion file path and by setting the _chartDefinition_ property with the metalayer, respectively. You can see a chart definition below and find some examples in the path _bi-developers/fusion-samples/Dashboards_, or _public/plugin-samples/fusion-samples/Dashboards_ (Pentaho 5.0+).
The global properties file stored on the plugin's root folder is still loaded at the beginning as in a standalone chart.

## Example ##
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

To use the Async Component you have to create a CDF component with the type: "XDashFusionChartComponentAsync".

## Example ##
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
