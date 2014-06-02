# Base Path: TBD

# Documentation

See https://wiki.benetech.org/display/MATH/Home for full documentation.

# Conversion form

/ is an interactive form that allows the user to input ascii math and receive:
* MathML 
* MathML Cloud URL
* SVG 
* Alt Text
* PNG (Not yet implemented)

# Resource Descriptions

## Request conversion of mathML

`GET http://localhost:1337/mathml/convert`

### Parameters

Parameter | Required?  | Data type
----|------|----
asciiMath | yes | string
mathml | yes | string

## Response

JSON [MathML Conversions](#HMathML Conversions)

## Example
http://23.251.135.48:1337/mathml/convert?mathml=%3Cmath%3E%3Cmrow%3E%3Cmi%3Ey%3C%2Fmi%3E%3Cmo%3E%26%23x2212%3B%3C%2Fmo%3E%3Cmsub%3E%3Cmi%3Ey%3C%2Fmi%3E%3Cmn%3E1%3C%2Fmn%3E%3C%2Fmsub%3E%3C%2Fmrow%3E%3C%2Fmath%3E

## Get mathML

`GET http://localhost:1337/mathml/:id`

### Parameters

Parameter | Required?  | Data type
----|------|----
:id | yes | string

## Response

JSON [MathML Conversions](#HMathML Conversions)

# Data Types

## MathML Conversions

| Name | Type | Description
----|------|----
input | string | This will always be mathML
svg | string | svg markup 
altText | string | alt text for mathML
log | string | mathoid log
success | boolean | true on success
mathML | string | mathML markup
asciiMath | string | original ascii math
cloudUrl | string | url to mathML stored in the cloud


