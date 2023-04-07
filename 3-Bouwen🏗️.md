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

### inspiratie van [timo](https://github.com/DikkeTimo/the-web-is-for-everyone-interactive-functionality)
Na de vorige code review heb ik gezien dat [timo](https://github.com/DikkeTimo/the-web-is-for-everyone-interactive-functionality) het op een ander manier doet. Hij laat alle api pagina's in aan url vervolgend maakt hij een const aan dat alle elementen in de lijst worden gekoppeld aan een naam. Deze elementen doet hij in een nieuwe const zodat hij alle api pagina's inlaad met maar i const. Zo lees ik dit. Ik ga er van uit dat de `data1, data2, data3, data4 & data5` de zelfde volgorde is als in de `urls` lijst, zo ja dan zou ik het niet data 1/5 noemen maar met meer duidelijke namen. Dit is iets dat ik voor me zelf ga uittesten. 
```js
const urls = [
  [url] + "/game/943.json",
  [url] + "/game/943/statistics.json",
  [url] + "/facts/Player/8607.json",
  [postUrl],
  [apiUrl],
];
app.get("/", async function (request, response) {
  const [data1, data2, data3, data4, data5] = await Promise.all(urls.map(fetchJson));
  const data = { data1, data2, data3, data4, data5 };
  console.log(data);
  response.render("index", data);
});
```

## post field
ik heb ook een post field gemaakt waar ik een extra ding aan de api kan toevoegen. Ik vond dit best lastig om te maken & heb heb wat hulp gekregen van [Krijn Hoetmer](https://github.com/krijnhoetmer). Het ejs onderdeel dat kon ik goed maken maar het index.js onderdeel vond ik veel lastiger.
```js
<form method="post" action="/contact">
    <label for="name">Maak een naam <span>(verplicht)</span></label>
    <select id="name" name="websiteId">
        <% website_data.websites.forEach(website=> { %>
            <option value="<%= website.id  %>"><%= website.titel %></option>
        <%})%>
    </select>

    <label for="name">plaats een url <span>(verplicht)</span></label>
    <input id="name" type="url" required name="url">

    <input type="submit" />
</form>
```

Krijn heeft de code die ik moet gebruiken uit suus code gekopieerd en bij mij geplakt. Daarna moest ik uitvogelen hoe ik het moet aanpassen om het op mijn code te laten werken. Ik zie dat ik van sommige dingen moet aanpassen en het werk, maar mijn website is sloom en ik gebruik niet alles. Daarna heb ik aan krijn gevraagd waarom de redirect niet werken, het probleem is dat suus de namen volledig uitschrijft. Hierdoor werkte de code niet. Het helpt ook niet dat er in de code een mind fuck zit. 

```js
// haalt post data op
app.post('/contact', function(req, res) {
  console.log(req.body)
  // TODO voor Sascha :)
  // POST naar https://api.vervoerregio-amsterdam.fdnd.nl/api/v1/urls, de req.body

  const test = baseurl + urls
  postJson(test, req.body).then((data) => {
    let newURL = { ... req.body }
    console.log(JSON.stringify(data))
    if (data.data) {
      res.redirect('/toolboard') 
      // TODO: squad meegeven, message meegeven
      // TODO: Toast meegeven aan de homepagina
    } else {
      const errormessage = `${req.body.url}: URl bestaat al.`
      const newdata = { error: errormessage, values: newURL }
      
      res.render('contact', {newdata, website_data, active: '/contact' })
    }
  })
})

/**
 * postJson() is a wrapper for the experimental node fetch api. It fetches the url
 * passed as a parameter using the POST method and the value from the body paramater
 * as a payload. It returns the response body parsed through json.
 * @param {*} url the api endpoint to address
 * @param {*} body the payload to send along
 * @returns the json response from the api endpoint
 */
async function postJson(url, body) {
  return await fetch(url, {
    method: 'post',
    body: JSON.stringify(body),
    headers: { 'Content-Type': 'application/json' },
  })
    .then((response) => response.json())
    .catch((error) => error)
}
```

## terug naar grid
Ik heb bij een oude oevening geleerd hoe ik met grid werk. Ik vond het toen lastig en heb er niet meer naar omgekeken, maar ik wilde wel grid nog en keer gebruiken/leren. Bij deze website maak ik een verzamel pagina zo het lijk mij de perfecte tijd om met grid te oefenen. Ik heb een ontwerp gemaakt die ik mooi vind en ga deze na maken ([Bekijk ontwerp](https://github.com/Sascha-davidson/the-web-is-for-everyone-interactive-functionality/wiki/2-Ontwerpen-%F0%9F%8E%A8#verzamel-pagina)). personlijk vind ik dat het heel goed op de ontwerp lijkt. Ik heb wat problemen ge had met de url/dikte van de kaart maar met wat hulp van [Tom](https://github.com/tom-2810) & [Krijn](https://github.com/krijnhoetmer) is het gelukt om ze niet oneindig te laten stretchen. Hier zie je hoe ze er nu uit zien:

<img width="100%" alt="image" src="https://user-images.githubusercontent.com/112861160/227787994-07739a92-acd7-4262-a8bb-53c9f383e2e3.png">

## string in ejs
Ik heb zelf javascript in mijn ejs bestand gemaakt. Ik herinnerde van de presentaties vaan justus dat text een string is. Je kan van een string specifieke nummers pakken zoals de eerste 10 letters. dit heb ik gedaan op tekst die ik uit de api haal daar dat in mijn ejs dat aan te geven. Dit is iets waar ik voor mijn zelf trots op ben
```js
<p>
    <%= url.createdAt.slice(0, 10) %>
</p>
```

## dialog vs popover 
Ik kan dit gebruiken om mijn dialog te open, maar er is een issue. Het probleem is dat de focus anders zit. Bij een normale dialog (met js) word de focus geplaatst naar de element waar je in zet en zit je in dat element vast, maar bij de popover verwijdert de focus. Zelfs als het een dialog element is waar de popover op staat. Ik heb [Utilitybend](https://utilitybend.com/blog/open-ui-and-the-popover-api) & [Open UI](https://open-ui.org/components/popover.research.explainer/) gelezen om te kijken of het mij lukte om het te laten werken zoals ik wil maar het kan niet/nog niet. Nu is dit nog in de ontwikkeld face en kan het nog worden aangepast, maar mij lukte het niet om de fucus te zeten op mijn dialog met popover.

### popover
```js
<button class="card-cancel" popovertarget="some-popover" popovertargetaction="show"> open dialog, div, enz</button>

<dialog class="delete-card" id="some-popover" popover=”autofocus” role="dialog" >
  Delete
  <a href="test">test</a>
  <button class="basic-button" popovertarget="some-popover" popovertargetaction="hide">Close the popover</button>
</dialog>
```

### dialog
```js
<button class="basic-button" id="new-card-button">Check een nieuwe website </button>
<dialog id="new-card" class="new-card">
  <button class="basic-button" id="close" value="cancel">annuleren</button>
</dialog>
```
```js
const showDialog = document.getElementById("new-card-button");
const newDialog = document.getElementById("new-card");
const closeBtn = document.getElementById('close');

showDialog.addEventListener("click", () => {
  newDialog.showModal();
});

closeBtn.addEventListener('click', () =>{
  newDialog.close()
})
```

## Feature detection
Ik heb een feature detection moeten schrijven voor als ik iets gebruik dat nieuw is en niet door alle browser word gesport. Ik maak gebruik van een dialog, een dialog heeft javascript nodig om te werken. Ik heb zitten kijken naar alternatieven om dit probleem op te lossen, een van deze alternatieven is het gebruik van popover. popover is nog te nieuw om als een alternatieve te gebruiken zo ik heb ook verder zitten kijken. Het eerste idee was om een nieuwe pagina te maken waar je het formulier in kan vullen. [Krijn](https://github.com/krijnhoetmer) zij dat ik dit niet moet doen, omdat ik het dan op meerdere plekken moet onderhouden, een nieuwe route onderhouden en kan het niet onderop mijn huidige pagina? ja dat kan ook zo ik ben hier me verder gaan werken. Ik heb zitten kijken hoe de flow er uit ziet als werkende functie.

<img width="100%" alt="image" src="https://user-images.githubusercontent.com/112861160/228852729-807991a8-148f-4290-ac49-319aaff5390f.jpg">

### Hier ze je wat ik allemaal doe. 

```js
// als de activeringen functie in dialog zit voer het dan uit.
if ("showModal" in document.createElement("dialog")) {

  // dit is de div met mijn formulier er in
  const newCard = document.getElementById("new-card");

  // dit zijn de knoppen voor mijn formulier en dialog
  const showDialog = document.getElementById("new-card-button");
  const closeBtn = document.getElementById("close");

  // maakt de dialog aan
  const newDialog = document.createElement("dialog");

  // geeft de dialog css styling
  newDialog.className = "new-card-dialog";
  // zet new-card in mijn dialog
  newDialog.append(newCard);
  // plaatst mijn dialog in mijn body
  document.body.append(newDialog);

  // laat de link de dialog openen
  showDialog.addEventListener("click", (event) => {
    // laat de dialog openen
    newDialog.showModal();
    // zorcht er voor dat de link niet meer werkt
    event.preventDefault();
  });

  // laat de button zien op de website om de dialog te sluiten
  closeBtn.hidden = false;
    // button sluit dialog
  closeBtn.addEventListener("click", () => {
    newDialog.close();
  });
}
```

### met javascript

https://user-images.githubusercontent.com/112861160/229129151-384f18ba-b06f-41b4-bd6c-ddd28583b33c.mp4

### zonder javascript
https://user-images.githubusercontent.com/112861160/229128796-316a6de9-3d6e-410e-aed6-5125fbaa7af5.mp4

