JavaScript does not have any versions  

The file extension for JavaScript is ".js"  

JavaScript is a programming language designed to add functionality to webpages. It can be used to make `<button>`s respond to clicks, process `<input>`, rearrange parts of the web page, etc. JavaScript is an incredibly dynamic language whose potential can only be limited by the developer's imagination. There are entire software engines and web libraries that are based on JavaScript such as Node.js, AngularJS, JSON, etc.

Before getting to what JavaScript can do, it is important to understand the relationship between the Client and the Server.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Client-server-model.svg/2000px-Client-server-model.svg.png) 

When an user types a website's name into the address bar and hits "enter", the browser sends out the request into the internet and scans for the website's server. When it finds the server, it will request the webpage that the user is asking for, the server will give the browser the webpage, which has already been loaded with HTML, CSS, and Javascript code. The browser would then take that webpage back to the user and render it so that they can see it.

There are 2 ways that JavaScript can affect an HTML file. The code can be used within the `<script>` tags inside the HTML document, or it can be imported as an external file using the tag `<script src="Name of JavaScript file.js">
</script>`. It is good practice to put the link for the external file inside the `<head>` tags.

The way that you can begin testing JavaScript in your web browser is by trying to output some text inside the HTML document. The code that would be used to do this would be `document.getElementById("example").innerHTML = "This text was made by JavaScript";`

`<html>  `  
`<head>  `  
`<script>  `  
`document.getElementById("example").innerHTML = "This text was made by JavaScript";  `  
`</script>  `  
`</head>  `  
`<title>JavaScript example</title>  `  
`<body>  `  
`<h1 id= "example"></h1>  `  
`</body>  `  
`</html>`   
Note: If you are trying to affect groups of tags, use Class instead. All you have to do is exhange `getElementById("example")` with `getElementsByClassName("example")`. You would also swap out the word "id" inside the `<h1>` tag, with "class".

JavaScript can also be used to change CSS styles by 

 

