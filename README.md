# EventHive Event Booking System

## Project Overview

EventHive is a PostgreSQL database project designed for an event booking system. It manages users, events, and ticket bookings.

The system allows organizers to create events and attendees to book tickets. It maintains booking history, tracks available seats, and records ticket sales and revenue.

This project demonstrates relational database design using primary keys, foreign keys, constraints, and PostgreSQL queries such as INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT, and SUM.

---

## Design Considerations

- The database consists of three tables: `users`, `events`, and `bookings`.
- Each user can have either an `attendee` or `organizer` role. The default role is `attendee`.
- An organizer can create multiple events, but each event belongs to exactly one organizer.
- Both attendees and organizers can book tickets. However, an organizer can only book tickets for events organized by someone else.
- The `bookings` table connects users and events and resolves their many-to-many relationship.
- A user can book the same event more than once.
- Every booking must reserve at least one ticket.
- Events must have a positive total seat capacity. Available seats must remain between zero and the total capacity.
- Event ticket prices can be zero but cannot be negative.
- Booking records preserve the original total price at the time of booking, even if the event price changes later.
- A booking starts with the status `confirmed` and can later become `cancelled`.
- Cancelling a booking restores the reserved seats but does not delete the booking record.
- Cancelled bookings are excluded from ticket sales and revenue calculations.
- Passwords are stored as hashed values, never as plain text.
- All three tables contain automatically populated `created_at` and `updated_at` timestamps.

---

## Database Tables

### 1. Users Table

Stores the accounts of attendees and event organizers.

**Attributes:**

| Attribute | Data Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto-generated |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(255) | UNIQUE, NOT NULL |
| password | TEXT | NOT NULL, Hashed |
| role | VARCHAR(20) | NOT NULL, DEFAULT 'attendee', CHECK (attendee, organizer) |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

### 2. Events Table

Stores information about events created by organizers.

**Attributes:**

| Attribute | Data Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto-generated |
| title | VARCHAR(200) | NOT NULL |
| description | TEXT | NOT NULL |
| category | VARCHAR(50) | NOT NULL |
| date | TIMESTAMPTZ | NOT NULL |
| location | VARCHAR(255) | NOT NULL |
| total_seats | INTEGER | NOT NULL, CHECK (> 0) |
| available_seats | INTEGER | NOT NULL, CHECK (0 to total_seats) |
| price | NUMERIC(10,2) | NOT NULL, CHECK (>= 0) |
| organizer_id | INTEGER | Foreign Key referencing users(id), NOT NULL |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

### 3. Bookings Table

Stores ticket booking records and connects users with events.

**Attributes:**

| Attribute | Data Type | Constraints |
|---|---|---|
| id | INTEGER | Primary Key, Auto-generated |
| event_id | INTEGER | Foreign Key referencing events(id), NOT NULL |
| attendee_id | INTEGER | Foreign Key referencing users(id), NOT NULL |
| tickets_booked | INTEGER | NOT NULL, CHECK (>= 1) |
| total_price | NUMERIC(10,2) | NOT NULL, CHECK (>= 0) |
| status | VARCHAR(20) | NOT NULL, DEFAULT 'confirmed', CHECK (confirmed, cancelled) |
| created_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMPTZ | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

---

## Table Relationships

The EventHive database contains three tables connected through primary and foreign keys.

| Relationship | Cardinality | Explanation |
|---|---|---|
| Users → Events | 1:N | One organizer can create multiple events. Each event belongs to one organizer. |
| Events → Users | N:1 | Multiple events can belong to one organizer. |
| Users → Bookings | 1:N | One user can make multiple bookings. Each booking belongs to one user. |
| Bookings → Users | N:1 | Multiple bookings can belong to one user. |
| Events → Bookings | 1:N | One event can receive multiple bookings. Each booking belongs to one event. |
| Bookings → Events | N:1 | Multiple bookings can belong to one event. |

### Many-to-Many Relationship

Users and events have a many-to-many (M:N) relationship through the `bookings` table.

A user can book multiple events, and an event can receive bookings from multiple users. The `bookings` table acts as the junction table and stores additional information such as ticket quantity, total price, and booking status.

---

## ERD (Entity Relationship Diagram)

The ERD represents the structure of the EventHive database, including all three tables, their attributes, primary keys, foreign keys, constraints, and relationships.

**DrawSQL Viewable Link:** https://drawsql.app/teams/radita/diagrams/eventhive-database-design

---

## queries.sql Explanation

The `queries.sql` file contains four PostgreSQL queries written in the required order. Each query addresses a specific reporting requirement of the EventHive system.

### Query 1: Booking History (INNER JOIN)

**Requirement:**

Retrieve every booking with the booking ID, attendee name, event ID, event title, number of tickets booked, original booking total, and booking status.

**Explanation:**

The query uses `INNER JOIN` to connect the `bookings` table with the `users` and `events` tables.

The `attendee_id` foreign key connects bookings to users, while the `event_id` foreign key connects bookings to events.

All bookings are included, including cancelled bookings. The results are sorted by booking ID in ascending order.

### Query 2: Events with No Booking History (NOT EXISTS)

**Requirement:**

Find events that have never received a booking.

**Explanation:**

The query uses `NOT EXISTS` with a correlated subquery to check whether any booking exists for each event.

If no matching booking is found, the event is included in the result.

An event with only cancelled bookings is not included because it still has booking history.

The results are sorted by event ID in ascending order.

### Query 3: Available Tech Events (WHERE)

**Requirement:**

Find events in the `tech` category that have at least one available seat and start on or after 1 February 2027 at 09:00 Dhaka time.

**Explanation:**

The query uses the `WHERE` clause with multiple conditions connected by `AND`.

It filters events based on three conditions:

1. The event category must be `tech`.
2. The event must have at least one available seat.
3. The event date must be on or after `2027-02-01 09:00:00+06`.

The results are sorted by event date and then event ID, both in ascending order.

### Query 4: Ticket Sales and Revenue (GROUP BY and HAVING)

**Requirement:**

Generate a report showing the number of confirmed bookings, total tickets sold, and revenue for events with more than two confirmed bookings.

**Explanation:**

The query joins the `events` and `bookings` tables and uses the `WHERE` clause to exclude cancelled bookings.

`GROUP BY` groups the results by event ID and title so that each event is reported separately, even if multiple events share the same title.

The aggregate functions are used as follows:

- `COUNT()` calculates the number of confirmed bookings.
- `SUM()` calculates the total number of tickets sold.
- `SUM()` also calculates the revenue from confirmed bookings.

The `HAVING` clause filters grouped results to include only events with more than two confirmed bookings.

Finally, the results are sorted by revenue in descending order. If two events have the same revenue, the event with the smaller ID appears first.

---

## Viva Video

**Viva Video Link:** https://drive.google.com/file/d/1B9W-gTeXESUEkhOXlEOZICTFuHL5SDRv/view?usp=drive_link

The video contains answers to all four required viva questions:

1. Primary Keys
2. Foreign Keys
3. WHERE vs HAVING
4. INNER JOIN vs LEFT JOIN

Each answer is recorded with the camera on and follows the required 2–4 minute time limit.

---

## Conclusion

The EventHive database project demonstrates how a relational database can manage an event booking system using three interconnected tables.

Through appropriate database relationships, primary keys, foreign keys, and constraints, the design maintains data integrity and consistency.

The four SQL queries demonstrate practical applications of joins, existence checks, filtering, and aggregate functions to generate useful reports about booking history, event availability, ticket sales, and revenue.

This project strengthens the understanding of PostgreSQL, relational database design, and SQL query writing.
