# EventHive – Event Management & Ticket Booking Database

## Project Overview

EventHive is a PostgreSQL database project designed to manage events, users, and ticket bookings.

The database helps organizers manage events and allows users to book tickets. It also tracks booking history, available seats, ticket sales, and event revenue.

## Technology Used

- **Database:** PostgreSQL
- **Query Language:** SQL
- **ERD Tool:** diagrams.net (Draw.io)

## Database Tables

The database contains three main tables:

### 1. Users

Stores information about users and organizers.

- `id` – Primary Key
- `name` – User name
- `email` – Unique email address
- `password_hash` – Hashed password
- `role` – attendee or organizer
- `created_at` – Account creation timestamp
- `updated_at` – Last update timestamp

### 2. Events

Stores information about events.

- `id` – Primary Key
- `title` – Event title
- `description` – Event description
- `category` – Event category
- `event_date` – Event date and time
- `location` – Event location
- `total_seats` – Total seat capacity
- `available_seats` – Currently available seats
- `price` – Ticket price
- `organizer_id` – Foreign Key referencing users(id)
- `created_at` – Creation timestamp
- `updated_at` – Last update timestamp

### 3. Bookings

Stores ticket booking information.

- `id` – Primary Key
- `event_id` – Foreign Key referencing events(id)
- `attendee_id` – Foreign Key referencing users(id)
- `tickets_booked` – Number of tickets booked
- `total_price` – Total booking amount
- `status` – confirmed or cancelled
- `created_at` – Booking creation timestamp
- `updated_at` – Last update timestamp

## Entity Relationship Diagram (ERD)

[View EventHive ERD Diagram](https://drive.google.com/file/d/1jY9DU7ssj_UX0Lq1Lo_b2ZTKt-4ArJXm/view?usp=sharing)

## Database Relationships

The database contains the following relationships:

1. **Users and Events (One-to-Many):** One organizer can create multiple events. Each event belongs to one organizer.
2. **Users and Bookings (One-to-Many):** One user can make multiple bookings. Each booking belongs to one user.
3. **Events and Bookings (One-to-Many):** One event can have multiple bookings. Each booking belongs to one event.

The Users and Events attendance relationship is Many-to-Many (M:N), implemented through the Bookings table.

## Business Rules

- Each user has a unique email address.
- User roles are either `attendee` or `organizer`.
- An organizer cannot book their own event.
- Every event must have a positive total seat capacity.
- Available seats cannot be negative or exceed total seats.
- An event starts with all seats available.
- Ticket prices cannot be negative.
- A booking must contain at least one ticket.
- Booking status can be `confirmed` or `cancelled`.
- Confirmed bookings reduce available seats.
- Cancelling a booking restores the reserved seats.
- Cancelled bookings remain in booking history.
- Cancelled bookings are excluded from ticket sales and revenue.
- Booking totals preserve the ticket price at the time of booking.
- `created_at` and `updated_at` timestamps are maintained for all tables.

## SQL Queries

The `queries.sql` file contains four PostgreSQL queries:

1. **Booking History:** Retrieves booking information, attendee names, and event details, including cancelled bookings.
2. **Events with No Booking History:** Finds events that have never received any bookings using `NOT EXISTS`.
3. **Available Tech Events:** Finds available tech events starting on or after February 1, 2027, at 09:00 (+06:00).
4. **Ticket Sales and Revenue:** Calculates confirmed bookings, total tickets sold, and revenue for events with more than two confirmed bookings.

## Project Files

```text
EventHive/
├── README.md
└── queries.sql
```

## Viva Video

Viva video link: **[Add Viva Video Link Here]**

## Submission

- **GitHub Repository:** (https://github.com/tfshorifulislam/Event_Hive_Database-Design-SQL-Queries)
- **ERD Diagram:** [View ERD](https://drive.google.com/file/d/1jY9DU7ssj_UX0Lq1Lo_b2ZTKt-4ArJXm/view?usp=sharing)
- **Viva Video:** [Add Viva Video Link Here]
