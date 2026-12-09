# RouteMate – Event and Tourist Multimodal Fleet Management System

RouteMate is a responsive web application prototype for coordinating tourist trips and event transportation.

## Features
- Tourist and event vehicle booking
- Four vehicle categories: tourist bus, traveller van, premium car and mini bus
- Booking form with passenger, date, pickup and destination details
- Illustrative fare estimator
- Admin dashboard with booking search and status updates
- CSV export of booking requests
- Responsive layout for desktop and mobile

## Technologies
- HTML5
- CSS3
- JavaScript
- Browser LocalStorage

## Run locally
Open `index.html` in a modern web browser. No build tools are required.

## GitHub Pages
In the repository, open **Settings → Pages**. Choose **Deploy from a branch**, select **main** and **/(root)**, then save.

## Prototype limitations
Bookings are stored only in the current browser using LocalStorage. A production deployment would need a shared backend/database, authentication, secure payment integration, live GPS and driver dispatch. The displayed fare rates are illustrative estimates, not live quotes.
