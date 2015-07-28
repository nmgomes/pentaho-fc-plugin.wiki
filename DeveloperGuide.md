# Pre-Requirements #

  * [Pentaho BI Platform](http://sourceforge.net/projects/pentaho/files/Business%20Intelligence%20Server/) 3.7 or above should be installed.
  * The Pentaho CDF plugin must be installed.
  * [Ant](http://ant.apache.org/bindownload.cgi) is installed
  * Have a GIT client or plugin for you favourite IDE

# How to start #

  1. Clone the project from GitHub
  1. Setup _build.properties_
    1. Specify your Pentaho solutions directory on _dir.solutions_
  1. Follow the instructions on the [Manual](Manual) to include support on xfusion files
  1. Execute _ant_ default task (dist)
  1. Execute _ant install to get the plugin and the samples copied to your Pentaho installation
    1. In Pentaho 5.0+ you should upload the fusion_samples zip file to the _/public/plugin-samples_ folder
  1. Restart Pentaho
  1. Open the user console
  1. Go to _bi-developers/fusion-samples_ or _/public/plugin-samples/fusion-charts (Pentaho 5.0+)_
  1. Double click on the available xfusion samples and CDE or CDF dashboards

# How to add new charts #

If the chart you want to add has a similar XML structure to the ones already available, all you need to do is to add the new chart to the ChartType enum in the _ChartType.java_ file and recompile the code.

If you want to add a chart or widget with a different XML structure from the ones who already exist, you will need to do some development on the _ChartFactoryWidget.java_ or _ChartFactoryChart.java_ files, depending on the kind of chart you want do add. Check some code examples on how to add an Angular Gauge or Bullet widgets in the _ChartFactoryWidget.java_ file.

The swf files associated to the new charts should be placed in the _fusioncharts/charts_ path.

After making the development:
  * Create a sample that tests the chart
  * Submit the code and the sample by opening an issue