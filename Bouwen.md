### 21-03-2023

Heb besloten dat ik opnieuw begin met de website, dit om mezelf aan te leren hoe ik zelfstandig een project op kan zetten in nodeje. En omdat er stukken code anders kan op een andere manier, daarbij heb ik een paar issues die ik gelijk mee kan pakken. 

Ik ben begonnen met de header anders in te delen, nu heb ik de teams-flags, score en input buttons in de header. De input buttons had ik nog niet en is mooie nieuwe feature.

Ik werk nu een stuk meer flexbox en begin daar echt mijn weg in te vinden

```css

header {
  display: flex;
  justify-content: space-between;
  background-color: #5e92c6;
  border-radius: 0 0 0.6rem 0.6rem;
  height: 6.5rem;
}

.info-game {
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 0 auto;
  width: 30%;
}

.scored-points {
  display: flex;
  align-items: center;
  margin: 0 auto;
}
```

Daarnaast zijn alle spelers nu overzichtelijk naast elkaar en de kaartjes zijn kleiner, dit heb ik gedaan met flex-wrap.

```css
.teamplayers-left,
.players-scored,
.teamplayers-right {
  border-radius: 0.6rem;
  border: solid white 2px;
  width: 30%;
  height: 100%;
  padding: 1rem;
  flex-wrap: wrap;
}
``` 

***

Tijdens het bouwen ben ik tegen verschillende dingen aangelopen, een voorbeeld. Voor ultitv hadden wij nog geen rest api daarom werkte wij met json files die gehost waren op github. 

Het werkt eigenlijk hetzelfde als de rest api, maar omdat nu de rest api beschikbaar is moeten we dit met elkaar combineren. Dit ging gepaard met wat errors.

Dit stukje gaat over posten.

```js
app.post("/form", (request, response) => {
  request.body.answers = [
    {
      content: request.body.content,
      questionId: request.body.question,
    },
  ];

  postJson(postUrl, request.body).then((data) => {
    let newPlayer = { ...request.body };

    if (data.success) {
      response.redirect("/?memberPosted=true");
    } else {
      const errormessage = `${data.message}: Mogelijk komt dit door de slug die al bestaat.`;
      const newplayer = { error: errormessage, values: newPlayer };
    }
    response.redirect("/");
  });
});
```

Het laatste stukje verwijst naar mijn home page (index.ejs) zonder de redirect kan de pagina niet de data ophalen wat nodig is om de het formulier te zien. Dit probleem heb ik nog niet verholpen. Wat er nu gebeurd is dat, na het verzenden van het formulier je automatisch terug wordt gestuurd naar de home pagina. 


***


Tijdens het posten wil ik eigenlijk dat de pagina ververst wordt als er nieuwe data beschikbaar is, ik kwam tot de conclusie dat ik niet eenvoudig is en moet hier veel tijd aan besteden.

Nu heb ik een andere oplossing, deze functie ververst de hele pagina om de zoveel seconden. Het is iets maar nog niet wat het moet zijn.

```js 
setTimeout("window.location.reload();", 10000);
```