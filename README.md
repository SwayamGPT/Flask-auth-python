# Flask Auth

A login system with a Flask API, a React front end and MongoDB. Users can sign up with an email and password or with Google.

## Features

- Email and password accounts, with passwords hashed by bcrypt
- Google sign-in (OAuth 2.0)
- JWT access tokens that expire, and are revoked on logout
- A protected route and page to show it working

## Requirements

- Python 3 and Node.js 20.19 or newer
- MongoDB
- For Google sign-in, an OAuth client from the Google Cloud Console

## Setup

**Backend**, on http://localhost:5000:

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install flask flask-cors pymongo python-dotenv bcrypt pyjwt requests requests-oauthlib
python flask-auth.py
```

**Front end**, on http://localhost:5173, in a second terminal:

```bash
npm install
npm run dev
```

The front end's address for the API is set in `src/api.js` and `src/pages/Login.jsx`.

## Configuration

Create a `.env` file in this folder, and don't commit it:

| Variable | Default | Purpose |
|---|---|---|
| `JWT_SECRET` | `please_change_me` | Signs the tokens. Always set your own long random value |
| `FLASK_SECRET` | random at each start | Signs the session used during Google sign-in |
| `JWT_EXP_HOURS` | `1` | How long a token lasts |
| `MONGO_URI` | `mongodb://localhost:27017` | Database server |
| `MONGO_DB` | `auth_demo` | Database name |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | none | Needed only for Google sign-in |
| `GOOGLE_REDIRECT_URI` | `http://localhost:5000/auth/google/callback` | Must also be listed in the Google Cloud Console |
| `FRONTEND_URL` | `http://localhost:5173` | Where users return after Google sign-in |

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/` | Health check |
| POST | `/register` | Creates an account from `name`, `email` and `password`, and returns a token |
| POST | `/login` | Returns a token |
| GET | `/auth/google` | Starts Google sign-in in the browser |
| GET | `/auth/google/callback` | Google returns here |
| POST | `/login/google` | Exchanges a Google authorization code for a token |
| GET | `/protected` | Needs a token |
| POST | `/logout` | Needs a token, and revokes it |

Send the token as `Authorization: Bearer <token>`.

## Before using it in production

The code is set up for local development. Turn off Flask's debug mode, remove the `OAUTHLIB_INSECURE_TRANSPORT` line so that Google sign-in requires HTTPS, and change the allowed CORS origin, all in `flask-auth.py`.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
