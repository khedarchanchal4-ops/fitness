# Fitness Club

A full-stack gym website: public home page, member accounts, member dashboard and a separate admin dashboard.

**Stack:** React (Vite) · Node.js + Express · MongoDB (Mongoose) · bcrypt · JWT in an httpOnly cookie

```
fitness-club/
├── client/                 React app (Vite)
│   └── src/ pages/ components/ api.js AuthContext.jsx styles.css
├── server/                 Express API
│   ├── config/db.js        MongoDB connection
│   ├── models/index.js     User, Media, Banner, Trainer, Plan, Announcement, SiteInfo, MembershipRequest, Message
│   ├── middleware/         auth (login + admin role), validate, upload (multer)
│   ├── routes/             auth, public, user, admin
│   ├── scripts/            seed.js, createAdmin.js
│   ├── uploads/            uploaded photos and videos (git-ignored)
│   └── server.js
└── package.json            helper scripts
```

## Run it locally

You need **Node.js 18+** and **MongoDB** (local install, or a free MongoDB Atlas connection string).

```bash
# 1. Install everything
npm run install:all

# 2. Configure the server
cp server/.env.example server/.env
#    Open server/.env and set:
#    - MONGO_URI   (default works for a local MongoDB)
#    - JWT_SECRET  (generate with: node -e "console.log(require('crypto').randomBytes(48).toString('hex'))")

# 3. Add sample photos, trainers, plans and announcements
npm run seed

# 4. Create your admin account (asks for name, email, phone and a hidden password)
npm run create-admin

# 5. Start API (port 5000) and website (port 5173)
npm run dev
```

Open **http://localhost:5173**. Log in with the admin account and you are taken to **/admin**.

### Production
```bash
npm run build      # builds client/dist
NODE_ENV=production npm start   # Express serves the API and the built site on PORT (default 5000)
```
Set `NODE_ENV=production`, a strong `JWT_SECRET` and `CLIENT_URL` to your site address, and serve over HTTPS.

## Features

- **Home:** rotating banners, about, facilities, photo and video gallery, trainers, plans, contact details and a message form.
- **Accounts:** register (name, email, phone, password), log in/out, forgot and reset password, update profile and password.
- **Member dashboard:** profile, gallery, plans (send a membership request and track its status), announcements, contact the gym.
- **Admin dashboard (/admin):** banners, photo and video upload/delete, trainers, plans, announcements, users (block/unblock), membership requests (approve/reject), member messages, website info.

## Security

- Passwords hashed with bcrypt (12 rounds); every user has their own password and a unique email.
- Login session is a signed JWT in an httpOnly, SameSite cookie (Secure in production), 7 days.
- Role and blocked status are checked in the database on every request; all `/api/admin/*` routes require the admin role. Public sign-up can only create `user` accounts, so the only way to get an admin is `npm run create-admin` on the server.
- Input validated on the server (express-validator and a field whitelist); uploads limited to JPG, PNG, WEBP, GIF, MP4 and WEBM with random file names and a 100 MB limit.
- Helmet headers, CORS limited to `CLIENT_URL`, rate limits on the API and tighter limits on login, register and password reset.
- Password reset tokens are stored hashed and expire after 1 hour. Without SMTP settings the reset link prints in the server console.

## Notes

- Sample photos and trainer images are Unsplash links and the sample video is a placeholder. Replace them from the admin panel (the home page shows a fallback tile if an image fails to load).
- Prices show the currency symbol set in Admin > Website info.
- Back up `server/uploads/` along with your database, or move uploads to cloud storage for production.
