This wiki is primarily for further documentation regarding the resources linked in the README.md.

# widgets.vvo-online.de

## Abfahrten

Get a list of upcoming departures from a given stop with a few filter options.

### Request

GET `http://widgets.vvo-online.de/abfahrtsmonitor/Abfahrten.do`

Params:
 - `hst`: String = Name of the stop
 - `vz`: Int = Time offset
 - `ort`: String = City to further specify the stop
 - `vm`: String = Allowed transport modes, see below
 - `lim`: Int = Maximum number of results, 0 for all
 - `timestamp`: Int = Unix timestamp
 - `iso` n/a

Possible transport modes are listed [here](http://widgets.vvo-online.de/abfahrtsmonitor/Verkehrsmittel.do). Currently included are `Rufbus`, `Fähre`, `Regionalbus`, `S-Bahn`, `Seil-/Schwebebahn`, `Stadtbus`, `Straßenbahn`, `Zug`.

### Response

```js
[
  [
    "4", // Line identifier
    "Radebeul West", // Destination
    "1" // Time in minutes until arrival
  ],
  [
    "1",
    "Prohlis",
    "2"
  ]
]
```

```
curl -X "GET" "http://widgets.vvo-online.de/abfahrtsmonitor/Abfahrten.do?hst=postplatz&vz=0&ort=Dresden&lim=2&timestamp=1487172338"
```

## Haltestelle

Find specific stops given a partial name or search query.

### Request

GET `http://widgets.vvo-online.de/abfahrtsmonitor/Haltestelle.do`

Params:
 - `ort`: String = City
 - `hst`: String = Stop name

### Response

```js
[
  [
    [
      "Dresden"
    ]
  ],
  [
    [
      "Helmholtzstraße",
      "Dresden",
      "33000742"
    ]
  ]
]
```

```
curl -X "GET" "http://widgets.vvo-online.de/abfahrtsmonitor/Haltestelle.do?ort=Dresden&hst=Helmholtz"
```
