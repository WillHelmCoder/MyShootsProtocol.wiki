
# Course Setter Module — Shooting Sports Scoring App

This document describes the purpose and structure of the **Course Setter** module in a shooting sports scoring app. It outlines how courses are defined, reused, and integrated into scoring sessions using a structured JSON protocol.

### What is a Course Setter in the Shooting world?
A Course Setter is a professional or experienced shooter who creates the target presentations and physical layout of a shooting range, particularly in disciplines like Sporting Clays, FITASC, or 5-Stand.

So we will call this way our module to create the courses.

---

## 🎯 Purpose

The Course Setter allows organizers, club staff, or experienced shooters to **design and save the layout of shooting stations**, including the targets available and how they are presented. These designs are called **Courses** and can be reused during scoring sessions.

---

## 📐 What Is a Course?

A Course is a reusable template that defines the stations, targets, presentations, and rules of a shooting round.

Each Course includes:
- Discipline (e.g., Skeet, Sporting Clays, Trap)
- Number and layout of stations
- Targets available at each station
- Target presentations (report pair, true pair, single)
- Rules like max shots per station

---

## 📁 Course Library

The app can maintain a library of saved Courses.

Users can:
- 🗂 Browse by discipline, difficulty, or date
- ➕ Create a new Course
- ✏️ Clone and modify an existing Course
- ✅ Select a Course when creating a new session

---

## 📦 Course JSON Example

```json
{
  "course": {
    "name": "Rabbit & Tower Challenge",
    "discipline": "Sporting Clays",
    "createdBy": "Club Manager",
    "createdDate": "2025-06-12",
    "stations": [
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
            "type": "Quartering Away",
            "direction": "Right-to-Left",
            "distance": 35
          },
          {
            "id": "T3",
            "type": "Incoming",
            "direction": "Center",
            "distance": 30
          },
          {
            "id": "T4",
            "type": "Teal",
            "direction": "Vertical Up",
            "distance": 20
          }
        ],
        "presentation": [
          {
            "pairType": "report",
            "targetIds": ["T1", "T2"]
          },
          {
            "pairType": "simultaneous",
            "targetIds": ["T3", "T4"]
          }
        ],
        "rules": {
          "maxShotsPerStation": 4,
          "scoringMode": "hit-miss"
        }
      },
      {
        "name": "Station 2 - Tower Shot",
        "order": 2,
        "availableTargets": [
          {
            "id": "T5",
            "type": "Overhead",
            "direction": "Descending",
            "distance": 40
          },
          {
            "id": "T6",
            "type": "Crosser",
            "direction": "Left-to-Right",
            "distance": 50
          }
        ],
        "presentation": [
          {
            "pairType": "single",
            "targetIds": ["T5"]
          },
          {
            "pairType": "report",
            "targetIds": ["T6", "T5"]
          }
        ],
        "rules": {
          "maxShotsPerStation": 4,
          "scoringMode": "hit-miss"
        }
      }
    ]
  }
}
```

---

## 🧾 User Flow: Creating a Session from a Course

1. User clicks **“New Session”**
2. Selects the **discipline** (e.g., Skeet, Sporting Clays)
3. Chooses a **Course** from the library
4. The app loads:
   - All station definitions
   - Targets and their properties
   - Presentation rules
   - Max shots and other settings
5. Session is started with this structure

---

## ✅ Benefits

| Feature                         | Benefit                                                  |
|----------------------------------|-----------------------------------------------------------|
| Course reuse                    | Save time when setting up regular practice sessions      |
| Standardization of layout       | Ensure consistency for scoring and training              |
| Customization flexibility       | Clone and adjust courses for individual or team use      |
| Role separation                 | Course Setter defines layout; shooter only interacts with session |

---

## 🚀 Future Enhancements

- Visual drag-and-drop Course Builder
- Course rating and sharing between clubs and individuals
- Filtering courses by skill level or number of stations

---

This module bridges the **infrastructure of the shooting field** with the **digital structure of scoring** in the app.

