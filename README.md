# leaflet-dataclassification

[![DOI](https://img.shields.io/badge/DOI-10.5194/isprs--archives--XLVIII--4--W12--2024--3--2024-green)](https://doi.org/10.5194/isprs-archives-XLVIII-4-W12-2024-3-2024)

Single-step data classification, symbology and legend creation for quantitative GeoJSON data powered, Leaflet-based thematic maps

![Screenshot of example maps created with the plugin. Samples.](screenshots.png)

Classifies quantitative data from attributes, styles the features appropriately and also creates a clean, simple and appealing legend depicting the value classes and their associated symbols, all combined in a single step. Classifying point features can be done based on symbol color and size, line features based on color and width, polygon features based on fill color (for choropleth maps) and fill pattern (hatch fill). Extends the L.geoJSON layer.

Aims to simplify data visualization and creation of elegant thematic web maps with Leaflet using GeoJSON data, with a more traditional approach of thematic cartography. Although tutorials for defining style functions (to retrieve class colors through pre-defined conditional statements) and basic legend creation exist for Leaflet, those are static (are only created for a specific dataset) and might require using GIS software beforehand to classify and style the dataset properly (to get class boundaries and exact colors), in order to have a visualization that gets the message through. This customizable plugin automates all this and can easily be used for any dataset with quantitative data. As it extends L.GeoJSON, you can have multiple layers of this (with a matched legend for each) to create a more complex data visualization.

**Works with both [Leaflet 2.0](https://github.com/Leaflet/Leaflet/releases/tag/v2.0.0-beta.5) and Leaflet 1.9.4. See usage below.**

## Features
- Classification and styling of:
    - Points, based on color and size (graduated symbol sizes)
    - Lines, based on line color and width (graduated line widths)
    - Polygons, based on fill color (choropleth) and hatch fill patterns (thanks to [leaflet-hatchclass](https://github.com/samanbey/leaflet-hatchclass))
- Supported classification methods (mostly thanks to [simple-statistics.js](https://github.com/simple-statistics/simple-statistics)):
    - natural breaks (Jenks)
    - quantile (equal count)
    - equal interval
    - standard deviation
    - logarithmic scale
    - manual
- Color schemes: ColorBrewer2 schemes and custom color ramps (thanks to [chroma.js](https://github.com/gka/chroma.js))
- Various SVG shapes and symbols for Point features
- For graduated symbol sizes and line widths, adjustable min and max values
- On-the-fly normalization by another attribute field, before classification
- Class boundary value rounding to *n* decimals, or up/down to the nearest 10, 100, 1000, etc.
- Proper handling of missing (null/nodata) feature attribute values
- Automatic legend generation, with options for:
    - ascending or descending class order
    - custom legend header (title) and footer
    - custom HTML templating of legend rows, including the display of feature counts in classes
    - quick unit conversion, modifying displayed class boundary values, through division or multiplication (e.g., to easily change the unit of measurement from m to km)
    - positioning (L.control options)
    - row spacing adjustments

## Demos (Examples)
For working examples, please see the [./examples](https://github.com/balladaniel/leaflet-dataclassification/tree/main/examples) folder. The examples use Leaflet v2.0.0-beta.5. For examples using Leaflet v1.9.4, the same examples can be found in the [Leaflet_v1](https://github.com/balladaniel/leaflet-dataclassification/tree/main/examples/leaflet_v1) subfolder.

All features in the examples maps listed here have bound tooltips (a default Leaflet feature) for easier check of represented attribute values.

| Feature Type(s) | Count | Mapping Technique | Applied Visual Variable | Example |
|-------------|-------------|-------------|-------------|-------------|
| Points, lines, polygons | 52+50+91 | Multi-layered | Color (polygons), size (points, lines) | [combined.html](https://balladaniel.github.io/leaflet-dataclassification/examples/combined.html)  |
| Points | 92 | Graduated symbols | Color | [points_c.html](https://balladaniel.github.io/leaflet-dataclassification/examples/points_c.html) | 
| Points | 471 | Graduated symbols | Size (symbol size) | [points_s.html](https://balladaniel.github.io/leaflet-dataclassification/examples/points_s.html) |
| Lines | 4879 | Graduated symbols | Color | [lines_c.html](https://balladaniel.github.io/leaflet-dataclassification/examples/lines_c.html)  |
| Lines | 109 | Graduated symbols | Size (line width) | [lines_w.html](https://balladaniel.github.io/leaflet-dataclassification/examples/lines_w.html)  |
| Polygons | 16 | Choropleth | Color | [polygons_c.html](https://balladaniel.github.io/leaflet-dataclassification/examples/polygons_c.html)  |
| Polygons | 3220 | Choropleth  | Color |  [polygons_c2.html](https://balladaniel.github.io/leaflet-dataclassification/examples/polygons_c2.html)  |
| Polygons | 334 | Hatched fill pattern | Texture (width and angle of hatches) | [polygons_h.html](https://balladaniel.github.io/leaflet-dataclassification/examples/polygons_h.html) |

## Usage
The plugin aims to maintain compatibility with both Leaflet 2.0 and 1.9. Since the modernization brought by Leaflet 2.0, the plugin now has a separate ES module build and a global build, the latter of which reads Leaflet from the global `L` and adds the `L.DataClassification` class to it. Factory `L.dataClassification` is only added on Leaflet 1.x. This somewhat complicates usage documentation, covering multiple scenarios. Tested with Leaflet v2.0.0-beta.5 and v1.9.4.

### Leaflet 2.0 + ES module build

Include Leaflet 2.0 (in an import map) and the stylesheet of the plugin (`leaflet-dataclassification.css`). In your `module` type script, import the `DataClassification` class of the plugin's ES build, plus import parts of Leaflet you need. You can also link them through CDN and GitHub Pages (not recommended for use in a production/live environment):
``` html
<!-- leaflet v2 with an import map -->	
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@2.0.0-beta.5/dist/leaflet.css" />
<script type="importmap">
    {"imports": {"leaflet": "https://cdn.jsdelivr.net/npm/leaflet@2.0.0-beta.5/dist/leaflet.js"}}
</script>
<!-- leaflet-dataclassification (stylesheet only) -->	
<link rel="stylesheet" href="https://balladaniel.github.io/leaflet-dataclassification/dist/leaflet-dataclassification.css" />	

<script type="module">
    import {LeafletMap, TileLayer} from 'leaflet';
    import {DataClassification} from 'https://balladaniel.github.io/leaflet-dataclassification/dist/leaflet-dataclassification.js';

    const layer = new DataClassification(data, {
        mode: 'quantile',
        classes: 4,
        field: 'population',
        ...
    }).addTo(map);
</script>
```

### Leaflet 2.0 + plain script (using the global `L`)

Leaflet 2.0 does not have factory functions, so if you load Leaflet 2.0's global `leaflet-global.js`, also load the plugin's global build `leaflet-dataclassification-global.js`. In this case use `new L.DataClassification(data, options)`.
``` html
<!-- leaflet v2 GLOBAL -->	
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@2.0.0-beta.5/dist/leaflet.css" />
<script src="https://cdn.jsdelivr.net/npm/leaflet@2.0.0-beta.5/dist/leaflet-global.js"></script>
<!-- leaflet-dataclassification GLOBAL -->	
<link rel="stylesheet" href="https://balladaniel.github.io/leaflet-dataclassification/dist/leaflet-dataclassification.css" />	
<script src="https://balladaniel.github.io/leaflet-dataclassification/dist/leaflet-dataclassification-global.js"></script>

<script>
    const layer = new L.DataClassification(data, {
        mode: 'quantile',
        classes: 4,
        field: 'population',
        ...
    }).addTo(map);
</script>
```

### Leaflet 1.9.4 + plain script (using the global `L`)

Include Leaflet v1.9.4 and the plugin itself (`leaflet-dataclassification.css` and `leaflet-dataclassification-global.js`). **Make sure to use the global build of the plugin.** `leaflet-dataclassification-global.js` reads Leaflet from the global `L` and adds `L.DataClassification` to it. Load it after Leaflet 1.9's `leaflet.js`. Use the factory `L.dataClassification`, which is only added on Leaflet 1.x. You can also link them through CDN and GitHub Pages (not recommended for use in a production/live environment):
``` html
<!-- Leaflet v1.9.4 -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://cdn.jsdelivr.net/npm/leaflet@1.9.4/dist/leaflet.js"></script>

<!-- leaflet-dataclassification plugin (GLOBAL for Leaflet 1.9!) -->	
<link rel="stylesheet" href="https://balladaniel.github.io/leaflet-dataclassification/dist/leaflet-dataclassification.css" />
<script src="https://balladaniel.github.io/leaflet-dataclassification/dist/leaflet-dataclassification-global.js"></script>

<script>
    const layer = L.dataClassification(d, {
        mode: 'quantile',
        classes: 4,
        field: 'population',
        ...
    }).addTo(map);
</script>
```

## API Reference
### new DataClassification(data, options)
Creates a layer from GeoJSON data (`data`). For `options`, define an object containing the properties/options you'd like to set (in addition to the standard L.geoJSON options).

### Required options 
- `mode <string>`: ['jenks'|'quantile'|'equalinterval'|'logarithmic'|'stddeviation'|'manual'] Classification method: natural break (Jenks), equal count (quantile), equal interval, logarithmic scale, standard deviation, manual. When using standard deviation, option `classes` is ignored. When using manual (which partially defeats the purpose of this plugin), option `classes` must be an array of class boundary values! Some aliases for the methods are also accepted (see [here](https://github.com/balladaniel/leaflet-dataclassification/releases/tag/v1.7)).
- `classes <integer|array<integer>>`: desired number of classes (min: 3; max: 10 or featurecount, whichever is lower. If higher, reverts back to the max of 10.). If `mode` is manual, this must be an array of numbers (for example [0, 150, 200] would yield the following three classes: below 150, 150-200, above 200). 
- `field <string>`: target attribute field name to base classification on. Case-sensitive!

### Additional options
#### Symbology: Specific for Point features
- `pointMode <string>`: ['color'|'size'] Fill "color" or "size" (default: 'color')
- `pointSize <object>`: when pointMode: "size", define min/max point circle radius 
    - `min <float>`: symbol size for the lowest class. (default: 2)
    - `max <float>`: symbol size for the highest class. (default: 10)
- `pointShape <string>`: ['circle'|'square'|'diamond'] Shape of point symbols: 'circle', 'square', 'diamond' (default: 'circle')
- `style <object>`: custom styling
    - `fillColor <string>`: marker fill color, use only in size mode (default: orange)
    - `radius <float>`: marker shape radius (size), use only in color mode (default: 8, max: 10-12)
#### Symbology: Specific for Line features
- `lineMode <string>`: ['color'|'width'] Stroke "color" or "width" (default: 'color')
- `lineWidth <object>`: when lineMode: "width", define min/max stroke width as object
    - `min <float>`: symbol size for the lowest class. (default: 3)
    - `max <float>`: symbol size for the highest class. (default: 15)
- `style <object>`: custom styling
    - `color <string>`: line stroke color, use only in width mode (default: blue, the L.path default)
    - `weight <float>`: line stroke weight, use only in color mode (default: 3, the L.path default)
#### Symbology: Specific for Polygon features
- `polygonMode <string>`: ['color'|'hatch'] Fill "color" or "hatch" (default: 'color')
- `polygonHatch <object>`: when polygonMode: "hatch", customize hatch fill pattern
    - `distinctionMode <string>`: ['width'|'angle'|'both'] Symbol distinction type between classes (default: 'both')
    - `strokeColors <array<string>>`: two stroke colors (default: ['darkred', 'none'])
    - `strokeWidth <object>`: stroke widths to gradually alternate between for symbols, when distinctionMode: 'width' or 'both'.
        - `min <float>`: stroke width of the first color. Tip: set to -1 to have solid fills on two ends of the symbols' spectrum, only in distinctionMode: 'width' and 'both'. (default: 2)
        - `max <float>`: stroke width of the other color (default: 10)
    - `angle <number>`: initial angle for hatch pattern (leaflet-hatchclass default: 45)
    - `alternateAngle <number>`: value to increment angle with between each individual hatch fill symbol, when distinctionMode is 'angle' or 'both'. When solely using angle-based distinction, adjust this value carefully. The total rotation of the hatch pattern symbol should not exceed 180°+alternateAngle across the classes you have (`classes * alternateAngle <= (180 + alternateAngle)`), otherwise the classes might share very similar or matching symbols. Double-check that your symbols are visibly different, distinguishable and the map is readable.
- `style <object>`: custom styling
    - `fillOpacity <float>`: polygon fill opacity (default: 0.7)
    - `color <string>`: polygon outline color (default: '#3388ff' blue, the L.path default)
    - `weight <float>`: polygon outline stroke width (default: 3, the L.path default)

#### General: Symbology and "noData" handling
- `colorRamp <string>`: color ramp to use for symbology (only used with modes in which color is the way of distinction between symbols). Based on ColorBrewer2 color ramps (https://colorbrewer2.org/), included in Chroma.js. Custom colors (`colorCustom`) override this. (default: 'PuRd')
- `colorCustom <array<string>>`: custom color ramp defined as an array, colors in formats supported by Chroma.js, with opacity support. A minimum of two colors are required. If defined, custom colors override `colorRamp`. Example: ['rgba(210,255,178,1)', '#fec44f', 'f95f0eff']. Examples for yellow in different color formats: '#ffff00', 'ffff00', '#ff0', 'yellow', '#ffff0055', 'rgba(255,255,0,0.35)', 'hsla(58,100%,50%,0.6)', chroma('yellow').alpha(0.5). For more formats, see: https://gka.github.io/chroma.js/. For an interactive color palette helper, see: https://gka.github.io/palettes/.
- `reverseColorRamp <boolean>`: if true, reverses the chosen color ramp, both in symbology on map and legend colors. Useful when you found a great looking colorramp (green to red), but would prefer reversed colors to match visual implications about colors: green implies positive, red implies negative phenomena. (default: false)
- `noDataColor <string>`: fill/line color to use for features with null/nodata attribute values. (default: '#606060')
- `noDataIgnore <boolean>`: if true, features with null attribute values are not shown on the map. This also means the legend will not have a nodata class (default: false)
#### General: Classification and Normalization
- `middlePointValue <number>`: adjust boundary value of middle classes (only when classifying into even classes). Useful for symmetric classification of diverging data around 0. Only use a value within the range of the two middle classes.    
- `classRounding <integer>`: class boundary value rounding. When positive numbers are used for this option, class boundary values are rounded to x decimals, zero will round to whole numbers, while negative numbers will round values to the nearest 10, 100, 1000, etc. Example: with a setting of "1", a value of 254777.253 will get rounded up to 254777.3, with "0" it will be 254777, with "-2" it will become 254800. (default: null - no rounding happens, values are used as-is)
- `normalizeByField <string>`: attribute field name to normalize values of `field` by. Useful for e.g. choropleth maps showing population density from raw data (population and area). Case-sensitive!
#### General: Legend
- `legendTitle <string>`: legend header (usually a description of visualized data, with a unit of measurement). HTML-markdown and styling allowed. To hide header, set this as an empty string ''. (default: it inherits target attribute field name, on which the classification is based on)
- `legendFooter <string>`: legend footer, centered, using a smaller italic font by default (customizble in CSS - .legendFooter class). HTML-markdown and CSS styling allowed. Hidden by default. (default: null)
- `legendPosition <string>`: ['topleft'|'topright'|'bottomleft'|'bottomright'] Legend position, L.control option. (default: 'bottomleft')
- `legendRowGap <number>`: legend symbology row gap in pixels. You can also alter this in the attached CSS file. (default: 3)
- `legendAscending <boolean>`: if true, value classes in legend will be ascending (low first, high last) (default: false)
- `legendTemplate <object>`: custom HTML formatting of legend rows using {high}, {low} and {count} placeholders (interpreted as high/low value and feature count in the context of a given class interval). Distinct formatting for the highest, lowest and middle class intervals. Middle class format requires both {high} and {low}, highest only {low} and lowest only {high}. You can also format the row for nodata, if there are features with null attributes and you wish to show a class for them in the legend (defined by `noDataIgnore`).
    - `highest <string>`: template for the upper end of classes, "highest value and above" (default: '{low} <')
    - `middle <string>`: template for rows in the middle, "low to high" (default: '{low} – {high}')
    - `lowest <string>`: template for the lower end of classes, "lowest value and below" (default: '< {high}')
    - `nodata <string>`: text to show for null/nodata class (default: 'No data')
- `unitModifier <object>`: modifies the final class boundary values in order to multiply/divide them by a number. Useful e.g. when a dataset attribute is in metres, but kilometres would fit the legend better (786000 metres shown as 786 km). Purely visual, only affects legend. In-code, this happens after all classification-related processes, which might alter the boundary values in any way (normalization, classification, rounding), are finished.
    - `action <string>`: ['divide'|'multiply'] Action to take on the number specified by `by`. Required for `unitModifier`.
    - `by <number>`: a number to divide/multiply class boundary values with. Required for `unitModifier`.

⚠️ Parameters set for options `legendTitle`, `legendFooter`, and options `highest`, `middle`, `lowest` and `nodata` of object `legendTemplate` are interpreted as HTML code, as they are assigned to the `innerHTML` property of `div` DOM elements. This is by design, as it allows for greater customization (e.g. you can use links in the footer of the Legend). However, if any of these parameters contain untrusted client input, it is necessary to apply proper sanitization to prevent potential XSS vulnerabilities. This is intentional behaviour, and is consistent with the position taken by Leaflet's maintainers in [Leaflet/#10214](https://github.com/Leaflet/Leaflet/issues/10214) and therefore is not considered a vulnerability of either the plugin or Leaflet.

## Hatch fill pattern types
Symbol distinction types, when using a hatch pattern fill, from left to right: `width`/`angle`/`both` for `polygonHatch.distinctionMode`. Option `both` uses differing stroke width and angle at the same time.

![Screenshot of different hatch fill pattern modes (distinctionMode option). Samples.](screenshots_hatchfill.png)

Hatch fill patterns provided by [leaflet-hatchclass](https://github.com/samanbey/leaflet-hatchclass). (Gede, M.: Hatch Fill on Webmaps – to Do or Not to Do, and How to Do, Abstr. Int. Cartogr. Assoc., 5, 48, https://doi.org/10.5194/ica-abs-5-48-2022, 2022.)

## Config reference with all options
``` javascript
const layer = L.dataClassification(data, {
    // required:
    mode: 'quantile',
    classes: 4,
    field: 'population',
    // optional:
    // point-specific options:
    pointMode: 'size',
    pointSize: {min: 2, max: 10},
    pointShape: 'square',
    // line-specific options:
    lineMode: 'width',
    lineWidth: {min: 1, max: 15},
    // polygon-specific options:
    polygonMode: 'color',
    polygonHatch: {
        strokeColors: ['lightgreen', '#fff8b5'], 
        strokeWidth: {min: -1, max: 13},
        distinctionMode: 'both',
        angle: 45,
        alternateAngle: 45
    },
    // symbology:
    colorRamp: 'OrRd',
    colorCustom: ['rgba(210,255,178,1)', '#fec44f', 'f95f0eff'],  // if specified, overrides colorRamp!
    noDataColor: '#101010',
    noDataIgnore: false,
    reverseColorRamp: false,
    // classification/normalization:
    middlePointValue: 0,
    classRounding: 2,
    normalizeByField: 'areakm2',
    // legend:
    legendTitle: 'Density (pop/km²)',
    legendFooter: '(additional info in footer)',
    legendPosition: 'bottomleft',
    legendRowGap: 5,
    legendAscending: false,	
    legendTemplate: {
        highest: '{low} and above [{count}]',
        middle: '{low} – {high} [{count}]',
        lowest: 'below {high} [{count}]',
        nodata: 'No data [{count}]'
    },
    unitModifier: {action: 'divide', by: 1000},
    // styling of features with static parameters that are not dynamically handled by the plugin
    style: {
        fillColor: 'purple',    // marker fill color in point/size mode
        radius: 8,              // marker shape radius (size) in point/color mode,
        fillOpacity: 0.7,       // polygon fill opacity in polygon modes
        color: '#aabbcc',       // line stroke color in line/width mode, polygon outline stroke color in polygon modes
        weight: 5,              // line stroke weight in line/color mode, polygon outline stroke weight in polygon modes
    }
}.addTo(map);
```

## How to cite
If you happen to use the plugin in connection with a scientific publication, please refer to: 

**Balla, D. and Gede, M.: Beautiful thematic maps in Leaflet with automatic data classification, Int. Arch. Photogramm. Remote Sens. Spatial Inf. Sci., XLVIII-4/W12-2024, 3–10, https://doi.org/10.5194/isprs-archives-XLVIII-4-W12-2024-3-2024, 2024.**

The publication gives an overview of features offered (and not offered) by Leaflet specifically for creating thematic maps and it also includes a basic performance assessment of the plugin.
