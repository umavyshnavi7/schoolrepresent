# HearthSeat

React (Vite) frontend + Python (FastAPI) backend for seating 400 guests at a winter wedding.

## Run
Backend (port 8000):

    cd backend && pip install -r requirements.txt && uvicorn main:app --reload --port 8000

Frontend (port 5173, proxies /api to the backend):

    cd frontend && npm install && npm run dev

Open http://localhost:5173

## Flow
Home with the planner dashboard (couple holding hands, wedding planner, seating plan, late RSVP) -> Start a drill -> lobby -> the 3D seating animation (frontend/public/animation.html): every family wants the same warm tables, three plans are tried (two fail the rules, one works), guests are seated, then a late RSVP is absorbed with the smallest reshuffle. Every group waits at the door and sits at whichever table you click. Use Move a group to swap families between tables.

## Dinner
Click Dinner (only after everyone is seated). The dining room beside the hall has 21 tables (210 seats, half of the hall). Dinner runs in waves:
1. Guests from the draught tables sit and eat first.
2. Families from the warmest ordinary tables go to dinner next. As they leave, the draught guests take those warm hall seats (never the grandparents', wheelchair or uncle tables). After eating, those families take the draught tables in exchange.
3. The remaining warm groups follow in batches that fit the room. Grandparents are served where they sit.

Dining rules: wheelchair families sit at the wide middle-column tables with one extra place each, and the two uncles sit on opposite sides. Click a dining table for each group, or press Auto-seat dinner.

## API
GET /api/plan, POST /api/late-rsvp, POST /api/reset, POST /api/mode

## Fair mode
POST /api/mode {"fair":true,"seed":1} seats ordinary families by a seeded lottery (fairest of 40 valid draws). The dashboard shows the warmth gap between big and small families.
# winter-wedding
