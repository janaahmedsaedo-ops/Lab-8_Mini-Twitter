# Lab 8: Mini-Twitter

A React (Vite) front end with an Express REST API back end.

## Run

Back end (http://localhost:3000):

    cd backend
    npm install
    npm start

Front end (http://localhost:5173), in a second terminal:

    cd mini-twitter
    npm install
    npm run dev

Data is kept in memory, so it resets when the back end restarts.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | /posts | List posts |
| GET | /posts/:id | Get one post |
| POST | /posts | Create a post |
| DELETE | /posts/:id | Delete a post and its comments |
| GET | /posts/:id/comments | List a post's comments |
| POST | /posts/:id/comments | Add a comment |
