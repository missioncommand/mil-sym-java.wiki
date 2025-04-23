# 1 Returned SVG Layout  

```
<svg width="width" height="height" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg" version="1.1">  
  <metadata>
    Metadata explained below
  </metadata>  
  <g transform="translate(x,y)">    
    SVG elements
  </g>
</svg>
```  

# 2 Metadata  
The <metadata> tag contains information to help plot the SVG on a map. Either the four corners (geoTL, geoBR, geoTR, and geoBL) or north, south, east, and west latitudes and longitudes can be used for coordinates. Regardless of the symbol's shape the returned bounds will be a rectangle.

| Element  | Type/Format | Value |
| ------------- | ------------- | ------------- |
| id| string  | User defined from input |
| name| string  | User defined from input |
| description| string  | User defined from input |
| symbolID| string  | 20-30 digit code corresponding to a symbol |
| geoTL| number,number | Top left coordinate point to place SVG |
| geoBR| number,number | Bottom right coordinate point to place SVG |
| geoTR| number,number | Top right coordinate point to place SVG |
| geoBL| number,number | Bottom left coordinate point to place SVG |
| north| number | Latitude to place top edge of SVG |
| north| number | Latitude to place top edge of SVG |
| north| number | Latitude to place top edge of SVG |
| fontColor  | string | Hex string such as"#000000" |
| fontSize  | string | Example: "12 pt" |
| fontFamily  | string | Example: "arial, sans-serif" |
| fontWeight  | string | "bold" or "normal" |
| labelAlign  | string | "left" "center" or "right" |
| labelXOffset| number | 0 |
| labelYOffset| number | 0 |
| labelOutlineColor  | string | Hex string such as "#000000" |
| labelOutlineWidth  | number | Example: 4 |
| rotation| number | Text rotation in degrees |
| angle| number | Same value as rotation |