# Almarex-portfolio-Website-
This is a Personal Portfolio website that i created using HTML CSS and Js and it's fully responsive and The tutorial video will is availabale on my YoutuBe Channel Check it out on Almarex Web Dev on Youtube.

---

## Lightweight Backend Added
This project has been upgraded with a lightweight backend.

### Features
- Contact form submissions saved to MongoDB
- Projects CRUD with JWT-protected admin
- Simple admin panel at `admin.html`

### Setup
```bash
cd backend
cp .env.example .env   # fill MONGO_URI, ADMIN_PASSWORD, JWT_SECRET
npm install
npm start
```

- Open `index.html` for the site
- Open `admin.html` to login and manage data

---

## 🐳 Docker Deployment

You can deploy this project with Docker easily:

```bash
docker-compose up --build
```

- Backend runs on `http://localhost:5000`
- MongoDB runs on `localhost:27017`
- Connect frontend (`index.html`, `admin.html`) to API via `config.js` (`API_BASE` variable)

### Frontend API Base
- Edit `config.js` and set:
  ```js
  const API_BASE = "http://localhost:5000"; // or your deployed backend URL
  ```

### Docker (Backend)
```bash
cd backend
docker compose up --build
```
- API runs at `http://localhost:5000`
- MongoDB runs at `mongodb://localhost:27017`

### Without Docker
```bash
cd backend
cp .env.example .env
# set MONGO_URI, ADMIN_PASSWORD, JWT_SECRET
npm install
npm start
```
