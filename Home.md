
# Shooting Sports Scoring Protocol (JSON Spec)

This document describes the JSON-based protocol for configuring shooting sports sessions (Skeet, Sporting Clays, Trap, FITASC, etc.) and recording the score for each shooter. It is designed to be **flexible, extensible, and compatible with multiple disciplines**.

---

## 📦 General Structure

```json
{
  "session": {
    "name": "Session name",
    "date": "YYYY-MM-DD",
    "location": "Shooting field name",
    "discipline": "Skeet | Sporting Clays | Trap | FITASC",
    "rules": {
      "maxShotsPerStation": 4,
      "scoringMode": "hit-miss | points",
      "sequenceFixed": true | false
    },
    "stations": [ ... ]
  }
}
```

---

## 🧩 Station Structure

Each station (or stand) represents a stop where the shooter performs a series of shots.

```json
{
  "name": "Station 1 - Rabbit Run",
  "order": 1,
  "availableTargets": [
    {
      "id": "T1",
      "type": "Rabbit",
      "direction": "Rolling Left",
      "distance": 25
    },
    {
      "id": "T2",
      "type": "Incoming",
      "direction": "Center",
      "distance": 30
    },
    {
      "id": "T3",
      "type": "Teal",
      "direction": "Vertical Up",
      "distance": 35
    },
    {
      "id": "T4",
      "type": "Quartering Away",
      "direction": "Right-to-Left",
      "distance": 40
    }
  ],
  "presentation": [
    {
      "pairType": "report",
      "targetIds": ["T1", "T2"],
      "shoots": [
        { "shotNumber": 1, "targetId": "T1", "result": "hit" },
        { "shotNumber": 2, "targetId": "T2", "result": "miss" }
      ]
    }
  ]
}

```

---

## ✅ Supported Use Cases

| Discipline        | Supported | Details                                              |
|-------------------|-----------|------------------------------------------------------|
| Skeet             | ✅        | Fixed presentations per station                     |
| Trap              | ✅        | Single targets (`pairType: single`)                 |
| Sporting Clays    | ✅        | Multiple traps per station, dynamic pairings        |
| FITASC            | ✅        | Variable sequences per round                        |
| 5 Stand           | ✅        | Fixed stations, multiple target combinations        |

---

## 🔄 Dynamic Elements

- `availableTargets`: All traps available at a station.
- `presentation`: Targets selected and launched during this round.
- `rules`: Can be defined at the session level or overridden per station.

---

## 🎯 Presentation Types

- `report`: Second target is launched after shooting at the first.
- `simultaneous`: Both targets are launched at the same time.
- `single`: Single target only.

---

## 📊 Scoring

- `result`: `"hit"` or `"miss"` per shot.
- Future: can be extended to support numeric scores (`"result": 10`).

---

## 🧠 Model Advantages

- Compatible with different disciplines.
- Supports mixed sessions or tournaments.
- Extensible for notes, penalties, and observer comments.
- Easily integrable into mobile or web applications.

---

## 📘 Session Example (Sporting Clays)

```json
{
  "session": {
    "name": "Sporting Clays Challenge",
    "date": "2025-06-12",
    "location": "El Gavilán Range",
    "discipline": "Sporting Clays",
    "rules": {
      "maxShotsPerStation": 4,
      "scoringMode": "hit-miss"
    },
    "stations": [
      {
        "name": "Station 1",
        "order": 1,
        "availableTargets": [ ... ],
        "presentation": [ ... ]
      }
    ]
  }
}
```

---

## 🚀 Future Extensions

- Support for precision scoring
- Observer or referee notes
- Export to CSV / PDF
- Penalty rules for extra shots

---

## 🛠 Author

This protocol was designed to create flexible scoring apps for shooting sports and adapt to any style of game or tournament.

---
