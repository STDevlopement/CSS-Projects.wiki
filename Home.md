Hello anyone! Welcome to CSS PROJECT.
When you download files or code you agree terms of use.
Now let's start!

## st-style.css

In this library we taked all of needed styles(Ex. Dropdown menu).

### Work

When you coding your website you can add class txtleft (Text-align: left;) and text of block will be pressed against the left side
***
.
Example
`
.txtleft { text-align: left; }
<div class='txtleft'>
Some text
</div>
`
### Dropdown menu

Dropdown menus will be created for sites where jquery no need.
For download dropdown menu to your site you need:
1. Copy/Paste library to your site
2. Create ul with class "dropdown-menu"
`
<ul class='dropdown-menu'>
</ul>
`
3. Create any <li>
4. If you need dropdown create <ul> in <li>
`
<ul class='dropdown-menu'>
<li><a href='#'>Home</a></li>
<li class='menu-list'><a href'#'>Blog</a>
<ul class='menu-drop'>
<li><a href'#'>Blog 1</a></li>
</ul>
</li>
</ul>
`
5. If you need drop Left/Right add class **dropright** or **dropleft**
`
<ul class='dropdown-menu'>
<li><a href='#'>Home</a></li>
<li class='menu-list'><a href'#'>Blog</a>
<ul class='menu-drop'>
<li><a href'#'>Blog 1</a></li>
<li><a href'#' class='menu-list'>Blog 2</a>
<ul class='dropright'>
<li><a href'#'>Prolog</a>
</ul>
</li>
</ul>
</li>
</ul>
`
6. End.

### Tooltip

Tooltip will by created for simple tooltips.

### Work

Where you need tooltip add this code

`<input type='text' name='login'> <div><span class='tooltip' data-title='Login need for login in on site'>?</span></div>`

### Thanks for read this page

That's all

