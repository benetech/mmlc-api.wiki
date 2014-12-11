## Table of Contents
* [Base Path](#user-content-base-path-httpmathml-cloudcloudappnet)
* [Documentation](#documentation)
* [Conversion Form](#user-content-conversion-form)
* [Resource Descriptions](#resource-descriptions)
  * [Convert mathML/Latex/asciiMath](#user-content-convert-mathmllatexasciimath)
  * [Get Equation as JSON](#user-content-get-equation-as-json)
  * [Download component](#user-content-download-component)
  * [Convert equations in HTML5](#user-content-convert-equations-in-html5)
  * [Get HTML5 as JSON](#user-content-get-html5-as-json)
  * [Download HTML5 source file](#user-content-download-html5-source-file)
  * [Download HTML5 output file](#user-content-download-html5-output-file)
  * [Submit feedback for equation](#user-content-submit-feedback-for-equation)
  * [Convert mathML/Latex/asciiMath to SVG file](#user-content-convert-mathmllatexasciimath-to-svg-file)
* [Data Types](#data-types)
  * [Equation](#user-content-equation)
  * [HTML5](#user-content-html5)
  * [Component](#user-content-component)
  * [Feedback](#user-content-feedback)

***

## Base Path 

http://mathml-cloud.cloudapp.net/

***

## Documentation

See https://wiki.benetech.org/display/MATH/Home for full documentation.

***

## Conversion form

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

***

## Resource Descriptions

### Convert mathML/Latex/asciiMath

`POST http://mathml-cloud.cloudapp.net/equation`

#### Parameters

Parameter | Required?  | Data type
----|------|----
math | yes | string
mathType | yes | enum ('AsciiMath', 'MathML', 'TeX')
svg | no | boolean
png | no | boolean
mml | no | boolean
description | no | boolean

#### Response

[Equation as JSON](#equation)

#### Convert Math Example 

Ascii input

    curl -X POST -d "math=a*b" -d "mathType=AsciiMath" -d "png=true" -d "description=true" http://mathml-cloud.cloudapp.net/equation

JSON Response: 

    {"components":[{"format":"png","source":"<img src=\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACYAAAAPCAYAAACInr1QAAAAIGNIUk0AAHomAACAhAAA+gAAAIDoAAB1MAAA6mAAADqYAAAXcJy6UTwAAAAEZ0FNQQAAsY58+1GTAAAAAXNSR0IArs4c6QAAAAZiS0dEAP8A/wD/oL2nkwAAAAlwSFlzAAAWJQAAFiUBSVIk8AAAAchJREFUeNrF1U8oBFEcB/DdQQ4OJAc2ilZW60/sgZWD/DtQoqQoiYtSDpycSEpSkouDi4twkOTfRUKhcFC2SImSf0Wtgy1sS76vvlOv1zBbpubVpzc782bf7735zW+cDnvaELghCT7gFMblAbE2BZYPxZANF7CmDoixKbAlWIc+uOQOhuUBmsO+1sj+GULqRTsDa2B/Z3TR6FGKhByBXiiBB+iCQ4sDm4Q3uIYeqIItiBgF5oU98POGWujktsfBrkVBpcIgj11wC6XQDTPwrSk7tQkJUA0tXEUivDJJrWpt7K+ggHMFIBcm1HKxCJkMLsBzddxVkQerJpN5+doHuaDQH2NbpXqmj/tknycnfxHz6QvmpD/wQTy8mEwk2hSLpqhPoyZjc/g2bkjnXOzDcmDNkAxPys5ksD+I4vH0wxFsw5hJmRBpcyOdS4c0Hs8bVf5HfiL0Jh7tO8zCCpzB8C8TnkNZFAuokeqX3tohixuzoNaxiFJ9fQzsHlKgAo4tSPwQF68pNc0JTWodE8ldzsTzQIf0mRA3FHLnBiwITJSGSs7lZgr4+WbuqIEF+ag8zCsR0DRXpge3L9/4jybmWuZivfxdDyfyoB/Vm2BjyGQdPgAAAABJRU5ErkJggg==\" alt=\"a dot b\" />","equation":"5488dbf432d2e2e1286d580b","createdAt":"2014-12-10T23:49:16.246Z","updatedAt":"2014-12-10T23:49:16.246Z","id":"5488dbfc32d2e2e1286d580c"},{"format":"description","source":"a dot b","equation":"5488dbf432d2e2e1286d580b","createdAt":"2014-12-10T23:49:16.247Z","updatedAt":"2014-12-10T23:49:16.247Z","id":"5488dbfc32d2e2e1286d580d"}],"math":"a*b","mathType":"AsciiMath","createdAt":"2014-12-10T23:49:08.648Z","updatedAt":"2014-12-10T23:49:08.649Z","id":"5488dbf432d2e2e1286d580b","cloudUrl":"http://mathml-cloud.cloudapp.net/equation/5488dbf432d2e2e1286d580b"}

***

### Get Equation as JSON

`GET http://mathml-cloud.cloudapp.net/equation/:id`

#### Parameters

Parameter | Required?  | Data type
----|------|----
:id | yes | string

#### Response

[Equation as JSON](#equation)

#### Equation as JSON Example

    curl http://mathml-cloud.cloudapp.net/equation/5488dbf432d2e2e1286d580b

Response:

    {"components":[{"format":"png","source":"<img src=\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACYAAAAPCAYAAACInr1QAAAAIGNIUk0AAHomAACAhAAA+gAAAIDoAAB1MAAA6mAAADqYAAAXcJy6UTwAAAAEZ0FNQQAAsY58+1GTAAAAAXNSR0IArs4c6QAAAAZiS0dEAP8A/wD/oL2nkwAAAAlwSFlzAAAWJQAAFiUBSVIk8AAAAchJREFUeNrF1U8oBFEcB/DdQQ4OJAc2ilZW60/sgZWD/DtQoqQoiYtSDpycSEpSkouDi4twkOTfRUKhcFC2SImSf0Wtgy1sS76vvlOv1zBbpubVpzc782bf7735zW+cDnvaELghCT7gFMblAbE2BZYPxZANF7CmDoixKbAlWIc+uOQOhuUBmsO+1sj+GULqRTsDa2B/Z3TR6FGKhByBXiiBB+iCQ4sDm4Q3uIYeqIItiBgF5oU98POGWujktsfBrkVBpcIgj11wC6XQDTPwrSk7tQkJUA0tXEUivDJJrWpt7K+ggHMFIBcm1HKxCJkMLsBzddxVkQerJpN5+doHuaDQH2NbpXqmj/tknycnfxHz6QvmpD/wQTy8mEwk2hSLpqhPoyZjc/g2bkjnXOzDcmDNkAxPys5ksD+I4vH0wxFsw5hJmRBpcyOdS4c0Hs8bVf5HfiL0Jh7tO8zCCpzB8C8TnkNZFAuokeqX3tohixuzoNaxiFJ9fQzsHlKgAo4tSPwQF68pNc0JTWodE8ldzsTzQIf0mRA3FHLnBiwITJSGSs7lZgr4+WbuqIEF+ag8zCsR0DRXpge3L9/4jybmWuZivfxdDyfyoB/Vm2BjyGQdPgAAAABJRU5ErkJggg==\" alt=\"a dot b\" />","equation":"5488dbf432d2e2e1286d580b","createdAt":"2014-12-10T23:49:16.246Z","updatedAt":"2014-12-10T23:49:16.246Z","id":"5488dbfc32d2e2e1286d580c"},{"format":"description","source":"a dot b","equation":"5488dbf432d2e2e1286d580b","createdAt":"2014-12-10T23:49:16.247Z","updatedAt":"2014-12-10T23:49:16.247Z","id":"5488dbfc32d2e2e1286d580d"}],"math":"a*b","mathType":"AsciiMath","createdAt":"2014-12-10T23:49:08.648Z","updatedAt":"2014-12-10T23:49:08.649Z","id":"5488dbf432d2e2e1286d580b"}

***

### Download component

`GET http://mathml-cloud.cloudapp.net/component/:id`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

#### Response

Component as a file or a string. 

Format | Response Type
----|------
svg | file
mml | file
png | string (`<img />` with alt text)
description | string

***

### Convert equations in HTML5
Upload an HTML5 file and all mathml, latex, and ascii math equations embedded in the file will be replaced by the chosen format. Because conversion can take a while, the process is asynchronous. After uploading, poll [HTML5 as JSON](#html5-as-json) until status is 'completed.' The converted HTML5 will be available for download at that point.

`POST http://mathml-cloud.cloudapp.net/html5`

Parameter | Required?  | Data type
----|------|----
outputFormat | yes | string ('svg', 'png', 'description', 'mml')
html5 | yes | file

#### Response

202 Accepted [HTML5 as JSON](#html5)

#### Example HTML5 Upload

    curl -F "outputFormat=svg" -F "html5=@asciimath.html" http://mathml-cloud.cloudapp.net/html5

***

### Get HTML5 as JSON

`GET http://mathml-cloud.cloudapp.net/html5/:id`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

#### Response

[HTML5 as JSON](#html5)

***

### Download HTML5 source file

`GET http://mathml-cloud.cloudapp.net/html5/:id/source`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

#### Response

Original HTML5 file.

***

### Download HTML5 output file

`GET http://mathml-cloud.cloudapp.net/html5/:id/output`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

#### Response

HTML5 file with all equations replaced with selected output format.

***

### Submit feedback for equation

`POST http://mathml-cloud.cloudapp.net/feedback`

#### Parameters

Parameter | Required?  | Data type
----|------|----
equation | yes | integer
comments | yes | string
components | no | integer or array of integers

#### Response

[Feedback as JSON](#feedback)

***

### Convert mathML/Latex/asciiMath to SVG file

`POST http://mathml-cloud.cloudapp.net/equation/svg`

#### Parameters

Parameter | Required?  | Data type
----|------|----
math | yes | string
mathType | yes | enum ('AsciiMath', 'MathML', 'TeX')

#### Response

Accessible SVG file

***

## Data Types

### Equation

| Name | Type | Description
----|------|----
id | string | id of equation
math | string | original math  
mathType | enum | type of original math
components | array of [components](#component) | requested components
createdAt | timestamp | time and date equation was created
updatedAt | timestamp | time and date equation was updated

### Html5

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

### Component

| Name | Type | Description
----|------|----
id | integer | id of component
format | enum | 'svg', 'png', 'description', or 'mml'
source | string | source code of component
createdAt | timestamp | time and date component was created
updatedAt | timestamp | time and date component was updated

### Feedback
| Name | Type | Description
----|------|----
id | integer | id of feedback
comments | string | feedback
equation | integer | equation ID
components | array | array of [components](#component)
createdAt | timestamp | time and date feedback was created
updatedAt | timestamp | time and date feedback was updated
