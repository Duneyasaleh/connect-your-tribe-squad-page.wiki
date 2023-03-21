Ik heb een lessen van Justus gevolgd, hoe node en ejs werken, hoe  je gegevens uit Api haalt, hoe  je het filtert of gegevens definieert en valse gegevens maakt met behulp van krijn op donderdag en deze toevoegt aan de members. Ik had het echt nodig voor mijn idee.


```js

app.get('/', (request, response) => {

  let slug = request.query.squad || 'squad-b-2022'
  let orderBy = request.query.orderBy || 'name'
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC'

```

hier onder kan je zien hoe heb ik nep data toegevoegd aan de Api
```js
 fetchJson(squadUrl).then((data) => {
    data.squad.members = data.squad.members.map(function(member) {
      if (!member.residence) {
        member.residence = provincies[getRandomInt(maxFromProvincies)]
      }
      return member
    })
    data.provinces = provincies
    // response.render('index', data)

  const filtered = structuredClone(data)
  filtered.currentProv = null
  if (request.query.provincies) {
    
    filtered.currentProv = request.query.provincies
    filtered.squad.members = filtered.squad.members.filter((member) => member.residence == request.query.provincies)
   
  }
  response.render('index', filtered) 
```