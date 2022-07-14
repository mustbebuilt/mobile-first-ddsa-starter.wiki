# The Concept of Mobile First
A requirement of this site is that it is mobile friendly.  In order to do this, we will follow a technique known as 'mobile first'.  This firstly involves designing a simple stylesheet for the site that will present the content in a mobile friendly fashion.  The benefits of this are:
1.	Focuses the designer on the key content.
2.	The 'mobile' stylesheet will download first - other stylesheets for larger screens (laptops, desktops) will only be downloaded if required - as such this approach is kinder on mobile user's data allowance.

## Adding Some Styles
There is already a file _css/mobile.css_.  Add the following CSS rule:

```css
body{
    font-family: Arial, Helvetica, sans-serif;
    padding:0;
    margin: 0;
}
```

## Attach the stylesheet

In the _index.html_ file attach the stylesheet with the link element.  This should be placed inside the `<head>` below the `<title>` ie
```html
    <title>Demo Mobile First Web Page</title>
    <link rel="stylesheet" href="css/mobile.css" />
```
When tested the font will change but nothing else.  The above CSS rule uses a CSS selector of `body`.  This will target every element in the `<body>`.  (See [https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Selectors)).

Add some more rules to style the `div` of class `headerContainer` and the `<h2>` element inside the `<header>`

```css
.headerContainer{
    background: rgba(0,0,0,0.8);
}
header h2{
    color:#fff;
} 
```
The above our examples of class selectors and contextual selectors respectively.  The `.headerContainer` indicates a class selector that will look for content in the HTML of class `headerContainer` for example:

```css
<div class="headerContainer">
```
The CSS rule of `header h2` is applied when the HTML document has contains a `<h2>` that is the child of a `<header>`.  If that scenario is found the rule is applied.

The content of the <div class="headerContainer"> should now have a black background.  We will tidy this up later.

