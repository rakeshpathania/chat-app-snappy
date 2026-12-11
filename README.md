# Snappy: Real-time Chat

A one-to-one chat app with live messaging over Socket.io, a Node.js and MongoDB backend, and a React client with avatars and emoji.

## Features

- Register, log in and pick an avatar
- See all users and open a private chat room with any of them
- Messages delivered instantly over Socket.io rooms and stored in MongoDB
- Chat history loaded from the API when a conversation opens
- Emoji picker and toast notifications in the React client

## API

| Method | Path | Description |
|---|---|---|
| POST | /user/register | Create an account |
| POST | /user/login | Log in |
| POST | /user/setavatar/:id | Save the chosen avatar |
| GET | /user/allusers/:id | List other users |
| GET | /user/logout/:id | Log out |
| POST | /messages/addmsg | Save a message |
| POST | /messages/getmsg | Get a conversation's messages |

## Tech stack

Node.js · Express · Socket.io · MongoDB (Mongoose) · JWT · React · styled-components

## Running

```bash
# server
cd server && npm install && npm start
# client
cd public && npm install && npm start
```

Create `server/.env` with `PORT`, `MONGO_URL` and `JWT_KEY`. Keep `.env` files out of git.
