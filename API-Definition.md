# Base Path: http://mathml-cloud.cloudapp.net/

# Documentation

See https://wiki.benetech.org/display/MATH/Home for full documentation.

# Conversion form

/ is an interactive form with three options.

1. Input a single equation as latex, ascii math, or mathml and receive:
 * MathML 
 * MathML Cloud URL
 * SVG 
 * PNG 
 * Text Description
 * After generating the components, there is also the option to submit feedback.
2. Input a single equation as latex, ascii math, or mathml and download an accessible SVG file.
3. Upload an HTML5 file that contains multiple equations and download a new file with all equations replaced with embedded accessible SVGs.

# Resource Descriptions

## Request conversion of mathML/Latex/asciiMath

`POST http://mathml-cloud.cloudapp.net/equation`

### Parameters

Parameter | Required?  | Data type
----|------|----
math | yes | string
mathType | yes | enum ('AsciiMath', 'MathML', 'TeX')
svg | no | boolean
png | no | boolean
mml | no | boolean
description | no | boolean

## Response

[Equation as JSON](#equation)

## Example 

Ascii input

    curl -X POST -d "math=a*b" -d "mathType=AsciiMath" -d "svg=true" -d "png=true" -d "description=true" http://mathml-cloud.cloudapp.net/equation

JSON Response: 

    {"components":[{"format":"svg","source":"<svg xmlns:xlink=\"http://www.w3.org/1999/xlink\" style=\"vertical-align: -0.167ex; margin-left: 0ex; margin-right: 0ex; margin-bottom: 1px; margin-top: 1px;\" width=\"4.167ex\" height=\"1.667ex\" viewBox=\"0 -717.9 1784.4 752.9\" xmlns=\"http://www.w3.org/2000/svg\" role=\"math\" aria-labelledby=\"MathJax-SVG-1-Title MathJax-SVG-1-Desc\">\n<title id=\"MathJax-SVG-1-Title\">Equation</title>\n<desc id=\"MathJax-SVG-1-Desc\">a dot b</desc>\n<defs aria-hidden=\"true\">\n<path stroke-width=\"10\" id=\"E1-MJMATHI-61\" d=\"M33 157Q33 258 109 349T280 441Q331 441 370 392Q386 422 416 422Q429 422 439 414T449 394Q449 381 412 234T374 68Q374 43 381 35T402 26Q411 27 422 35Q443 55 463 131Q469 151 473 152Q475 153 483 153H487Q506 153 506 144Q506 138 501 117T481 63T449 13Q436 0 417 -8Q409 -10 393 -10Q359 -10 336 5T306 36L300 51Q299 52 296 50Q294 48 292 46Q233 -10 172 -10Q117 -10 75 30T33 157ZM351 328Q351 334 346 350T323 385T277 405Q242 405 210 374T160 293Q131 214 119 129Q119 126 119 118T118 106Q118 61 136 44T179 26Q217 26 254 59T298 110Q300 114 325 217T351 328Z\"></path>\n<path stroke-width=\"10\" id=\"E1-MJMAIN-22C5\" d=\"M78 250Q78 274 95 292T138 310Q162 310 180 294T199 251Q199 226 182 208T139 190T96 207T78 250Z\"></path>\n<path stroke-width=\"10\" id=\"E1-MJMATHI-62\" d=\"M73 647Q73 657 77 670T89 683Q90 683 161 688T234 694Q246 694 246 685T212 542Q204 508 195 472T180 418L176 399Q176 396 182 402Q231 442 283 442Q345 442 383 396T422 280Q422 169 343 79T173 -11Q123 -11 82 27T40 150V159Q40 180 48 217T97 414Q147 611 147 623T109 637Q104 637 101 637H96Q86 637 83 637T76 640T73 647ZM336 325V331Q336 405 275 405Q258 405 240 397T207 376T181 352T163 330L157 322L136 236Q114 150 114 114Q114 66 138 42Q154 26 178 26Q211 26 245 58Q270 81 285 114T318 219Q336 291 336 325Z\"></path>\n</defs>\n<g stroke=\"black\" fill=\"black\" stroke-width=\"0\" transform=\"matrix(1 0 0 -1 0 0)\" aria-hidden=\"true\">\n <use xlink:href=\"#E1-MJMATHI-61\"></use>\n <use xlink:href=\"#E1-MJMAIN-22C5\" x=\"800\" y=\"0\"></use>\n <use xlink:href=\"#E1-MJMATHI-62\" x=\"1350\" y=\"0\"></use>\n</g>\n</svg>","equation":"5488dae332d2e2e1286d57fd","createdAt":"2014-12-10T23:44:42.370Z","updatedAt":"2014-12-10T23:44:42.370Z","id":"5488daea32d2e2e1286d57fe"},{"format":"png","source":"<img src=\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACYAAAAPCAYAAACInr1QAAAAIGNIUk0AAHomAACAhAAA+gAAAIDoAAB1MAAA6mAAADqYAAAXcJy6UTwAAAAEZ0FNQQAAsY58+1GTAAAAAXNSR0IArs4c6QAAAAZiS0dEAP8A/wD/oL2nkwAAAAlw

## Get converted equation as JSON

`GET http://mathml-cloud.cloudapp.net/equation/:id`

### Parameters

Parameter | Required?  | Data type
----|------|----
:id | yes | string

## Response

[Equation as JSON](#equation)

## Submit HTML5 Snippet for conversion of all equations. 
Upload an HTML5 snippet and all mathml, latex, and ascii math equations embedded in the file will be replaced by the chosen format. Because conversion can take a while, the process is asynchronous. After uploading, poll [Get HTML5 as JSON](#get-html5-as-json) until status is 'completed.' The converted HTML5 will be available for download at that point.

`POST http://mathml-cloud.cloudapp.net/html5`

Parameter | Required?  | Data type
----|------|----
outputFormat | yes | string ('svg', 'png', 'description', 'mml')
html5 | yes | file

## Response

202 Accepted [HTML5 as JSON](#html5)

## Get HTML5 as JSON

`GET http://mathml-cloud.cloudapp.net/html5/:id`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

## Response

[HTML5 as JSON](#html5)

## HTML5 source file

`GET http://mathml-cloud.cloudapp.net/html5/:id/source`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

## Response

Original HTML5 file.

## HTML5 output file

`GET http://mathml-cloud.cloudapp.net/html5/:id/output`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

## Response

HTML5 file with all equations replaced with selected output format.

## Submit feedback for equation

`POST http://mathml-cloud.cloudapp.net/feedback`

### Parameters

Parameter | Required?  | Data type
----|------|----
equation | yes | integer
comments | yes | string
components | no | integer or array of integers

## Response

[Feedback as JSON](#feedback)

## Download equation as SVG

`POST http://mathml-cloud.cloudapp.net/equation/svg`

### Parameters

Parameter | Required?  | Data type
----|------|----
math | yes | string
mathType | yes | enum ('AsciiMath', 'MathML', 'TeX')

## Response

Accessible SVG file

## Download component

`GET http://mathml-cloud.cloudapp.net/component/:id`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

## Response

Component as a file or a string. 

Format | Response Type
----|------
svg | file
mml | file
png | `<img />` element with alt text
description | string


# Data Types

## Equation

| Name | Type | Description
----|------|----
id | string | id of equation
math | string | original math  
mathType | enum | type of original math
components | array of [components](#component) | requested components
createdAt | timestamp | time and date equation was created
updatedAt | timestamp | time and date equation was updated

## Html5

| Name | Type | Description
----|------|----
id | string | id of html5
status | enum | status of conversion ('accepted', 'processing', 'completed', 'failed')
outputFormat | enum | format input math should be replaced by (svg, png, description, or mml)
source | string | source html
output | string | output html
equations | array of [equations](#equation) | report of all equations converted
createdAt | timestamp | time and date equation was created
updatedAt | timestamp | time and date equation was updated

## Component

| Name | Type | Description
----|------|----
id | integer | id of component
format | enum | 'svg', 'png', 'description', or 'mml'
source | string | source code of component
createdAt | timestamp | time and date component was created
updatedAt | timestamp | time and date component was updated

## Feedback
| Name | Type | Description
----|------|----
id | integer | id of feedback
comments | string | feedback
equation | integer | equation ID
components | array | array of [components](#component)
createdAt | timestamp | time and date feedback was created
updatedAt | timestamp | time and date feedback was updated
