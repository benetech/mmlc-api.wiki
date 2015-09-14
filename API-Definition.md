## Table of Contents
* [Base Path](#user-content-base-path)
* [Authentication](#user-content-authentication)
* [Resource Descriptions](#resource-descriptions)
  * **[Equations](#user-content-equations)**
    * [Convert MathML/LaTeX/AsciiMath](#user-content-convert-mathmllatexasciimath)
    * [Get Equation as JSON](#user-content-get-equation-as-json)
    * [Download component](#user-content-download-component)
    * [Submit feedback for equation](#user-content-submit-feedback-for-equation)
    * [Convert MathML/LaTeX/AsciiMath to SVG file](#user-content-convert-mathmllatexasciimath-to-svg-file)
    * [Get a User's Equations](#user-content-get-a-users-equations)
    * [Get a User's Feedback](#user-content-get-a-users-feedback)
  * **[HTML5 Uploads](#user-content-html5-uploads)**
    * [Convert equations in HTML5](#user-content-convert-equations-in-html5)
    * [Get HTML5 as JSON](#user-content-get-html5-as-json)
    * [Download HTML5 source file](#user-content-download-html5-source-file)
    * [Download HTML5 output file](#user-content-download-html5-output-file)
    * [Get a User's Uploads](#user-content-get-a-users-uploads)
  * **[Users](#user-content-users)**
    * [Register](#user-content-register-user)
    * [Login](#user-content-login-user)
    * [Logout](#user-content-logout-user)
* [Data Types](#data-types)
  * [Equation](#user-content-equation)
  * [HTML5](#user-content-html5)
  * [Component](#user-content-component)
  * [Feedback](#user-content-feedback)
  * [User](#user-content-user)

***

## Base Path 

In the hosted version of the MathML Cloud API, the URLs begin with https://mathmlcloud.org/.

If you are running the system in your own server environment, the URLs will begin with the hostname that you have defined. 

***

## Authentication

To associate equations, uploads, and feedback with a user:

1. [Register](#user-content-register-user),
1. [Login](#user-content-login-user),
1. Send the user's access token with any POSTS to [equation](#user-content-convert-mathmllatexasciimath), [HTML5](#user-content-convert-equations-in-html5), or [feedback](#user-content-submit-feedback-for-equation).

You can also get reports of equations, HTML5 uploads, and feedback submitted by the user by calling [my equations](#user-content-get-a-users-equations), [my feedback](#user-content-get-a-users-feedback), or [my uploads](#user-content-get-a-users-uploads) respectively.

## Resource Descriptions

### Equations 

#### Convert MathML/LaTeX/AsciiMath

`POST https://mathmlcloud.org/equation`

##### Parameters

Parameter | Required?  | Data type
----|------|----
math | yes | string
mathType | yes | enum ('AsciiMath', 'MathML', 'TeX')
svg | no | boolean
png | no | boolean
mml | no | boolean
description | no | boolean
access_token | no | string

##### Response

[Equation as JSON](#equation)

##### Convert Math Example 

Ascii input

    curl -X POST -d "math=a*b" -d "mathType=AsciiMath" -d "png=true" -d "description=true" https://mathmlcloud.org/equation

JSON Response: 

    { "cloudUrl" : "https://mathmlcloud.org/equation/5488dbf432d2e2e1286d580b",
    "components" : [ { "createdAt" : "2014-12-10T23:49:16.246Z",
        "equation" : "5488dbf432d2e2e1286d580b",
        "format" : "png",
        "id" : "5488dbfc32d2e2e1286d580c",
        "source" : "<img src=\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACYAAAAPCAYAAACInr1QAAAAIGNIUk0AAHomAACAhAAA+gAAAIDoAAB1MAAA6mAAADqYAAAXcJy6UTwAAAAEZ0FNQQAAsY58+1GTAAAAAXNSR0IArs4c6QAAAAZiS0dEAP8A/wD/oL2nkwAAAAlwSFlzAAAWJQAAFiUBSVIk8AAAAchJREFUeNrF1U8oBFEcB/DdQQ4OJAc2ilZW60/sgZWD/DtQoqQoiYtSDpycSEpSkouDi4twkOTfRUKhcFC2SImSf0Wtgy1sS76vvlOv1zBbpubVpzc782bf7735zW+cDnvaELghCT7gFMblAbE2BZYPxZANF7CmDoixKbAlWIc+uOQOhuUBmsO+1sj+GULqRTsDa2B/Z3TR6FGKhByBXiiBB+iCQ4sDm4Q3uIYeqIItiBgF5oU98POGWujktsfBrkVBpcIgj11wC6XQDTPwrSk7tQkJUA0tXEUivDJJrWpt7K+ggHMFIBcm1HKxCJkMLsBzddxVkQerJpN5+doHuaDQH2NbpXqmj/tknycnfxHz6QvmpD/wQTy8mEwk2hSLpqhPoyZjc/g2bkjnXOzDcmDNkAxPys5ksD+I4vH0wxFsw5hJmRBpcyOdS4c0Hs8bVf5HfiL0Jh7tO8zCCpzB8C8TnkNZFAuokeqX3tohixuzoNaxiFJ9fQzsHlKgAo4tSPwQF68pNc0JTWodE8ldzsTzQIf0mRA3FHLnBiwITJSGSs7lZgr4+WbuqIEF+ag8zCsR0DRXpge3L9/4jybmWuZivfxdDyfyoB/Vm2BjyGQdPgAAAABJRU5ErkJggg==\" alt=\"a dot b\" />",
        "updatedAt" : "2014-12-10T23:49:16.246Z"
      },
      { "createdAt" : "2014-12-10T23:49:16.247Z",
        "equation" : "5488dbf432d2e2e1286d580b",
        "format" : "description",
        "id" : "5488dbfc32d2e2e1286d580d",
        "source" : "a dot b",
        "updatedAt" : "2014-12-10T23:49:16.247Z"
      }
    ],
    "createdAt" : "2014-12-10T23:49:08.648Z",
    "id" : "5488dbf432d2e2e1286d580b",
    "math" : "a*b",
    "mathType" : "AsciiMath",
    "updatedAt" : "2014-12-10T23:49:08.649Z"
    }

***

#### Get Equation as JSON

`GET https://mathmlcloud.org/equation/:id`

##### Parameters

Parameter | Required?  | Data type
----|------|----
:id | yes | string

##### Response

[Equation as JSON](#equation)

##### Equation as JSON Example

    curl https://mathmlcloud.org/equation/5488dbf432d2e2e1286d580b

Response:

    { "components" : [ { "createdAt" : "2014-12-10T23:49:16.246Z",
        "equation" : "5488dbf432d2e2e1286d580b",
        "format" : "png",
        "id" : "5488dbfc32d2e2e1286d580c",
        "source" : "<img src=\"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACYAAAAPCAYAAACInr1QAAAAIGNIUk0AAHomAACAhAAA+gAAAIDoAAB1MAAA6mAAADqYAAAXcJy6UTwAAAAEZ0FNQQAAsY58+1GTAAAAAXNSR0IArs4c6QAAAAZiS0dEAP8A/wD/oL2nkwAAAAlwSFlzAAAWJQAAFiUBSVIk8AAAAchJREFUeNrF1U8oBFEcB/DdQQ4OJAc2ilZW60/sgZWD/DtQoqQoiYtSDpycSEpSkouDi4twkOTfRUKhcFC2SImSf0Wtgy1sS76vvlOv1zBbpubVpzc782bf7735zW+cDnvaELghCT7gFMblAbE2BZYPxZANF7CmDoixKbAlWIc+uOQOhuUBmsO+1sj+GULqRTsDa2B/Z3TR6FGKhByBXiiBB+iCQ4sDm4Q3uIYeqIItiBgF5oU98POGWujktsfBrkVBpcIgj11wC6XQDTPwrSk7tQkJUA0tXEUivDJJrWpt7K+ggHMFIBcm1HKxCJkMLsBzddxVkQerJpN5+doHuaDQH2NbpXqmj/tknycnfxHz6QvmpD/wQTy8mEwk2hSLpqhPoyZjc/g2bkjnXOzDcmDNkAxPys5ksD+I4vH0wxFsw5hJmRBpcyOdS4c0Hs8bVf5HfiL0Jh7tO8zCCpzB8C8TnkNZFAuokeqX3tohixuzoNaxiFJ9fQzsHlKgAo4tSPwQF68pNc0JTWodE8ldzsTzQIf0mRA3FHLnBiwITJSGSs7lZgr4+WbuqIEF+ag8zCsR0DRXpge3L9/4jybmWuZivfxdDyfyoB/Vm2BjyGQdPgAAAABJRU5ErkJggg==\" alt=\"a dot b\" />",
        "updatedAt" : "2014-12-10T23:49:16.246Z"
      },
      { "createdAt" : "2014-12-10T23:49:16.247Z",
        "equation" : "5488dbf432d2e2e1286d580b",
        "format" : "description",
        "id" : "5488dbfc32d2e2e1286d580d",
        "source" : "a dot b",
        "updatedAt" : "2014-12-10T23:49:16.247Z"
      }
    ],
    "createdAt" : "2014-12-10T23:49:08.648Z",
    "id" : "5488dbf432d2e2e1286d580b",
    "math" : "a*b",
    "mathType" : "AsciiMath",
    "updatedAt" : "2014-12-10T23:49:08.649Z"
    }

***

#### Download component

`GET https://mathmlcloud.org/component/:id`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

##### Response

Component as a file or a string. 

Format | Response Type
----|------
svg | file
mml | file
png | string (`<img />` with alt text)
description | string

***

#### Submit feedback for equation

`POST https://mathmlcloud.org/equation/:id/feedback`

##### Parameters

Parameter | Required?  | Data type
----|------|----
comments | yes | string
components | no | integer or array of integers
access_token | no | string

##### Response

[Feedback as JSON](#feedback)

***

`POST https://mathmlcloud.org/feedback` (deprecated)

##### Parameters

Parameter | Required?  | Data type
----|------|----
equation | yes | integer
comments | yes | string
components | no | integer or array of integers
access_token | no | string

##### Response

[Feedback as JSON](#feedback)

***

#### Convert MathML/LaTeX/AsciiMath to SVG file

`POST https://mathmlcloud.org/equation/svg`

##### Parameters

Parameter | Required?  | Data type
----|------|----
math | yes | string
mathType | yes | enum ('AsciiMath', 'MathML', 'TeX')

##### Response

Accessible SVG file

***

#### Get a User's Equations

`GET https://mathmlcloud.org/myEquations`

##### Parameters

Parameter | Required?  | Data type
----|------|----
access_token | yes | string

##### Response

Array of [Equations](#user-content-user) as JSON

***

#### Get a User's Feedback

`GET https://mathmlcloud.org/myFeedback`

##### Parameters

Parameter | Required?  | Data type
----|------|----
access_token | yes | string

##### Response

Array of [Feedback](#user-content-feedback) as JSON

***

## HTML5 Uploads

#### Convert equations in HTML5
Upload an HTML5 file and all MathML, LaTeX, and Ascii Math equations embedded in the file will be replaced by the chosen format. Because conversion can take a while, the process is asynchronous. After uploading, poll [HTML5 as JSON](#html5-as-json) until status is 'completed.' The converted HTML5 will be available for download at that point.

`POST https://mathmlcloud.org/html5`

Parameter | Required?  | Data type
----|------|----
outputFormat | yes | enum ('svg', 'png', 'description', 'mml')
html5 | yes | file
access_token | no | string

##### Response

202 Accepted [HTML5 as JSON](#html5)

##### Example HTML5 Upload

    curl -F "outputFormat=svg" -F "html5=@asciimath.html" https://mathmlcloud.org/html5

***

#### Get HTML5 as JSON

`GET https://mathmlcloud.org/html5/:id`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

##### Response

[HTML5 as JSON](#html5)

***

#### Download HTML5 source file

`GET https://mathmlcloud.org/html5/:id/source`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

##### Response

Original HTML5 file.

***

#### Download HTML5 output file

`GET https://mathmlcloud.org/html5/:id/output`

Parameter | Required?  | Data type
----|------|----
id | yes | string 

##### Response

HTML5 file with all equations replaced with selected output format.

***

#### Get a User's Uploads

`GET https://mathmlcloud.org/myUploads`

##### Parameters

Parameter | Required?  | Data type
----|------|----
access_token | yes | string

##### Response

Array of [HTML5 Uploads](#user-content-html5) as JSON

***

### Users

#### Register User

`POST https://mathmlcloud.org/user`

##### Parameters

Parameter | Required?  | Data type
----|------|----
firstName | yes | string
lastName | yes | string
username | string | email address
organization | string | sting
organizationTypes | no | enum ("K-12 Education", "Post-Secondary Education", "Learning Management System", "Academic Administration", "Original Content Author", "Publisher / Product Owner", "Service Provider", "Classroom Instructor", "Other")
termsOfService | yes | boolean
role | string | enum ("user")

##### Response

[User as JSON](#user-content-user)

***

#### Login user

`POST https://mathmlcloud.org/login`

##### Parameters

Parameter | Required?  | Data type
----|------|----
username | yes | string
password | yes | string

##### Response

[User as JSON](#user-content-user)

***

#### Logout user

`GET https://mathmlcloud.org/logout`

##### Parameters

Parameter | Required?  | Data type
----|------|----
access_token | yes | string

##### Response

String, "logout successful"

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

### User
| Name | Type | Description
----|------|----
id | integer | id of user
firstName | string | First name
lastName | string | Last name
username | string | Email address of user
organization | string | Name of organization
organizationTypes | array | Organization types ("K-12 Education", "Post-Secondary Education", "Learning Management System", "Academic Administration", "Original Content Author", "Publisher / Product Owner", "Service Provider", "Classroom Instructor", "Other")
termsOfService | boolean | User has agreed to the terms of service
role | string | Currently, user is the only supported role
access_token | string | Access token for user
createdAt | timestamp | time and date feedback was created
updatedAt | timestamp | time and date feedback was updated