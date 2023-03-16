

# Code global scope URL's, Import en App.set :


```js

import express from 'express'

const url = 'https://zoeken.oba.nl/api/v1'
const activityURL = url + '/search/?q=special:all%20table:activiteiten&authorization=16c19e6083308c984c452600134989ba&output=json'
const bookURL = url + '/search/?q=boek&authorization=1e19898c87464e239192c8bfe422f280&refine=true&output=json'
const courseURL = url + '/search/?q=special:all%20table:jsonsrc&authorization=16c19e6083308c984c452600134989ba&output=json'
// Maak een nieuwe express app
const app = express()

// Stel in hoe we express gebruiken
app.set('view engine', 'ejs')
app.set('views', './views')
app.use(express.static('public'))
```