# Europa Quiz

Interactieve quiz om de landen en hoofdsteden van Europa te leren.

**Speel de quiz:** [fbl.github.io/europa](https://fbl.github.io/europa/)

## Modi

- **Waar is** — een land en hoofdstad worden getoond, klik het juiste land aan op de kaart
- **Klik** — klik zelf een land aan en typ de naam en hoofdstad
- **Hoofdsteden** — een land licht op op de kaart, typ de hoofdstad
- **Land + Hoofdstad** — een land licht op, typ zowel de naam als de hoofdstad
- **Rapport** — bekijk je voortgang
## Rapport

Het rapport toont je voortgang gebaseerd op de **Land + Hoofdstad** modus — de moeilijkste categorie waar je zowel het land als de hoofdstad moet kennen. Bovenaan staan statistieken (geleerd, te leren, percentage) en een kleurenbalk van rood (nieuw) tot groen (geleerd). Daaronder een lijst van alle landen gesorteerd op niveau: landen die je niet kent staan bovenaan, geleerde landen onderaan.

## Spaced repetition

De quiz gebruikt een eenvoudig spaced repetition systeem met 5 dozen (0-4). Landen die je niet kent komen vaker terug, landen die je goed kent minder vaak. Eén fout antwoord stuurt een land terug naar doos 0. Voortgang wordt opgeslagen in je browser (localStorage). Er is een kleine reset-knop rechtsonder om alles te wissen.

## Hints

Bij Hoofdsteden en Land + Hoofdstad kun je op de 💡-knop klikken voor een hint die letter voor letter onthult. Een hint gebruiken telt als fout antwoord.

## Aanpassen

Bewerk `landen.json` om landen in of uit te schakelen. Zet `"actief": false` bij landen die je uit de quiz wilt halen.
