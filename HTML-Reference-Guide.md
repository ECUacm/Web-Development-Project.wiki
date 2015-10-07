The current version of HTML is HTML5

The file extension for HTML5 is ".html"

The basic layout for an HTML5 webpage involves the `<html>,<head>,<title>,and <body>` tags

There are 2 types of tags. Opening and closing, and stand alone tags

`<opening>` anything between the tags is affected by the tags `</ending>`

`<This tag exists on its own>`- when I show a stand alone tag, I will preface it with the abbreviation "SA", which means "Stand Alone"

`<!--This is a comment. Comments inside the document will be ignored by the browser. Comments are meant to just be notes for future web developers to look over when they edit your code-->`

The     `<html>`     tag is required so that the browser will understand how to go about rendering the file you give it. Everything you code MUST go between the <html> tags.

The     `<head>` tag is where you put the technical information, such as importing an external file(CSS, JavaScript, etc.). It is also where you would put the `<script>` tags, if you were putting JavaScipt directly into your webpage

In the `<head>` tag, and external CSS file can be imported by adding the tag `<link rel="stylesheet" type="text/css" href="Name of CSS file.css">`(be sure to add the ".css" file extension). You can also import an external JavaScript file using `<script src="Name of JavaScript file.js"></script>`(be sure to add the ".js file extension")

The `<title>` tag is designed for the sole purpose of naming the tab that the webpage is rendered in. This is just meant to help viewers to know where they are on your website

The `<body>` tag is where you will be putting the bulk of your content, like paragraphs, tables, pictures, etc.

`<h1>-<h6>` = Headers. The `<h1>` tag is the largest header. As you get closer to `<h6>` the header will get smaller  
`<p>` = Paragraphs. Adding sets of `<p>` after one another will result in new paragraphs  
`<br>`(SA) = Line Break. This tag simply skips the next line. Can be used to add spaces between paragraphs  
`<hr>`(SA) = Horizontal Line. Generates a horizontal line that breaks content up into sections  
`<a href = "Insert a web link"></a>` = Links whatever is between the tags to the website you linked it to. Images and text will both be affected by the tags and will connect to the web link  
`<img alt= "text that will replace the image" src= "link to image" height= "number" width= "number">`(SA) = Inserts an image. You can determine the size of the image within the tag itself. If the image doesn't render for some reason, "alt" insures that something will show up in its place  
`<b>` = Bold. Bolds the text between the tags  
`<i>` = Italics. Italicizes the text  
`<sub>` = Subscript. Shrinks the text and lowers it below the sentence line  
`<sup>` = Superscript. Shrinks the text and raises it above the sentence line  
`<mark>` = Marked. Highlights the text  
`<u>` = Underline. Underlines the text  
`<del>` = Deleted. Can be used to show how a webpage's content has been changed

`<ul>` = Unordered List. Contains only bulletins  
`<ol>` = Ordered List. Contains numbers, letters, roman numerals, etc.  
`<li>` = Individual lines in the list. The style of the lines depend on the type of list

`<table>` = Table. A grid that organizes information  
`<th>` = Table Header. The `<th>` tag ensures that each column in the `<table>` will have a title  
`<tr>` = Table Row. All the individual cells will go within the `<tr>` tags. The `<tr>` tags will always go between the `<table>` tags  
`<td>` = Table Cell. The `<td>` tags house the actual content within the `<table>`  
(I will discuss how to style a table in the CSS Instructions Wikipage)

`<button type= "button">Click me!</button>` = Button. With JavaScript, you can give the button functionality  
`<input type= "input" name= "Insert name for input" placeholder= "optional" value= "Text that can serve as a placeholder before user interaction">`(SA) = Input Box. User can input content to be processed by JavaScript. The type can be replaced with "password", so when the user inputs text, it will output bullet points instead

Last Edit: October 5th, 2015

 