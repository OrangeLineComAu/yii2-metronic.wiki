Industry Monitor uses a theme called [Metronic](http://keenthemes.com/) ([demo](http://keenthemes.com/preview/metronic/theme/admin_4/)). Metronic is based on [Bootstrap](http://getbootstrap.com/), so you may be familiar with the Bootstrap grid system, and components like Bootstrap
 tooltips.

We have tried to only extend the theme where needed and to avoid overrides, though we have overridden where the design has called for a look outside of Metronic's capability.

## Using Metronic modules

Metronic is modular. You can quickly create new modules, by referencing the [demo's HTML](http://keenthemes.com/preview/metronic/theme/admin_4/) and whacking it into Industry Monitor for instant results. 

For example, to create a new ‘light portlet’;

1. Find the desired style of portlet [under Portlets > Light Portlets](http://keenthemes.com/preview/metronic/theme/admin_4/portlet_light.html), in the demo:  
[[images/Light Portlet Demo.png]]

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

## Styling Metronic

Metronic has... a few `sass` files. 
[images/Metronic-Has-Many-Files.png]

Since we are not restyling Metronic's design drastically, we mostly add custom CSS to the aptly named `custom.scss` file located at `/yii2-metronic/sass/layouts/layout4/custom.scss`