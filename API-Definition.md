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

## Request conversion of mathML

`GET http://23.251.135.48:12345/mathml/convert`

### Parameters

Parameter | Required?  | Data type
----|------|----
asciiMath | yes | string
mathml | yes | string

## Response

JSON [MathML Conversions](#HMathML Conversions)

## Example
http://23.251.135.48:12345/mathml/convert?latex=%5Csum_%7Bn%3D1%7D%5E%5Cinfty

## Get Json response

`GET http://23.251.135.48:12345/mathml/:id`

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


