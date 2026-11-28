# Fitness Exercise Tracking Application 🏋️‍♂️

A web application for planning and tracking workout routines. Users can organize exercises by body part and training type, build weekly schedules, and save reusable routine templates.

Built as a university project to practice **object-oriented programming in Java** together with a JavaScript front end.

## Tech Stack

| Layer | Technology |
|---|---|
| Front end | HTML, CSS, vanilla JavaScript |
| Back end | Java (built-in `com.sun.net.httpserver.HttpServer`, no framework) |
| Data | Firebase Realtime Database (workout schedules, templates) and a local text file (`schedule_data.txt`) for the Java exercise API |

## Features

- **Workout organization:** browse exercises grouped by body part (chest, back, legs, shoulders, arms, abs, calves) and cardio
- **Weekly routine scheduling:** plan exercises for each day of the week
- **Routine templates:** save and reuse routines
- **Real-time sync:** schedule data syncs through Firebase Realtime Database
- **Backup & restore** of workout data
- **REST endpoints in Java:**
  - `GET /api/exercises` returns all exercises as JSON, sorted by name
  - `GET /api/exercises?search=<keyword>` returns the first exercise whose name contains the keyword
  - `POST /api/add` adds an exercise and saves it to file

## OOP Design (Java back end)

- `Exercise`: abstract base class with the abstract method `getDetails()`
- `WeightTraining` and `Cardio`: subclasses that demonstrate **inheritance** and **polymorphism**
- `ScheduleManager`: holds a `List<Exercise>` (**composition**), handles file I/O, sorting (bubble sort) and keyword search
- `FitnessAppServer`: sets up the HTTP server, the API endpoints and static file serving

## Getting Started

Requirements: JDK 11 or newer.

```bash
javac FitnessAppServer.java
java FitnessAppServer
```

Then open http://localhost:8080 in your browser.

## Project Structure

```
FitnessAppServer.java   Java back end (models, manager, HTTP server)
index.html, script.js   Main app: schedules, templates, Firebase sync
login.html, login.js    Login and registration pages
register.html, forgot.html
style.css
images/                 All images (logo, body-part icons, exercise photos)
```
