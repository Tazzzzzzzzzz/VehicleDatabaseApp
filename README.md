# Vehicle Database App

An Android app and Java web back end for managing a car dealership's stock. Users can list, view, add, edit and delete vehicles from their phone. The app talks to a REST-style servlet API, which stores the data in SQLite.

## Architecture

```
Android app (Java)  --HTTP + JSON-->  ApiServlet (Java servlet)  -->  VehicleDAO  -->  SQLite (vehicles.sqlite)
```

| Part | Files | What it does |
|---|---|---|
| Android app | `Android App/` | `MainActivity` lists vehicles; `DetailsActivity`, `AddActivity` and `DeleteActivity` handle edit, create and delete |
| API | `Web Back End/ApiServlet.java` | `GET` returns all vehicles as JSON; `POST`, `PUT` and `DELETE` create, update and remove (JSON via Gson) |
| Data access | `Web Back End/VehicleDAO.java` | All SQL queries against SQLite |
| Model | `Vehicle.java` | Vehicle fields: make, model, year, price, mileage, fuel type and more |

## Running it

1. **Back end:** deploy the `Web Back End` classes to a servlet container (for example Tomcat) with `sqlite-jdbc` and `gson` on the classpath. Serve it on port 8005 at `/database/api`, with `vehicles.sqlite` in the working directory.
2. **App:** open `Android App` in Android Studio and run it on the emulator. The app calls `http://10.0.2.2:8005`, which is the emulator's address for your computer.

## Security notes

I reviewed this project again after graduating:

| Issue | Status |
|---|---|
| **SQL injection:** `insertVehicle` and `updateVehicle` built SQL by concatenating user input, so a crafted `make` or `notes` value could change the query | **Fixed:** both now use `PreparedStatement` with bound parameters |
| No authentication: anyone who can reach the API can add, edit or delete vehicles | Open: fine for a local coursework demo, but needs auth before any real use |
| Plain HTTP between app and API | Open: should be HTTPS outside the emulator |
| The SQL of every query is printed to the console | Open: remove or lower the log level in production |

## Author

Tazzzzzzzzzz
