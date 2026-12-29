# Hotels App

An unfinished practice project for hotel listings, bookings and reviews: a React front end and the draft of an Express and MongoDB API.

## Planned features

The pages exist in the web app, and the matching models and controllers are drafted in the API.

- Browse hotels and see one hotel
- Bookings: create, list your own, cancel
- Ratings on hotels
- Blog posts by users
- Admin-only actions to add, change and delete hotels, with image upload

## Stack

- **Client:** React 19, Vite, React Router, Tailwind CSS 4, daisyUI
- **Server:** Express 5, Mongoose, JWT in cookies, Helmet, Multer

## Run it locally

You need Node.js 24 (see `.nvmrc`) and a MongoDB database.

```bash
git clone https://github.com/Ashutosh-Neupane/hotelsapp.git
cd hotelsapp

# API
cd server
npm install
cp .env.example .env      # then fill in the values
npm start

# Web app, in a second terminal
cd client
npm install
npm run dev
```

The web app runs on <http://localhost:5173> and the API on port 5000 unless `PORT` is set.

### Environment variables

| Where | Name | Purpose |
|---|---|---|
| `server/.env` | `MONGO_URI` | MongoDB connection string |
| `server/.env` | `JWT_SECRET` | Long random string used to sign tokens |
| `server/.env` | `CLIENT_URL` | Address of the web app, used for CORS (`http://localhost:5173` locally) |
| `server/.env` | `NODE_ENV` | `development` or `production` |
| `server/.env` | `PORT` | API port, 5000 by default |

## API design

| Method | Path | Who |
|---|---|---|
| POST | `/api/user/signup`, `/api/user/login` | Anyone |
| POST | `/api/user/logout` | Signed in |
| GET, POST | `/api/user/blogs` | Signed in |
| PUT | `/api/user/blogs/:id` | Signed in |
| GET | `/api/hotel`, `/api/hotel/:id` | Anyone |
| POST | `/api/hotel/:id/rating` | Signed in |
| POST, PUT, DELETE | `/api/hotel`, `/api/hotel/:id` | Admin |

## Status

- **Web app:** builds and runs. The pages do not call the API yet.
- **API: does not start yet.** The controllers use `import`/`export` while the routes use `require`; some files point to `../models/User.js`, but the folder is `model/`; and the blog handlers used in `User.routes.js` are not written.
- The booking routes are written but not mounted in `server.js`.
