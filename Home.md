# Welcome to Hack

Hack is a content management system with a templateable page variable builder. It is built on a 3 layer system which I have not seen implemented like this before.

- frontend templates
- backend templates
- client input

A frontend template will always have sections where text and images need to be altered or inserted. Backend usually makes a fit in the custom built content management system. Hack takes away the need for a custom build management systems and gives you a pool of inputs to choose from and place where you want. 
The values of these inputs can be altered by the copywriter/client and are passed on to the frontend so they can do their magic.


## How does it work

Well, I went back to the basics and found that all parts of a url are part of a namespace and can therefore be split in templates. For example, there is a more than fair chance that every url that begins with ```http://[domain']/users/[slug]``` will use the same template with the same variables. But almost certain these variables are not the same as on the page that starts with ```http://[domain]/faq/[slug]```. So Hack is built on this assumption and therefore all pages reside in 1 table which are split up in templates. The templates have a namespace in the form of predefined url (prepend url) like ```http://[domain']/users/``` and a slug to define them further ```http://[domain']/users/[users name]```. Within each template inputs can be added. A selection of these inputs are: text, textarea, wysiwyg, image, checkbox, select, and so forth. The inputs can also be dragged to put them in a specific order. 


## But what about custom modules

Yes, what about them. Well, those are possible too. Hack is easily extended bij just extending on the base classes. Each method is also split into sections with callbacks. This makes it easy to replace an entire function or just a piece of it. By using this method you can do a lot with very little code or a lot with lots of code. Use it as you like.


This wiki will show you how it works.


