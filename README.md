![MERN Auth — full-stack authentication with MongoDB, Express, React and Node.js](docs/banner.svg)

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp; · &nbsp;
  <a href="#how-sign-in-works">How sign-in works</a> &nbsp; · &nbsp;
  <a href="#api-reference">API reference</a> &nbsp; · &nbsp;
  <a href="docs/structure.md">Project structure</a>
</p>

Create an account, sign in, and open a protected profile. This app shows how a React client and an Express API use a JSON Web Token (JWT) to keep a user signed in across page reloads.

| Create an account | Log in | View your profile |
| :---: | :---: | :---: |
| [![Sign-up form](docs/signup.png)](docs/signup.png) | [![Login form with sample credentials](docs/login.png)](docs/login.png) | [![Protected profile for a sample user](docs/home.png)](docs/home.png) |

## Quick start

Use Node.js with npm and a running MongoDB instance. The walkthrough was tested with Node.js 22 and MongoDB 8.2.

**1. Clone the repository and install both sets of dependencies.**

```sh
git clone https://github.com/NaveenSPrabhu/mern-auth-app.git
cd mern-auth-app
npm ci --prefix backend
npm ci --prefix frontend
```

**2. Set up the local API.** Run this once from the project root. It creates `backend/.env` from the [example](backend/.env.example), generates a random signing key and preserves any existing file.

```sh
node -e "const fs = require('node:fs'), key = require('node:crypto').randomBytes(32).toString('hex'); fs.writeFileSync('backend/.env', fs.readFileSync('backend/.env.example', 'utf8').replace('JWT_SECRET=', 'JWT_SECRET=' + key), { flag: 'wx' })"
```

The default database is `mongodb://127.0.0.1:27017/mern_auth`. If you use a different instance, set `MONGODB_URI` in `backend/.env`. Keep the API on port `3000` because the React components use that address.

**3. Start the API and the frontend** in separate terminals from the repository root.

| Terminal | Command | Open |
| --- | --- | --- |
| API | `npm start --prefix backend` | [Health check](http://localhost:3000/) |
| React | `npm run dev --prefix frontend` | [MERN login](http://localhost:5174/) |

These links open services on your computer after both commands are running. The React server uses port `5174` and stops if that port is busy. Check the terminal for startup errors before opening the link.

**Try the full flow.** Open **Sign Up**, enter a sample email and a password of at least six characters, then log in. Refresh the profile to see the session persist. Select **Logout** and revisit [the profile](http://localhost:5174/home) to see the redirect back to login.

## How sign-in works

1. **Registration** — The [API](backend/server.js) normalizes the username, hashes the password with bcryptjs and saves the [user](backend/models/User.js) in MongoDB.
2. **Login** — The API compares the submitted password with the stored hash. On success, it issues a signed JWT. The default lifetime is one hour, configurable with `JWT_EXPIRES_IN`.
3. **Profile** — The [React home page](frontend/src/components/Home.jsx) sends the token to `GET /auth`. The [middleware](backend/middleware/authMiddleware.js) verifies it before the API returns the username, user ID and account creation date.
4. **Logout** — The client clears the token and username from `localStorage` and returns to the login screen. An expired or invalid token also sends the user back to login.

> [!NOTE]
> This is a learning project. Logout clears the browser’s copy of the JWT. A previously issued token remains valid until it expires.

## API reference

The API listens at `http://localhost:3000`. Both POST routes accept JSON. The form labels the first field **Email** and sends its value as `username`.

| Method | Route | Input | Success |
| --- | --- | --- | --- |
| `GET` | `/` | None | `200` API status |
| `POST` | `/signup` | `username`, `password` | `201` Registered username |
| `POST` | `/login` | `username`, `password` | `200` Token and user details |
| `GET` | `/auth` | `Authorization: Bearer <token>` | `200` User profile |

<details>
<summary>Common responses and local setup checks</summary>

- **400** — Check that both fields are filled in. Registration requires at least six password characters.
- **401** — Check the login details or sign in again to obtain a fresh token.
- **409** — That username is registered. Use **Log In** or choose another username.
- **Network error** — Check the [API status](http://localhost:3000/) and confirm that the backend terminal reports a MongoDB connection.
- **EEXIST during setup** — The environment file already exists. Review the existing settings and continue with step 3.

</details>

---

Built by [Naveen S Prabhu](https://github.com/NaveenSPrabhu)
