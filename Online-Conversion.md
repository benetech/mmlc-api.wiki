## Table of Contents
* [Online Form](#online-form)
* [Convert a Single Equation](#convert-a-single-equation)
* [Convert an HTML5 File](#convert-an-html5-file)
* [Provide Feedback](#provide-feedback)
* [Register as a user](#register-as-a-user)

***

## Online Form

The resource returned at the root URL, "/" is an interactive form intended to allow you to try out the conversion features on small sets of data.

The form has two options:

1. Input a single equation as LaTeX, Ascii Math, or MathML and choose to receive any of multiple formats:
 * MathML 
 * SVG 
 * PNG
 * Text Description
 
2. Upload an HTML5 file that contains multiple equations and have all equations replaced with embedded accessible images, formatted either as SVG, PNG or MathML.

After generating the components, there is also the option to submit feedback.

***

## Convert a Single Equation

Enter an equation into the form field, indicate which format it is, and then select what formats you wish to receive. By default, all formats are selected.

The results will be rendered on the page, and will be downloadable as their HTML markup. If you choose "Text Description", then that text will be added to any of the image formats selected.
* For MathML, it will become alttext.
* For SVG, it will be a "desc" element.
* For PNG, it will be an "alt" attribute added to the "img" tag. 

***

## Convert an HTML5 File

Using the file selection button, choose a single HTML5 file that contains equations in AsciiMath, LaTeX or MathML format. MathML Cloud uses MathJax to do the initial equation conversion, so see the [MathJax documentation](http://docs.mathjax.org/en/latest/start.html#putting-mathematics-in-a-web-page) documentation if you have questions of how to format your math within HTML in order to be recognized.

The resulting images in the HTML5 output will all be in the format selected, regardless of the format in the input. They will also have a text description attached to the image markup, as described above.

***

## Provide Feedback

After conversion, each equation will be displayable on a page with all of its output formats rendered; for an HTML file, there will be a list of equations found, each with a link to display the results for that equation. On each equation page there is room to provide feedback on the conversion. This is feedback that will be viewable by any admin user of the system, and is meant to be a conduit for identifying improvements to either the image conversion or the text description creation.

***

## Register as a user

While the conversion form is available to anyone, there is also the option to create a user identity. This allows you to come back later and retrieve previous conversions. Anonymous users only have access to the conversion results at the time of conversion.

For the instance of this app that is hosted at https://mathmlcloud.org, registering also helps this project gauge the popularity and usefulness of the system for different segments of the industry, providing data that can help decide where to pursue future improvements.