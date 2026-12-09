<p align="center">
  <img src="docs/banner.png" alt="User List App – browse, search and add users with Redux Toolkit" width="100%" />
</p>

<h1 align="center">👥 User List App</h1>

<p align="center">
  A React app for browsing, searching and adding users, with global state handled by <b>Redux Toolkit</b>, styling by <b>Tailwind CSS</b> and animations by <b>Framer Motion</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-2-764ABC?logo=redux&logoColor=white" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer_Motion-11-0055FF?logo=framer&logoColor=white" alt="Framer Motion" />
</p>

---

## ✨ Features

- 📋 **User list** – users are fetched from the [JSONPlaceholder](https://jsonplaceholder.typicode.com/users) API and shown as cards (name, email, phone, company)
- 🔎 **Live search** – filter users by **name or email** as you type
- 👤 **User detail page** – email, phone, address and company for each user at `/users/:id`
- ➕ **Add a user** – a form for name, email and phone at `/add-user`; the new user is added to the Redux store and you're taken back to the list
- ⏳ **Loading and error states** tracked in Redux (`idle` → `loading` → `succeeded` / `failed`)
- 🎞️ **Smooth animations** on the page, heading and search box with Framer Motion
- 📱 **Responsive** card grid built with Tailwind CSS

## 🛠️ Tech Stack

| Area        | Technology |
| ----------- | ---------- |
| Framework   | React 18 (Create React App) |
| Routing     | React Router 7 |
| State       | Redux Toolkit + React Redux (thunk for fetching) |
| Styling     | Tailwind CSS 3, PostCSS, Autoprefixer |
| Animation   | Framer Motion |
| Data        | JSONPlaceholder REST API |

## 🧭 Routes

| Path          | Page              |
| ------------- | ----------------- |
| `/`           | User list + search |
| `/users/:id`  | User details      |
| `/add-user`   | Add a new user    |

## 🔄 Data Flow

```mermaid
flowchart LR
    API[(JSONPlaceholder<br/>/users)] -- fetchUsers thunk --> Store["Redux store<br/>users · status · error"]
    Store --> List[UserListPage]
    Store --> Detail[UserDetailPage]
    Add[AddUserPage] -- addUser --> Store
```

## 📂 Project Structure

```
Userlist-app/
└── src/
    ├── App.js                     # Routes
    ├── store.js                   # Redux store
    ├── features/
    │   └── users/userSlice.js     # Reducers + fetchUsers thunk
    ├── pages/
    │   ├── UserListPage.jsx
    │   ├── UserDetailPage.jsx
    │   └── AddUserPage.jsx
    └── components/
        ├── UserCard.jsx
        └── UserDetail.jsx
```

## 🚀 Getting Started

**Prerequisites:** Node.js 18+ and npm.

```bash
# 1. Clone the repository
git clone https://github.com/pranit9604/Userlist-app.git
cd Userlist-app

# 2. Install dependencies
npm install

# 3. Start the app
npm start
```

Open **http://localhost:3000** in your browser.

### Available scripts

| Command         | What it does                     |
| --------------- | -------------------------------- |
| `npm start`     | Run the app in development mode  |
| `npm test`      | Run tests in watch mode          |
| `npm run build` | Build the app for production     |

> Users you add are kept in Redux memory only, so they disappear when the page is refreshed.

## 👤 Author

**Pranit Kakan** – [@pranit9604](https://github.com/pranit9604)

If you like this project, please give it a ⭐!
