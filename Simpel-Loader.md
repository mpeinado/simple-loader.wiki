# Simple Loader 

Simple Loader is a jQuery Plugin that allows you to show/hide a loading icon on a HTML page. The plugin comes with four icon options and three size options. 

Simple loader has two main purposes. First, the plugin provides a simple and light loader that does it's job.
Secondly, the plugin serves as a proof of concept/tutorial for a jQuery plugin. The plugin also comes with Unit Test (QUnit) that also serves as a proof of concept/tutorial to writing JavaScript Unit Test with [QUnit](https://qunitjs.com/).

## Icon Image Option
default 

gears

hourglass 

ripple

## Icon Size Options
small 
24x24px

medium 
74x74px

large
124x124px

## Usage 
To Use the plugin: 
Include the file jquery-simpleLoader.js in your html file. 

Call showLoader() with the icon and size options 
```
     $(".display-loader").click(function(){
         $(".some-content").showLoader({
             icon: "gears",// default, gears, hourglass, ripple
             size: "medium"// small, medium, large
         });
     });
```

Call hideLoader() to hide the loader 
```
$(".hide-loader").click(function(){
    $(".some-content").hideLoader();
});
```
 