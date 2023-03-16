## Ejs

Ik heb eerst een mapje views aangemaakt met daarin partials en vervolgens heb ik head.ejs en footer.ejs toegevoegd en ben ik gestart met maken van een navbar en een footer. Daarna heb ik de mapje index.ejs gemaakt en 3 verschillende sections boeken, activiteiten en cursussen. Uit de Api van Oba heb ik uit 3 onderwerpen data verzamelt (boeken, cursussen en activiteiten). Ik ben gestart met onderzoeken van Json file die wij hebben ontvangen van oba. Ik heb eerst opschreven wat ik exact nodig heb vanuit json file. 
( zie [Analyseren](https://github.com/ArexanK/Oba-server-side-rendering/wiki/🔎-Analyseren))


In views > partials staat head.ejs en footer.ejs.
De navbar heb ik in head.ejs gemaakt met logo en link naar detail pagina's. De footer staat in footer.ejs en voor de main section waar ik data aan heb gekoppeld in de index.ejs. 



### head.ejs
In de head.ejs heb ik mijn logo, navbar en zoekfunctie staan.
<img width="951" alt="Screenshot 2023-03-16 at 09 32 31" src="https://user-images.githubusercontent.com/94745953/225559719-4ec05d9c-90db-4efb-a815-04ba80a78b68.png">



```js
<%- include('./partials/head.ejs') %>

<section>
  <h2>Waar ben je op zoek?</h2>
  Zin om een nieuw boek te lezen of mee te doen aan een nieuw activiteit?
  <br />Hier vindt je een aantal suggesties!
</section>

  <section class="boekenOverzicht">
    <h2>boeken </h2>
 
    <% results.forEach(result => { %>
     
    <article class="boek">
      <img src="<%= result.coverimages %>" alt="boek">
      <h3> <%= result.titles[0] %></h3>
    </article>
     
     <% }) %>
  </section>
 
  <section class="activiteitOverzicht">
  </section>

  <section class="cursussenOverzicht">
</section>



  </body>
  </html>

<%- include('./partials/foot.ejs') %>
```
## Express
### Code global scope URL's, Import en App.set :


```js

import express from 'express'

const url = 'https://zoeken.oba.nl/api/v1'
const activityURL = url + '/search/(link activity)'
const bookURL = url + '/search/(link books)'
const courseURL = url + '/search/(link course)'
// Maak een nieuwe express app
const app = express()

// Stel in hoe we express gebruiken
app.set('view engine', 'ejs')
app.set('views', './views')
app.use(express.static('public'))
```


### Code get request en response voor data boeken, activiteiten en cursussen:

## 
```js
//BOEKEN
app.get('/search', (request, response) => {
    fetchJson(bookURL).then((data) => {
        let dataClone = structuredClone(data);


        if (request.query.titles) {

            dataClone.results.titles = dataClone.results.titles.filter(function (title) {
                return results.titles.includes(request.query.titles)
            })
        }

        response.render('index', dataClone)
    });
});

//ACTIVITEITEN
app.get('/search', (request, response) => {
    fetchJson(activityURL).then((data) => {
        let dataClone = structuredClone(data);


        if (request.query.titles) {

            dataClone.results.titles = dataClone.results.titles.filter(function (title) {

                return results.titles.includes(request.query.titles)
            })
        }

        response.render('index', dataClone)
    });
});

// DETAIL
app.get('/detail', (request, response) => {
    response.render('detail')
})

//COURSE
app.get('/search', (request, response) => {
    fetchJson(courseURL).then((data) => {
        let dataClone = structuredClone(data);


        if (request.query.titles) {

            dataClone.results.titles = dataClone.results.titles.filter(function (title) {

                return results.titles.includes(request.query.titles)
            })
        }

        response.render('index', dataClone)
    });
});
```

### Code portnummer om client side te bekijken:

```js// Stel het poortnummer in en start express
app.set('port', process.env.PORT || 8000)
app.listen(app.get('port'), function () {
    console.log(`Application started on http://localhost:${app.get('port')}`)
})

/**
 * Wraps the fetch api and returns the response body parsed through json
 * @param {*} url the api endpoint to address
 * @returns the json response from the api endpoint
 */
async function fetchJson(url) {
    return await fetch(url)
        .then((response) => response.json())
        .catch((error) => error)
}
```