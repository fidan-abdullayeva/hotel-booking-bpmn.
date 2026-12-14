# Hotel Room Booking — BPMN 2.0 Process Diagram

BPMN 2.0 process diagram for booking a hotel room on Booking.com, modeled with two separate pools (**User** and **Booking.com App**) and cross-boundary **Message Flows**.

![Hotel Room Booking BPMN Diagram](./Hotel%20room%20booking.svg)

## What Was Modeled

- **Participants (Pools):** Separate **User** and **Booking.com App** pools so internal sequence flows stay within each pool while communication across boundaries uses dashed **Message Flows**.
- **Search & Selection Flow:** The user enters destination, dates, and rooms/guests, triggers the hotel search in the app, receives results, and can use an **Inclusive Gateway** to sort results, apply filters, or view hotels on a map before reviewing and selecting a hotel.
- **Guest Details & Validation:** After entering guest details, the app validates the input via an **Exclusive Gateway** (`Is valid?`), sending a validation error back to re-enter details on `NO` or confirming details to proceed to the booking summary on `YES`.
- **Payment & Completion:** The app processes payment and checks the result (`Payment processed?`), allowing a retry loop (`Try again?`) on failure (ending in **Reservation cancelled** if declined) or sending a confirmation on success so the user receives confirmation and reaches **Reservation completed**.

## Repository Files

- `Hotel room booking.bpmn` — Editable BPMN 2.0 source diagram
- `Hotel room booking.svg` — Vector export of the process diagram
- `README.md` — Project overview and process summary
-
