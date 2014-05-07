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

# Data Types

## MathML Conversions

| Name | Type | Description
----|------|----


