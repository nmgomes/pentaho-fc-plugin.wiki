# Introduction #

This page describes the XDashFusionChartComponentAsync.

# Supported Charts #

  * Drag Node;

# Properties #

This charts require distinct types of properties organized in different structures;
To see all the properties go to [Fusion Charts Properties Documentation](http://www.fusioncharts.com/dev/chart-attributes.html?chart=dragnode)
#### 1. Chart Properties
The chart global properties are defined in the chart properties. Properties like the canvas min and max value and the chart view mode.

##### Example
```javascript
chartProperties: {
    palette: "2",
    xaxisminvalue: "0",
    xaxismaxvalue: "100",
    yaxisminvalue: "0",
    yaxismaxvalue: "100",
    is3d: "0",
    showformbtn: "0",
    viewmode: "0",
    theme: "custom",
  }
```
#### 2. Data Set Properties
The nodes properties are defined in here.
##### Example
```javascript
  dataSetProperties : {
    plotborderalpha : "1",
    allowdrag: "1",
    showformbtn: "0",
  }
```

If you need to apply properties to a specific node use the property `nodeCallback`. In this property you can define a javascript function that will receive a hash use the node info and you can apply new properties to the node.

##### Example
```javascript
  dataSetProperties : {
    nodeCallback: function(data) {
      if(data.id == "null" || data.id == "null2" || data.id == "null3"){
        data.width= "50";
        data.height = "40";
        data.alpha = "0";
        data.allowdrag = "0";
      }else{
        if(data.id == "pc1"){
          data.width = "110";
          data.height = "90";
          data.imagenode = "1";
        }
      }
    }
  }
  ...
```

Using the `nodeCallback` property you can also apply links to the nodes using Javascript functions or webpage links.

##### Example
```javascript

// Define functions to use in DragNode link property
  function nodelink(data){
    window.alert(data.id);
  }

  ...

  dataSetProperties : {
    nodeCallback: function(data) {
      if(data.id == "pc1"){
        // apply a Javascript link to node with the data as a argument
        data.link = "JavaScript:nodelink("+JSON.stringify(data)+")";
      }else{
        // apply a webpage link to a node
        if(data.name == "Internet"){data.link = "n-http://www.fusioncharts.com/charts/drag-node-charts/";}
      }
    }
  }
  ...
```

#### 3. Connectors Properties
The connectors properties are defined here. Similarly to the node properties you can define a callback function to apply properties to a connector.

##### Example
```javascript
  connectorsProperties : {
    stdthickness: "5",
    //Function to apply properties to connectres individually
    connectorCallback: function (data){
      data.arrowatstart = "0";
      data.arrowatend = "0";
    }
  },
  ...
```
#### 4. (Optional) Trendlines Properties
This is here you define the trendlines.

Trendlines can be defined using a cda component.

##### Example
```javascript
trendlinesProperties:{
    path:"/public/plugin-samples/fusion-charts/Fusion Charts/DragNodeChart.cda",
    dataAccessId: "2",
    vertical:"1",
    lineCallback: function(data){
      if(data.endvalue=="30"){data.color = "FF0000"; data.displayvalue = "External Network"};
      if(data.endvalue=="60"){data.color = "00FF00"; data.displayvalue = "Middleware"};
      if(data.endvalue=="100"){data.color = "0000FF"; data.displayvalue = "Internal Network"};
      data.alpha = "5";
      data.istrendzone = "1";
    }
  }
  ...
```

Or directly defined in this properties.

##### Example
```javascript
trendlinesProperties:{
    vtrendlines:[{
      line:[
        {
          startvalue: "0",
          endvalue: "30",
          color: "FF0000",
          alpha: "5",
          displayvalue: "External Network",
          istrendzone: "1",
        },
        {
          startvalue: "30",
          endvalue: "60",
          color: "00FF00",
          alpha: "5",
          displayvalue: "Middleware",
          istrendzone: "1"
        },
        {
          startvalue: "60",
          endvalue: "100",
          color: "0000FF",
          alpha: "5",
          displayvalue: "Internal Network",
          istrendzone: "1"
        }
      ],
    }],
  }
  ...
```

#### 5. (Optional) Labels Properties
This is here you define de labels.

Labels can be defined using a cda property.

##### Example
```javascript
labelsProperties: {
			path:"/public/plugin-samples/fusion-charts/Fusion Charts/DragNodeChart.cda",
			dataAccessId: "3",
			labelCallback: function(data){
				data.color = "000000";
				data.fontsize = "18";
			},
  }
  ...
```

Or directly defined in this properties.

##### Example
```javascript
labelsProperties:{
  labels: {
        label: [
          {
              text: "External Network",
              x: "12",
              y: "99",
              color: "000000",
              fontsize: "18",
          },
          {
              text: "Middleware",
              x: "45",
              y: "99",
              color: "000000",
              fontsize: "18",
          },
          {
              text: "Internal Network",
              x: "75",
              y: "99",
              color: "000000",
              fontsize: "18",
          }
        ]
    }
  }
  ...
```
