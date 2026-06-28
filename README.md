# 🚀 GitHub Profile Analyzer

A full-stack web application that analyzes any GitHub user's profile using the GitHub REST API.

The application displays profile information, repository statistics, language usage, charts, and repository details while teaching modern web development concepts from frontend to backend.

---

# 📸 Preview

```
Input
------
torvalds

Output
------
👤 Profile
📊 Statistics
📁 Repositories
📈 Charts
⭐ Top Repositories
```

---

# 🎯 Project Goal

This project is designed as a complete real-world learning project.

Instead of only building a CRUD application, you'll learn how a frontend communicates with a backend, how APIs work, asynchronous JavaScript, deployment, caching, data processing, and project organization.

---

# ✨ Features

## User Profile

- Avatar
- Name
- Username
- Bio
- Company
- Location
- Blog
- Followers
- Following
- Public Repositories
- Account Created Date

---

## Repository Statistics

- Total repositories
- Total stars
- Total forks
- Most starred repository
- Most forked repository
- Most used language
- Recently updated repositories

---

## Repository List

Each repository card displays:

- Repository name
- Description
- Language
- Stars
- Forks
- Open Issues
- Last Updated
- Repository Link

---

## Charts

- Language Distribution (Pie Chart)
- Repository Stars (Bar Chart)
- Fork Distribution
- Repository Activity

---

## Search History

Store searched usernames using Local Storage.

Example

```
torvalds

gaearon

JakeWharton

Ashish
```

---

## Loading States

- Loading Spinner
- Skeleton Cards

---

## Error Handling

Display user-friendly messages for:

- User Not Found
- Network Error
- GitHub Rate Limit Exceeded

---

# 🛠 Tech Stack

## Frontend

- HTML5
- CSS3
- JavaScript (ES6+)
- Chart.js

---

## Backend

- Node.js
- Express.js

---

## APIs

- GitHub REST API

---

## Deployment

- Vercel (Frontend)
- Render (Backend)

---

# 📚 Learning Roadmap

---

## Phase 1 — HTML

Learn semantic HTML.

### Topics

- Header
- Main
- Section
- Footer
- Article
- Nav
- Form
- Input
- Button
- Label

Instead of

```html
<div>
<div>
<div>
```

Use

```html
<header>

<main>

<section>

<footer>
```

---

## Forms

Understand

- submit event
- preventDefault()
- Input validation

---

## Reusable Components

Create reusable cards.

- Profile Card
- Repository Card
- Stats Card
- Language Card

---

# 🎨 CSS

---

## Flexbox

Learn

```css
display: flex;

justify-content:

align-items:

gap:
```

---

## Grid

Display repositories in responsive grids.

```
Repo

Repo

Repo

Repo
```

---

## Responsive Design

Desktop

↓

Tablet

↓

Mobile

using

```css
@media
```

---

## Animations

- Hover Effects
- Loading Spinner
- Fade In
- Skeleton Loading

---

# ⚡ JavaScript

---

## Variables

```javascript
const

let
```

---

## Functions

```javascript
function

arrow functions
```

---

## Objects

GitHub API returns

```json
{
"name":"Ashish",
"followers":40,
"location":"India"
}
```

Access data

```javascript
user.name

user.followers

user.location
```

---

## Arrays

Repositories

```json
[
{},
{},
{},
{}
]
```

Practice

```javascript
map()

filter()

reduce()

find()

sort()

slice()

forEach()
```

---

## Fetch API

Learn

```javascript
fetch()
```

Understand

- GET Requests
- JSON
- Response Objects
- Status Codes

---

## Promises

Understand

- Pending
- Fulfilled
- Rejected

---

## Async Await

```javascript
async function getUser(){

const response = await fetch(...)

const data = await response.json()

}
```

---

## Error Handling

Practice

```javascript
try

catch

finally
```

Handle

- 404
- Network Error
- Rate Limits

---

## DOM Manipulation

Create UI dynamically.

Learn

```javascript
createElement()

appendChild()

innerHTML

textContent

classList
```

---

## Events

- submit
- click
- keypress
- input

---

# 🖥 Backend (Node.js)

Architecture

```
Browser

↓

Express Server

↓

GitHub API
```

Why?

- Hide API Keys
- Caching
- Authentication
- Save Search History

---

## Learn

- Express
- Middleware
- Routing
- Controllers
- Services
- Environment Variables
- Status Codes

---

# 🌐 REST APIs

Understand

```
GET

POST

PUT

DELETE
```

Even if only GET is used initially.

---

## API Endpoints

```
GET /api/user/:username
```

```
GET /api/repos/:username
```

```
GET /api/stats/:username
```

---

# 🐙 GitHub API

Learn

## Users API

```
/users/{username}
```

## Repository API

```
/users/{username}/repos
```

Later

```
followers

following

events

organizations

starred
```

---

# 📊 Data Processing

GitHub returns

```
100 repositories
```

Convert into

- Language Count
- Average Stars
- Average Forks
- Most Used Language
- Most Starred Repository

Practice

```javascript
reduce()

map()

sort()
```

Example

Input

```
JavaScript

Python

JavaScript

Go

Java

JavaScript
```

Output

```
JavaScript : 3

Java : 1

Python : 1

Go : 1
```

---

# 📈 Charts

Use

- Chart.js

Charts

- Pie Chart
- Bar Chart
- Doughnut Chart

---

# 💾 Local Storage

Save

- Search History
- Theme Preference
- Favorite Profiles

Learn

```javascript
setItem()

getItem()

JSON.stringify()

JSON.parse()
```

---

# ⚡ Backend Caching

Store

- User
- Repositories
- Statistics

Expiration

```
5 Minutes
```

Learn

- Memory Cache
- Cache Expiration

---

# 📑 Pagination

Instead of

```
500 repositories
```

Display

```
20

↓

Next

↓

20
```

Learn

```javascript
slice()

Current Page

Next

Previous
```

---

# ⌛ Loading States

Display

- Loading Spinner
- Skeleton Cards

instead of blank screens.

---

# ❌ Error UI

Display meaningful messages.

Examples

```
User Not Found
```

```
Network Error
```

```
GitHub Rate Limit Exceeded
```

---

# 🚀 Deployment

Frontend

```
Vercel
```

Backend

```
Render
```

Learn

- Production Builds
- HTTPS
- Environment Variables
- Deployment

---

# 🌳 Git Workflow

Practice

```bash
git init

git add .

git commit -m "Initial Commit"

git branch

git checkout

git merge

git push
```

---

# 📁 Project Structure

```
github-profile-analyzer/
│
├── frontend/
│   ├── index.html
│   ├── css/
│   │   ├── style.css
│   │   └── responsive.css
│   ├── js/
│   │   ├── api.js
│   │   ├── ui.js
│   │   ├── charts.js
│   │   ├── storage.js
│   │   └── main.js
│   └── assets/
│
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── middleware/
│   ├── utils/
│   ├── package.json
│   └── .env
│
├── README.md
└── .gitignore
```

---

# ⭐ Stretch Features

- 🌙 Dark/Light Theme
- ⭐ Favorite Profiles
- 🔍 Repository Search
- 🗂 Filter by Language
- 📊 Advanced Charts
- ⚖ Compare Two GitHub Users
- 📄 Export Profile as PDF
- 🔗 Shareable URLs
- ⚡ Backend Caching
- 🧪 Unit Testing
- 🔐 GitHub OAuth Login

---

# 📚 Skills You'll Learn

### Frontend

- Semantic HTML
- CSS Flexbox
- CSS Grid
- Responsive Design
- DOM Manipulation
- Event Handling
- JavaScript ES6+

### JavaScript

- Objects
- Arrays
- Fetch API
- Async/Await
- Promises
- Error Handling
- Local Storage

### Backend

- Node.js
- Express.js
- REST APIs
- Middleware
- Controllers
- Services
- Environment Variables

### APIs

- GitHub REST API
- JSON Processing
- Pagination
- Rate Limiting

### Deployment

- Vercel
- Render
- Production Environment

### Developer Workflow

- Git
- GitHub
- Project Structure
- Debugging
- Documentation

---

# 🎯 Final Outcome

After completing this project, you'll have built a production-ready full-stack application that demonstrates:

- Modern frontend development
- Backend API development
- Third-party API integration
- Data processing and visualization
- Responsive UI design
- Deployment to production
- Professional project organization
- Git and GitHub workflow

This project serves as an excellent portfolio piece and provides a strong foundation for more advanced applications like DevPulse, GitHub Prioritization Engine, or other developer tools.

---

## 👨‍💻 Happy Coding!

If you found this project helpful, consider giving it a ⭐ on GitHub once it's complete and continue improving it with new features.