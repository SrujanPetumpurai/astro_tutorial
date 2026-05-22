# Basics
- IT has files system like next, everthing inside pages is gonna be a web page,
- Components contains all the reusable components
- layouts folder contains , any layout you will use in multiple pages
## Layouts
- You define the layout here and then import the file in another page file and then you will you will `<slot/>` wherever you want the children of the layout to be rendered.
- you can also name ur slots in the layout page like `<slot name='header'/>` and then in the childrens page you can do 
```js
---
import BaseLayout.astro from '../layouts/BaseLayouts.astro'
---
<BaseLayout>
<header slot='header'>Nexon 250 <header/> //This will get rendered in the place of header slot defined in the layout page
<main> It's a beautiful car and blah blah blah<main/>//This will get rendered in the default slot place `<slot>`
</BaseLayout>
```