# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | _Natcha Kunta _ |
| **Nickname** | _Luktan_ |
| **Student ID** | _692115026_ |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| _add one row for each of your routes_ | | |
/	                                     | home.ejs	 | title, shop
/menu (also ?category=drink)             | menu.ejs  | title, items
/menu/:id	                             | item.ejs	 | title, item
/menu/:id with an unknown id (status 404)| 404.ejs   | title
/about	                                 | about.ejs | title, shop
any other address (status 404)           | 404.ejs   | title

## Screenshot

_Take a screenshot of your /menu page: save it as `screenshot.png` in lab05 and it shows here._

![My Kad Café menu page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between `<% %>`, `<%= %>` and `<%- %>`? Why do we use partials?_
ans
<% %> is used to write JavaScript code, like if statements and loops, without showing anything on the page. <%= %> shows a value as text, while <%- %> shows HTML, which we use for including partials. 

Partials help us reuse things like the header and footer instead of writing them again on every page.
## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
ans
yes, I use AI for help me fix my code and understand my code.
