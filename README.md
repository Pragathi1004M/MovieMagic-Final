# MovieMagic - Online Movie Ticket Booking Platform

MovieMagic is a full-stack web application built with *Python (Flask), **SQLite, **HTML/CSS, and **JavaScript* that enables users to browse movies, select showtimes, reserve seats, and view their booking history.

## Features
- *User Authentication:* Secure user registration and login system.
- *Movie Listings & Showtimes:* Browse currently showing movies with pricing and available showtimes.
- *Interactive Seat Selection:* Select seats visually with real-time validation to prevent double-booking for the same showtime.
- *Booking Confirmation & History:* Instant booking confirmation and a dedicated booking history page for logged-in users.
- *SQLite Database Storage:* Persistent storage for user accounts and ticket bookings (users and bookings tables).

## Tech Stack
- *Backend:* Python, Flask
- *Database:* SQLite (moviemagic.db)
- *Frontend:* HTML5, CSS3, JavaScript, Jinja2 Templates

## Project Structure
text
MovieMagic-Final/
├── app.py
├── moviemagic.db
├── requirements.txt
├── static/
│   ├── script.js
│   └── style.css
└── templates/
    ├── booking.html
    ├── confirmation.html
    ├── history.html
    ├── index.html
    ├── login.html
    └── register.html


## How to Run Locally
1. Clone the repository:
   bash
   git clone https://github.com
   cd MovieMagic-Final
   
2. Install dependencies:
   bash
   pip install -r requirements.txt
   
3. Run the application:
   bash
   python app.py
   
4. Open your browser and visit http://127.0.0.1:5000.
