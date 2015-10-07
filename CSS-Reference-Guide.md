The latest version of CSS is CSS3

The file extension for CSS is ".css"

CSS3 is used to style HTML5 documents. HTML5 displays the content while CSS decorates the look of the web page. There are 2 ways that CSS can be used to affect the HTML file. The CSS code can be declared within the `<style>` tags, inside the HTML5 file itself(usually in the `<head>` tag). Another way that CSS can be used is in an external file. HTML5 would import the file using the `<link rel="stylesheet" type="text/css" href="Name of the CSS file.css">` tag and execute any CSS commands that are in it.

This wiki page will discuss how to go about using both types of HTML styling


***
Inline(inside the HTML document)

The `<style>` tags can be declared inside of the `<head>` tag, so that it is easier for future inspectors know where to look for your CSS code. It's not a requirement for the `<style>` tags to be in the `<head>`, however. The `<style>` tags can be declared anywhere in the HTML document, as long as they are between the `<html>` tags

The basic layout for inline CSS code is as follows:

`<style>`  
``Selector(object that you want to select){``

``property: value;``

``}``

`</style>`  
Note: The browser does not care about white space. You can do it in paragraphs or on a single line. The browser does care about whether or not you are opening and closing your brackets correctly and if you are adding the semicolon after the value. The code above and the code below look exactly the same to the browser:

`<style>Selector{property:value;}</style>`

An example of this code in action would look like this:

`<style>`  
`h1{`

`font-size: 75px(pixels);`

`}`  
`</style>`  
This code will search the HTML document for all the `<h1>` tags, and change their sizes to 75 pixels. There are many different types of properties that CSS can affect such as font-family, font-size, font-color, background-color, etc.

A full look at the code in practice can look like this:

`<html>`  
`<head>`  
`<style>  
h1{font-size:75px;color:red;text-align:center;}  
html{background-color:blue;}  
</style>`  
`<title>Tab Title</title>`  
`</head>`

`<body>`

`<h1>Welcome to my Webpage!</h1>`
`</body>`

`</html>`  
If you were to copy the code, put it in a text editor with the ".html" extension, and display it in your browser, you would get a blue background with bright red text.

If a web developer was wanting to affect only one tag at a time, or affect a group of tags apart from other tags, IDs and Classes would be used for this situation.

An id is used when you are only planning on affecting one set of tags out of a group of tags

A class would be used to affect entire specific groups of tags

An id would use '#', which would preface the selector

A class would use '.' to preface the selector

Here is an example of these 2 types in action

`<html>`  
`<head>`  
`<style>`  
`html{`  
`background-color: gray;`  
`}  `  
`.group{`  
`color: red;`
`text-align: center;`
`}  `  
`#thatOneGuy{`  
`color: green;`
`text-align: left;`  
`}`

`</style>`  
`<title>Tab Title</title>`  
`</head>`  

`<body>`  

`<h1 class= "group">We're affected by the "group" class!</h1>  `  
`<h1 class= "group">We're affected by the "group" class!</h1>  `  
`<h1 class= "group">We're affected by the "group" class!</h1>`  
`<h1 id= "thatOneGuy">But not me!</h1>`  
`</body>`  

`</html>`

***