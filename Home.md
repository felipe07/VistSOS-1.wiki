The VistSOS data visualization framework will allow users to configure and customize static and dynamic charts populated with data coming from istSOS. This visualizations can be included in external websites as Web Components with minimum configuration effort.

# How to use it

To use VistSOS modify your HTML document like this:

1. Inside the head section include:

```html
<script src="../bower_components/webcomponentsjs/webcomponents.min.js"></script>
<link rel="import" href="default-widget.html" async>
```

2. Inside the body of the HTML document include a declaration of a chart with some parameters, e.g.

```html
<div id="f2a24b61">
    <istsos-chart type="line"
     server="http://istsos.org/istsos"
     service="demo"
     offering="BELLINZONA"
     procedures="BELLINZONA"
     property="air-temperature"
     from="2014-05-07T00:00"
     until="2014-05-08T00:00"
     width="500"
     height="250"
     divId="f2a24b61">
    </istsos-chart>
  </div>
```
Note: the id of the div and the parameter 'divId' of the istsos-chart element should match.