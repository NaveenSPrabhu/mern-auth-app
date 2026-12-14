# Project structure

[Back to the README](../README.md)

The frontend handles navigation and forms. The backend manages accounts, verifies tokens and reads profiles from MongoDB.

```text
mern-auth-app/
├── backend/
│   ├── middleware/
│   │   └── authMiddleware.js
│   ├── models/
│   │   └── User.js
│   ├── .env.example
│   ├── .env                # Local configuration, ignored by Git
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Signup.jsx
│   │   │   ├── Login.jsx
│   │   │   └── Home.jsx
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── package-lock.json
├── docs/
│   ├── banner.svg
│   ├── signup.png
│   ├── login.png
│   ├── home.png
│   └── structure.md
├── .gitignore
└── README.md
```

## Follow a request

| Screen | Client | Server |
| --- | --- | --- |
| Create an account | [Signup.jsx](../frontend/src/components/Signup.jsx) | [Registration route](../backend/server.js) and [user model](../backend/models/User.js) |
| Sign in | [Login.jsx](../frontend/src/components/Login.jsx) | [Login route](../backend/server.js) |
| Load the profile | [Home.jsx](../frontend/src/components/Home.jsx) | [Token middleware](../backend/middleware/authMiddleware.js) and [profile route](../backend/server.js) |

[App.jsx](../frontend/src/App.jsx) maps the three browser routes. [App.css](../frontend/src/App.css) contains the styles for the forms, profile and status messages.
