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
