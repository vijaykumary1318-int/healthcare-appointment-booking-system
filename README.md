# 🩺 Healthcare Appointment Booking System

A modern, responsive web app to book doctor appointments, choose free time slots and manage all appointments in one place.

**Live demo:** https://vijaykumary1318-int.github.io/healthcare-appointment-booking/

## Problem
Booking a doctor’s appointment often means phone calls, waiting and double bookings. This app lets a patient pick a doctor, see which time slots are free, and confirm instantly.

## Features
- 6 sample doctors with specialty, experience and consultation fee
- Date picker and 30-minute time slots (morning and afternoon sessions)
- Already booked slots and past times are disabled, so **double booking is not possible**
- Patient form with validation (name, age, 10-digit phone number, reason)
- Unique booking ID for every appointment
- Appointment list with status: Booked, Completed, Cancelled
- Complete, cancel and delete appointments
- Search by patient name, doctor or booking ID, and filter by status
- Dashboard stats: total, upcoming, today, completed, cancelled
- “Load sample data” button for quick demo
- Black and white theme with twinkling star background, plus a light theme
- Data saved in the browser (`localStorage`), stays after refresh
- Responsive for mobile and desktop

## Tech stack
- HTML, CSS, JavaScript (no frameworks, no build step)
- `localStorage` for data storage
- Google Fonts (Inter, Inter Tight)

## How it works
1. Each appointment is an object: `{ id, docId, date, time, name, age, phone, reason, status }`.
2. All appointments are stored in an array and saved to `localStorage` as JSON after every change.
3. When a doctor and date are selected, `renderSlots()` checks existing appointments and disables the slots already taken (`isTaken()`).
4. `book()` validates the form, creates the appointment and refreshes the dashboard and list.
5. `setStatus()` and `remove()` update or delete appointments.

## How to run
1. Download or clone this repository.
2. Open `index.html` in any browser. No installation needed.

## Future improvements
- Login for patients and doctors, with an admin dashboard
- Backend and database (Java Spring Boot + MySQL, or Node.js + MongoDB)
- Email or SMS reminders
- Online payment for consultation fee
- Doctor availability management and rescheduling

## Screenshots
_Add 2 or 3 screenshots here (home, booking slots, appointments list)._

## Author
Yerikala Vijaya Kumar
