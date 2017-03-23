# Welcome to Hack
Hack is a content management system with a templateable page variable builder. It is built on a 3 layer system which I have not seen implemented like this before.

- Front end templates
- Backend templates
- Client input

The theory behind the system is that no page is the same. And I felt that all the systems forgot that and tried to force you into place where you don't want to be. That place for me was making exceptions in the code and output to just make it work. 

## Front end templates
When programming as a front ender you typically expect your variables in one place and creating output with it (the basics). A class for a wysiwyg, a class for a link and so on. Hack will give you just that and more. Hack is built in a wat that an output variable can also be function (class) giving you easier access to builders and values that you need.

For example take the output for an image:
```php
echo $page->header_image; // will result in full url with browser cache token
echo $page->header_image->url; // will output same as above, but without cache token
echo $page->header_image->has(); // will return a boolean based on existance 
```



