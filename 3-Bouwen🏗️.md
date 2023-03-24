## meerdere api links
Ik wilde meerdere api pagina's inladen zo ik heb de url afgebroken in meerdere stukken verdeeld, zodat ik de api op meerder manieren aan elkaar kan maken. Er is vast wel een mooiere manier om dit te doen, maar daar moet ik even naar kijken.
```js
const baseurl = 'https://api.vervoerregio-amsterdam.fdnd.nl/api/v1'
const slug = '/principes'
const urls = '/urls'
const websites = '/websites'
const url = baseurl + slug

const url_data = await fetch(baseurl + urls + '?first=300'). then((response) => response.json())
const website_data = await fetch(baseurl + websites). then((response) => response.json())
const data = await fetch(url). then((response) => response.json())

```