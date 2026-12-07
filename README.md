# SharePlate: Food Waste Rescue Platform

HackXpress 2026 | Theme: WebXpress

## Problem
Surplus food and the people who could use it may not find each other in time.

## Objectives
- Show available surplus food in one place
- Make donating and claiming food simple
- Estimate the impact of shared meals

## Features
**Website (demo with sample data)**
- Food listings with expiry countdown
- Donation form and filters
- Simulated volunteer pickup
- Impact calculator and pop-up messages

**Backend API (not yet connected to the website)**
- Register and login with hashed passwords
- Donations, claims, pickup status and notifications
- Admin summary and CSV report

## Technologies
HTML, CSS, Tailwind CSS, JavaScript, Python (Flask), MySQL

## Run the website
Open `frontend/index.html` in a browser (internet needed).

## Run the backend
1. Run `database/shareplate.sql` in MySQL.
2. In `backend`, run `pip install -r requirements.txt`.
3. Set the variables listed in `.env.example` in your terminal (the code does not load `.env` by itself).
4. Run `python app.py`.

## Future work
Connect the website to the API and deploy it online.

## Team 1
1. Varsha 
2. Sajeetha
3. Veera lakshmi
4. Padma sree
5. Tanushri
6. Dharshini
