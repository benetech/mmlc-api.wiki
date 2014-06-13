# Base Path: TBD

# Documentation

See https://wiki.benetech.org/display/MATH/Home for full documentation.

# Conversion form

/ is an interactive form that allows the user to input Latex and receive:
* MathML 
* MathML Cloud URL
* SVG 
* Alt Text
* PNG (Not yet implemented)

# Resource Descriptions

## Request conversion of mathML/Latex

`GET http://23.251.135.48:12345/mathml/convert`

### Parameters

Parameter | Required?  | Data type
----|------|----
asciiMath | yes | string
mathml | yes | string
latex | yes | string

## Response

JSON [MathML Conversions](#HMathML Conversions)

## Example 

Latex input

http://23.251.135.48:12345/mathml/convert?latex=%5Csum_%7Bn%3D1%7D%5E%5Cinfty

MathML input

http://23.251.135.48:12345/mathml/convert?mathml=%3Cmath%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F1998%2FMath%2FMathML%22%3E%0A%20%20%3Cmstyle%20displaystyle%3D%22true%22%3E%0A%20%20%20%20%3Cmfrac%3E%0A%20%20%20%20%20%20%3Cmrow%3E%0A%20%20%20%20%20%20%20%20%3Cmi%3Ex%3C%2Fmi%3E%0A%20%20%20%20%20%20%3C%2Fmrow%3E%0A%20%20%20%20%20%20%3Cmrow%3E%0A%20%20%20%20%20%20%20%20%3Cmn%3E2%3C%2Fmn%3E%0A%20%20%20%20%20%20%3C%2Fmrow%3E%0A%20%20%20%20%3C%2Fmfrac%3E%0A%20%20%3C%2Fmstyle%3E%0A%3C%2Fmath%3E

## Get HTML response

`GET http://23.251.135.48:12345/mathml/:id`

## Get JSON response

`GET http://23.251.135.48:12345/mathml/:id?json`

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
mathML | string | MathML markup
asciiMath | string | original ascii math
cloudUrl | string | URL to MathML stored in the cloud
dataUri | string | base64 encoded PNG version of image
