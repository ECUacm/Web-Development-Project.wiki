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





***
