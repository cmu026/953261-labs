# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | _Natcha Kunta_ |
| **Nickname** | _Luktan_ |
| **Student ID** | _692115026_ |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| _add one row for each of your routes_ | |
| `GET /api/orders`      | 200, the shop|
| `POST /api/orders`     | 201, the shop|
| `DELETE /api/orders/1` | 204, the shop|
| `GET /api/orders`      | 304, the shop|
| `POST /try.html`       | 400, the shop|
| `POST /api/menu/F01`   | 404, the shop|
## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
ans 
400 for client sent in valid data and 404 for requested resource doesn't exist. So it differant because of valid data and requested resource.
and my order stored in normal javascript array.

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
ans
yes, I use AI to help me understand question and what to do and also help me fix bugs.
