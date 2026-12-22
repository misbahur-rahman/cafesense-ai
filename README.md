# CafeSense AI

A real-time AI dashboard for cafes. Live sales, crowd forecast for tomorrow, and a smart prep list that tells the kitchen what to make and how much. All money in Indian Rupees.

## Features
- Live sales feed over WebSocket
- AI crowd forecast by hour
- Smart prep list per item
- Dark neon dashboard

## Tech Stack
- Backend: Python, FastAPI, WebSockets
- AI: scikit-learn for forecasting
- Frontend: HTML, Chart.js

## Quick Start
```
git clone https://github.com/misbahur-rahman/cafesense-ai.git
cd cafesense-ai/backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python seed.py
uvicorn app.main:app --reload
```
Open http://localhost:8000 in the browser. The dashboard starts filling with live orders.

## API Endpoints
- POST /api/orders — Places a new order
- GET /api/orders/recent — Returns the latest orders
- GET /api/summary — Today's revenue, orders, average bill, top item
- GET /api/sales/hourly — Revenue per hour for today, in ₹
- GET /api/forecast — AI prediction of items per hour for tomorrow
- GET /api/prep — AI prep list for tomorrow, per item
- WS /ws/live — Streams every new order in real time

Interactive API docs are served at /docs.

## How the AI Works
The forecast uses a Gradient Boosting model from scikit-learn. It trains on the last 28 days of orders, using the weekday and the hour as inputs, and predicts how many items will sell in each hour of tomorrow. The prep list then splits that total across menu items by their recent sales share and adds a 10% safety margin.

## Menu
Masala Chai ₹40, Cold Coffee ₹120, Cappuccino ₹140, Veg Sandwich ₹110, Paneer Wrap ₹150, Brownie ₹90. Open 8 AM – 10 PM.

## Roadmap
- Replace the simulator with a real POS integration
- Add user login and multi-cafe support
- Add Docker and a PostgreSQL option
- Add unit tests with pytest and a GitHub Actions pipeline
- Deploy a live demo on Render or Railway

## License
MIT

Full project code is in CafeSense_AI.pdf in this repo.
