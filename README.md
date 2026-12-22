# Eldeeb System (Construction Management API)

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

The back-end of a construction company management system. It is a Node.js / Express application that serves a REST API for the `eldeeb-client` front-end, an admin dashboard rendered with Pug, and real-time features over Socket.IO, with data stored in MongoDB.

## Tech stack
- Node.js, Express 4
- MongoDB (official driver and Mongoose)
- Pug templates for the admin dashboard
- Socket.IO with socketio-file-upload for real-time search and file uploads
- Passport (local strategy), express-session, Winston logging, Jimp for images, Moment
- Twilio client for outgoing messages
- PM2 cluster configuration (`apps.json`)

## Features
- REST API under `/api` for employees, contractors, suppliers, projects, notifications, to-do items, profile, login and status
- Projects module: managers, assigned employees, contractors and suppliers, progress entries, field photos, drawings, extracts and other files, site problems (open and solved), daily workers count
- Employees module: profile, roles, attendance per project, salary information, paid holidays, insurance and employee codes
- Notifications with read and unread state
- Admin dashboard (Pug views) for admins, employees, projects, contractors, suppliers, notifications and to-do items
- Socket.IO handlers for searching project managers and engineers and for uploading project and profile files

## Getting started
```bash
npm install
npm start
```
The MongoDB connection is configured in `utils/db.js`.
