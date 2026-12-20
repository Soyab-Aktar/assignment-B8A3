# EventHive

## Project Overview
EventHive is a PostgreSQL databse project for an event booking platform.
It stores users , events and bookings tables in the database . Also it answers practical questions such as which events have never received a bookings, which upcoming tech events still have seats, how much revenue each popular event has earned .

The Project demonstrates relational design (primary keys , foreign keys and constraints) together with the four core SQL query types: joins, existence checks, filtering, and grouping.

---

## Design Considerations
- The Database has three tables : `users` , `events` , `bookings` .
- `attendee` (default) and `organizer` roles can book tickets . organizer can only book tickets for events run by someone .
- A user can book the same event more than once . One event can have many attendees .
- Event capaity (`total_seats`) must be positive .Events can start with all seats available, and `available_seats`always stays between `0` and `total_seats` inclusive.
- A booking stores `total_price` (`tickets_booked * price`) at the time of booking, so later ticket price changes do not affect earlier totals.
- Passwords are stored as hashes, never as plain text.
- SQL keywords in `queries.sql` are written in `UPPERCASE`, and tables use short aliases (`u`, `e`, `b`) to keep queries readable.

---

## Database Tables

### Users Table (`users`)
Stores the accounts that organize or attend events.

Attributes:
- `id` (Primary Key, auto-generated)
- `name` (required)
- `email` (Unique, required)
- `password` (required, hashed)
- `role` (`attendee` or `organizer`, default `attendee`, required)
- `created_at`, `updated_at` (auto-populated timestamps)

---

### Events Table (`events`)
Stores the events created by organizers.

Attributes:
- `id` (Primary Key, auto-generated)
- `title` (required, not unique because different events can share a title)
- `description` (required)
- `category` (required)
- `date` (date and time with time zone, required)
- `location` (required)
- `total_seats` (greater than `0`, required)
- `available_seats` (between `0` and `total_seats` inclusive, required)
- `price` (`0.00` or more, two decimal places, required)
- `organizer_id` (Foreign Key referencing `users.id`, required)
- `created_at`, `updated_at` (auto-populated timestamps)

---

### Bookings Table (`bookings`)
Stores every booking made by a user for an event. It links `users` and `events` and keeps booking history.

Attributes:
- `id` (Primary Key, auto-generated)
- `event_id` (Foreign Key referencing `events.id`, required)
- `attendee_id` (Foreign Key referencing `users.id`, required)
- `tickets_booked` (at least `1`, required)
- `total_price` (`0.00` or more, two decimal places, snapshot at booking time, required)
- `status` (`confirmed` or `cancelled`, default `confirmed`, required)
- `created_at`, `updated_at` (auto-populated timestamps)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User organizes events | 1:N | N:1 | An organizer can run zero or more events. Each event has one organizer. |
| User makes bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event receives bookings | 1:N | N:1 | An event can have zero or more bookings. Each booking is for one event. |
| Users ↔ Events (Attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. This is modelled through `bookings` using the last two relationships above; the organizer relationship is separate. |

---

## ERD
[EventHive ERD](https://lucid.app/lucidchart/dfe1fd65-3821-482c-95c8-7f274e8f56ae/edit?invitationId=inv_f855a81b-41e0-4680-bb5f-1f54f0c49d20)

---

## queries.sql Explanation

All four queries are written in [`queries.sql`](queries.sql), in order, and each one is labelled with a comment.

---

### Query 1: INNER JOIN (`booking_id`, `attendee_name`, `event_id`, `event_title`, `tickets_booked`, `total_price`, `status`)
Requirement:
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking, including cancelled ones, ordered by booking ID ascending.

Explanation:  
The `bookings` table is joined to `users` on `attendee_id` (the user who booked, not the organizer) and to `events` on `event_id`, both using `INNER JOIN`.  
Because foreign keys ensure every booking points to an existing user and event, all bookings are returned without dropping cancelled rows.  
`ORDER BY b.id ASC` lists bookings from lowest ID to highest.

---

### Query 2: NOT EXISTS (`event_id`, `title`, `category`)
Requirement:  
Find events that have never received a booking, ordered by event ID ascending. An event with only cancelled bookings still counts as having booking history.

Explanation:  
For each event, the correlated subquery checks whether any row in `bookings` references `e.id`, without filtering by `status`.  
`NOT EXISTS` keeps only events with zero booking rows, so an event with only cancelled bookings is excluded.  
`ORDER BY e.id ASC` sorts the output in ascending event ID order.

---

### Query 3: WHERE (`event_id`, `title`, `available_seats`, `price`)
Requirement:  
Find `tech` events with at least one available seat starting on or after `2027-02-01 09:00:00+06` (Dhaka time), sorted by start time and then event ID ascending.

Explanation:  
Three conditions are combined with `AND` in `WHERE`: `e.category = 'tech'`, `e.available_seats >= 1`, and `e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'`.  
Using a typed `TIMESTAMPTZ` literal keeps the cutoff fixed to Dhaka time regardless of when the query runs or what session time zone is active, while including events starting exactly at the cutoff and excluding sold-out events.  
`ORDER BY e.date ASC, e.id ASC` sorts chronologically and breaks ties by event ID.

---

### Query 4: GROUP BY and HAVING (`event_id`, `title`, `confirmed_bookings`, `tickets_sold`, `revenue`)
Requirement:  
Report events with more than two confirmed bookings, showing event ID, title, confirmed booking count, total tickets sold, and confirmed revenue. Keep events with the same title separate, sorted by highest revenue first and then smaller event ID first.

Explanation:  
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping so they are excluded from counts, ticket totals, and revenue.  
`GROUP BY e.id, e.title` groups by primary key `e.id`, keeping different events with the same title separate.  
`HAVING COUNT(b.id) > 2` keeps only events with strictly more than two confirmed bookings, while `SUM(b.tickets_booked)` and `SUM(b.total_price)` compute tickets sold and revenue using the booking-time price snapshot.  
`ORDER BY revenue DESC, e.id ASC` puts highest revenue first and breaks ties with the smaller event ID first.

---

## Viva Video
[EventHive Viva Video](https://drive.google.com/drive/folders/14-klBXy0VXEkxnctGp0DoomjL7m---E-?usp=drive_link)

---

## Conclusion
EventHive is showing how an event booking system can be modelled with three related postgreSQL tables and queried using joins, existence check, time-zone-safe filtering , grouped revenue reports.