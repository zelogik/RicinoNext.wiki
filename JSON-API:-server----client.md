TODO: explain a little more each key/value definition.

Sent at each UI change :
```{
  "conf": {
    "laps": 40,
    "players": 4,
    "gates": 3,
    "light": 0,
    "light_brightness": 255,
    "state": 0,
    "names": [
      {
        "id": 1,
        "name": "xxxxx",
        "color": "xxxxx"
      },
      {
        "id": 2,
        "name": "xxxxx",
        "color": "xxxxx"
      },
      {
        "id": 3,
        "name": "xxxxx",
        "color": "xxxxx"
      },
      {
        "id": 4,
        "name": "xxxxx",
        "color": "xxxxx"
      }
    ]
  }
}
```

Sent when raceState change or every X sec:
```{
  "race": {
    "state": "WAIT",
    "lap": 0,
    "time": 0,
    "message": "test Char pointer"
  }
}
```

Sent only when raceState == RACE | FINNISH, and when new even detected
```{
  "live": {
    "rank": 3,
    "id": 4660,
    "lap": 2,
    "best": 8028,
    "last": 8028,
    "mean": 4014,
    "total": 8028,
    "gate": [
      2216,
      1744,
      1728
    ]
  }
}```
