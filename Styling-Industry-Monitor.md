Industry Monitor uses a theme called [Metronic](http://keenthemes.com/) ([demo](http://keenthemes.com/preview/metronic/theme/admin_4/)). Metronic is based on [Bootstrap](http://getbootstrap.com/), so you may be familiar with the Bootstrap grid system, and components like Bootstrap
 tooltips.

We have tried to only extend the theme where needed and to avoid overrides, though we have overridden where the design has called for a look outside of Metronic's capability.


# Using Metronic modules

Metronic is modular. You can quickly create new modules, by referencing the [demo's HTML](http://keenthemes.com/preview/metronic/theme/admin_4/) and whacking it into Industry Monitor for instant results. 

For example, to create a new ‘light portlet’;

1. Find the desired style of portlet [under Portlets > Light Portlets](http://keenthemes.com/preview/metronic/theme/admin_4/portlet_light.html), in the demo:  

[[images/Light-Portlet-Demo.png]]

2. Inspect the HTML and grab a copy like the below, which you can use to generate a fully styled component for you to customise.  
~~~html
<div class="portlet light">
    <div class="portlet-title">
        <div class="caption">
            <i class="icon-paper-plane font-yellow-casablanca"></i>
            <span class="caption-subject bold font-yellow-casablanca uppercase"> Form Input </span>
            <span class="caption-helper">more samples...</span>
        </div>
        <div class="inputs">
            <div class="portlet-input input-inline input-medium">
                <div class="input-group">
                    <input type="text" class="form-control input-circle-left" placeholder="search...">
                    <span class="input-group-btn">
                        <button class="btn btn-circle-right btn-default" type="submit">Go!</button>
                    </span>
                </div>
            </div>
        </div>
    </div>
    <div class="portlet-body">
        <h4>Heading text goes here...</h4>
        <p>Duis mollis, est non commodo luctus, nisi erat porttitor ligula, eget lacinia odio sem nec elit.</p>
    </div>
</div>
~~~


# Styling Metronic

Metronic has just a couple of `sass` files...

[[images/Metronic-Has-Many-Files.png]]

## Stylesheets

To avoid the exhaustion of sifting through and changing the many, many, _many_ available variables Metronic offers, we have opted not drastically change Metronic's design. We mostly add custom CSS to a single, aptly named `custom.scss` file, and a `_custom-variables.scss` file:

* Custom CSS: [yii2-metronic/sass/layouts/layout4/custom.scss](../../blob/master/sass/layouts/layout4/custom.scss)
* Custom Variables: [yii2-metronic/sass/layouts/layout4/themes/_custom-variables.scss](../../blob/master/sass/layouts/layout4/themes/_custom-variables.scss)

## Compiling

In order to compile the site's CSS, cd (change directory) to the yii2-metronic folder on your machine and run the `sass:watch` gulp task. It will run in the background and compile all the site's SASS for you each time you save. End the operation when you're finished working via CTRL+C.

~~~shell
cd Sites/yii2-metronic
gulp sass:watch
~~~

To minify the site's CSS, cd to the yii2-metronic folder on your machine and run the `minify` gulp task.

~~~shell
cd Sites/yii2-metronic
gulp minify
~~~

Note: Gulp config file is located at `yii2-metronic/gulpfile.js`


# Code Formatting
We use **4 spaces** for indentation.
CSS is (mostly) written one element per line.