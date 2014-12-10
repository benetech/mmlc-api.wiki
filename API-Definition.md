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

http://mathml-cloud.cloudapp.net/equation?math=a*b&mathType=AsciiMath&svg=true&mml=true&png=true&description=true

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
