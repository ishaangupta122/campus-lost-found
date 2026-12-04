# Architecture

How the project is organised and what each folder is for.

## Overview

```
lost-found/
  backend/          server: Java 21, Spring Boot, PostgreSQL
  frontend/         website: React, Vite, Tailwind CSS
  documents/        project report and presentation (PDF)
  README.md         setup, running, and how the app works
  ARCHITECTURE.md   this file
```

## How it fits together

1. The website (http://localhost:5173) and the server (http://localhost:8080) are two separate apps.
2. The website never touches the database. It sends requests to the server and gets JSON back.
3. After login the server gives the website a token, which is sent with every later request.
4. Nothing is public. Without a login the website shows only the login and sign-up pages, and the server rejects item requests with 401.
5. The website hides pages by role (student or admin), but the server checks again. The server is what really enforces access.

A request travels: **website → controller → service → repository → database**, and the reply comes back the same way.

## Backend

```
backend/
  pom.xml                                            Maven build: libraries and Java version
  .env.example                                       template for private settings (copy to .env)
  database/                                          SQL scripts: create database, sample data, reset
  uploads/                                           uploaded pictures (not in git)
  src/main/resources/
    application.properties                           server settings, filled from .env
  src/main/java/com/lostfound/
    Application.java                                 starts the server
    controller/                                      receives requests, sends replies
      AuthController                                 register, login, Google login, "who am I"
      ItemController                                 create, list, search, view, edit, close, delete items
      ClaimController                                claim an item, my claims, mark returned
      AdminController                                dashboard, users, approve/reject claims, all items
      UploadController                               upload and serve pictures
      HealthController                               is the server and database up?
    service/                                         the app's rules (who may do what)
      AuthService, JwtService, GoogleTokenVerifier   login and tokens
      ItemService, ClaimService, AdminService        items, claims, admin
      ImageStorageService, UploadCleanup             pictures and nightly cleanup
    repository/                                      reads and saves database rows
      UserRepository, ItemRepository, ClaimRepository, ItemSpecifications (search)
    model/                                           database tables and fixed value lists
      User, Item, Claim
      Role, ItemType, ItemStatus, ClaimStatus
    dto/                                             shapes of data sent in and out of the API
    config/                                          security rules, tokens, first admin account
    exception/                                       turns errors into one standard JSON reply
  src/test/java/com/lostfound/                       tests, same folders as the main code
```

## Frontend

```
frontend/
  package.json                     libraries and npm scripts
  .env.example                     template for settings (copy to .env)
  index.html                       the single HTML page
  vite.config.js                   dev server and build settings
  public/                          static files: favicon, placeholder picture
  src/
    main.jsx, App.jsx              starting point
    routes/                        which URL shows which page
      AppRoutes                    the list of pages
      ProtectedRoute               sends users who are not logged in to /login
    layouts/                       page frames
      MainLayout                   navbar around every page
      AdminLayout                  frame for the admin area
    pages/                         one file per page
      Login, Register              sign in and sign up
      Home, ItemDetail             browse, search, view an item
      ReportItem, EditItem         student: post or edit a report
      MyItems, MyClaims, Profile   student: own reports, claims, account
      AdminDashboard, AdminClaims,
      AdminItems, AdminUsers       admin area
      NotFound                     unknown URL
    components/                    reusable pieces: buttons, inputs, item cards, forms, dialogs
    contexts/                      shared state: logged-in user, pop-up messages
    hooks/                         small helpers: useAuth, useFetch, useDebounced, ...
    services/                      calls to the backend (api.js adds the login token)
    utils/                         constants, date formatting, picture URLs
    styles/global.css              Tailwind setup and theme colours
```

## Database tables

| Table | Holds |
|---|---|
| `users` | name, email, password (hashed), role |
| `items` | name, description, category, lost/found, location, date, status, picture, who reported it |
| `claims` | which item, which student, their message, status |

## Run and test

```bash
cd backend && mvn spring-boot:run      # server on :8080
cd frontend && npm run dev             # website on :5173
cd backend && mvn clean test           # tests (PostgreSQL must be running)
```
