##Summary
We need a fully automatic way of generating CSS for SVG icons with accompanying fallbacks
##Requirements
* Must optimise SVG files to remove cruft
* Must produce PNG fallback icons
* Must be able to generate multiple sizes of PNG
* Must be able to generate a SASS/CSS file containing reference to SVG and fallback
* Must be able to inline SVG (data-uri)
* Must have a customisable template system for the SASS/CSS file generated
* Should be one Grunt plugin.

##Grunt SVG fallback plugin
All below is work in progress

Name: **grunt-svg-fallback**

###Description:
Generates fallback png files for given SVG files, can create multiple sizes of PNG, will also create the stylesheet that contains the SVG and fallbacks for use directly in SASS

###Pseudocode:
Given JSON config object 
Minify SVG files (svgmin)
Foreach sizes array
 create png file
create css for svg and png

Example external icon config file:
```
{
  "icons": [
    {
      "name": "tooltip.svg",
      "sizes": [
        { "width": 24, "height": 24},
        { "width": 48, "height": 48}
      ]
    },{
      "name": "logo.svg",
      "sizes": [
        {"width:": 180, "height": 33}
      ]
    }
  ]
}
```
###Grunt config options:
```
{
  cssprefix: ‘icon—‘,
  svgcssprefix: ‘svg’,
  csstemplate: ‘icon.hbs’,
  cssfilename: ‘icon.scss’,
  assetPath: ‘/assets/img/icon/'
  optimiseSVG: true,
  insertNewline: true
}
```

###Example handlebars template:
```
{{! base styles for icon }}
.icon {
  background-repeat: no-repeat;
  height: rem(24px);
  width: rem(24px);
}

// variables allow svg to be used in content: attribute
{{#each icons}}{{#with this}}
$icon-{{name}}: '{{datauri}}';
{{/with}}{{/each}}

{{#each icons}}{{#with this}}
 
{{prefix}}{{name}} {
  background-image: url('{{assetPath}}/png/{{name}}.png');
}
 
{{#each width}}
{{prefix}}{{name}}-{{width}} {
  background-image: url('{{assetPath}}/png/{{name}}-{{width}}.png');
}
{{/each}}

.svg {{prefix}}{{name}} {
  background-image: url($icon-{{name}});
}

{{/with}}{{/each}}
```

###Example output:
```
$icon-tooltip: ‘data:image….’;
$icon-logo: ‘data:image…’;
 
.icon—tooltip-24 {
  background-image: url({/path/to/icons}/icon-tooltip-24.png);
}
 
.svg .icon—tooltip {
  background-image: url($icon-tooltip);
}
...
```

###Notes:
Users must remove any fixed width and height from the SVG

