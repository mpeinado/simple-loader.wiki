# Simple Loader 

Simple Loader is a jQuery Plugin that allows you to show/hide a loading icon on a HTML page. The plugin comes with four icon options and three size options. 

Simple loader has two main purposes. First, the plugin provides a simple and light loader that does it's job.
Secondly, the plugin serves as a proof of concept/tutorial for a jQuery plugin. The plugin also comes with Unit Test (QUnit) that also serves as a proof of concept/tutorial to writing JavaScript Unit Test with [QUnit](https://qunitjs.com/).

## Icon Image Option
Default 

Gears

HourGlass 

Ripple

## Icon Size Options
Small 
24x24px

Medium 
74x74px

Large
124x124px

## Usage 
To Use the plugin: 
1. Include the file jquery-simpleLoader.js in your html file. 
2. call showLoader() with the icon and size options 
     $(".display-loader").click(function(){
         $(".some-content").showLoader({
             icon: "gears",// default, gears, hourglass, ripple
             size: "medium"// small, medium, large
         });
     });
 