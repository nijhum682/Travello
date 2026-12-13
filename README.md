# Travello | Online Bus Reservation System

Travello is a full-stack bus ticketing project for Bangladesh. Passengers search district-to-district trips, select seats, and manage bookings from the web. Administrators maintain routes and departures, review booking activity, manage user accounts, and publish announcements.

The application serves its HTML, CSS, and JavaScript pages from an **ASP.NET Core .NET 9** backend. **Oracle Database** stores trips, bookings, users, notices, and reviews. **Entity Framework Core** and **PL/SQL** handle database access.

## Passenger features

| Feature | What you can do |
| --- | --- |
| **Create an account** | Register and sign in, then view or update your contact and address details from the passenger dashboard. |
| **Search by route and date** | Choose departure and destination districts and a journey date. Compare operators, coach types, departure times, estimated fares, and available seats. |
| **Choose seats** | Open the coach layout, identify seats marked as booked, select seats, and review your selection before checkout. |
| **Try a demo checkout** | Choose bKash, Nagad, Rocket, or Card. The wallet flow displays a browser-generated verification code. Use fictional payment information and PINs in the demonstration. |
| **Manage bookings** | Open journey history to see upcoming, completed, and cancelled trips. The passenger dashboard applies a 12-hour cutoff for cancellation. |
| **Rate a journey** | Leave a rating and comment for a completed trip. The review is associated with the booking. |
| **Read notices** | View service announcements and travel information published on the homepage. |

### Booking workflow

1. Sign in and search for a route, for example **Dhaka → Khulna** on a future date.
2. Compare matching trips and open the seat-selection window.
3. Select seats and complete the simulated payment steps to create a booking.
4. Open **Journey History** to check the booking. After the trip, use **Rate & Review** to submit feedback.
5. For an eligible cancellation, the application updates the booking status and the database restores the available-seat count. The refund message is part of the simulated checkout workflow.

## Admin features

| Area | Actions |
| --- | --- |
| **Bus schedules** | Create, update, and delete trip records. Maintain operator, coach type, route, departure time, date, and fare information. |
| **User registry** | Browse users and update account details or roles. Remove accounts through the admin interface. |
| **Booking records** | Inspect passenger bookings, seat labels, recorded payment methods, and booking statuses. Review summary statistics and commonly cancelled journeys. |
| **Notice board** | Add, edit, or remove announcements shown in the public and passenger views. |
| **Journey reviews** | Browse ratings and comments submitted for completed bookings. |

## Database and scheduling

- **Date-specific trips.** Route templates can be copied to a searched date as needed. The dated bus record carries availability for that departure.
- **Fare calculation.** `GeoUtils.CalculateFare` estimates straight-line distance using the Haversine formula, multiplies it by 1.3 to approximate road distance, and applies a coach-type rate and minimum fare. The result is rounded to the nearest 10 taka.
- **Database objects.** The schema includes indexes for route lookup and booking and review queries. PL/SQL functions provide values such as available seat counts. Stored procedures handle operations such as booking creation and cancellation, and triggers validate and track selected changes.

| Oracle table | Role |
| --- | --- |
| `USERS` | Passenger profiles and role information |
| `BUSES` | Route templates, dated departures, fares, and seat availability |
| `BOOKINGS` | Passenger and bus references, journey details, selected seats, payment method, and status |
| `REVIEWS` | Ratings and comments linked to bookings |
| `NOTICES` | Travel and service announcements |
| `CANCELLED_JOURNEYS` | Cancellation counts by bus departure for the admin report |

## API reference

These routes are from the inspected Travello checkout. Request models and validation are defined in [Controllers/](Controllers/) and [Models/](Models/).

| Method and path | Purpose |
| --- | --- |
| `POST /api/auth/signup`, `POST /api/auth/signin` | Register or sign in |
| `GET /api/auth/profile?email={email}` | Retrieve a passenger profile |
| `GET /api/bus/search?from={origin}&to={destination}&date={YYYY-MM-DD}` | Search for trips |
| `GET /api/bus/{id}`, `GET /api/bus/seats/{id}` | Get trip details and available-seat count |
| `POST /api/booking` | Create a booking |
| `GET /api/booking/user?email={email}` | Retrieve passenger booking history |
| `POST /api/booking/cancel/{id}` | Cancel a booking |
| `GET /api/booking/summary` | Retrieve booking summary data |
| `GET /api/notice` | List notices |
| `POST /api/review`, `GET /api/review/booking/{bookingId}` | Submit or look up a booking review |

## Run locally

### Prerequisites

- A .NET SDK capable of building `net9.0`, plus the ASP.NET Core 9 runtime.
- A reachable Oracle Database instance and a **dedicated, empty development schema** with privileges to create the application objects.
- A source checkout containing `BusTicketingBackend.csproj`, `wwwroot/`, and `setup_database_oracle.sql`.

### Configure and start

1. Open the Travello repository in a terminal at the directory containing `BusTicketingBackend.csproj`.
2. Set the Oracle connection string for your development schema. Replace all placeholders with local values.

   ```powershell
   $env:ConnectionStrings__DefaultConnection = 'User Id=<schema>;Password=<password>;Data Source=localhost:1521/<service>'
   ```

3. In the inspected checkout, startup can initialize the schema and load SQL from [setup_database_oracle.sql](setup_database_oracle.sql). If you run the SQL manually, use a copy configured for your dedicated development schema and review its table-drop statements first.
4. Restore packages and run the **http** launch profile from the repository root.

   ```bash
   dotnet restore BusTicketingBackend.csproj
   dotnet run --project BusTicketingBackend.csproj --launch-profile http
   ```

5. Open [http://localhost:5080](http://localhost:5080). To smoke-test the setup, load the homepage, search a future route, and confirm that trip results and seat data load before trying a demo booking.

## Source guide

| Path | Responsibility |
| --- | --- |
| [wwwroot/index.html](wwwroot/index.html) | Landing page and notice board |
| [wwwroot/dashboard.html](wwwroot/dashboard.html) | Passenger profile, journey history, and reviews |
| [wwwroot/search_results.js](wwwroot/search_results.js) | Trip results, seat selection, and simulated checkout |
| [wwwroot/admin_dashboard.html](wwwroot/admin_dashboard.html) | Admin console |
| [Controllers/](Controllers/) | C# HTTP request handlers |
| [Data/AppDbContext.cs](Data/AppDbContext.cs) | Entity Framework Core database context |
| [Models/GeoUtils.cs](Models/GeoUtils.cs) | District coordinates and fare calculation |
| [setup_database_oracle.sql](setup_database_oracle.sql) | Tables, indexes, functions, procedures, and triggers |
| [Program.cs](Program.cs) | Application startup, Oracle configuration, and routing |

## Implementation notes

- The dashboard's 12-hour cancellation cutoff and database-side validation differ across cancellation paths in the inspected checkout. Verify both the status and seat availability when testing cancellation.
- The local .NET build succeeded with five warnings. An Oracle-backed end-to-end run was outside this verification.
