# Project API Documentation

This document outlines all the API endpoints for the application, covering authentication, user account and session management, administration, and public-facing pages.

## Table of Contents

- [Authentication API](#authentication-api)
  - [Show Registration Page](#1-show-registration-page)
  - [Register New User](#2-register-new-user)
  - [Show Login Page](#3-show-login-page)
  - [Log In User](#4-log-in-user)
  - [Log Out User](#5-log-out-user)
- [Dashboard & Sessions API](#dashboard--sessions-api)
  - [Show Dashboard (Session List)](#1-show-dashboard-session-list)
  - [Create Session](#2-create-session)
  - [View Session Details](#3-view-session-details)
  - [Add Rage Log to Session](#4-add-rage-log-to-session)
  - [Rename Session](#5-rename-session)
  - [Delete Session](#6-delete-session)
- [Account Management API](#account-management-api)
  - [Show Account Page](#1-show-account-page)
  - [Generate Invite Code (Account)](#2-generate-invite-code-account)
  - [Get Rage Progression Analytics](#3-get-rage-progression-analytics)
  - [Change Password](#4-change-password)
  - [Clear User Data](#5-clear-user-data)
- [Admin Panel API](#admin-panel-api)
  - [Show Admin Panel](#1-show-admin-panel)
  - [Create User](#2-create-user)
  - [Generate Invite Code (Admin)](#3-generate-invite-code-admin)
  - [Delete Invite Code](#4-delete-invite-code)
  - [Purge Cache](#5-purge-cache)
  - [Edit User Permissions](#6-edit-user-permissions)
  - [Delete User](#7-delete-user)
- [Leaderboard API](#leaderboard-api)
  - [Show Leaderboards](#1-show-leaderboards)
- [Legacy API (app.js)](#legacy-api-appjs)
  - [Show Dashboard (Legacy)](#1-show-dashboard-legacy)
  - [Submit Rage (Legacy)](#2-submit-rage-legacy)
  - [Show Settings Page (Legacy)](#3-show-settings-page-legacy)
  - [Change Password (Legacy)](#4-change-password-legacy)
  - [Delete Rage History (Legacy)](#5-delete-rage-history-legacy)

---

## Authentication API

Handles user registration, login, and logout. All routes are defined in `routes/auth.js`.

### 1. Show Registration Page

-   **Endpoint:** `GET /register`
-   **Method:** `GET`
-   **Description:** Renders the user registration page.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders the `register.ejs` view.

### 2. Register New User

-   **Endpoint:** `POST /register`
-   **Method:** `POST`
-   **Description:** Validates an invite code, checks for username availability, creates a new user, and marks the invite code as used. This entire process is wrapped in a database transaction to ensure data integrity. Upon successful registration, the user is automatically logged in.
-   **Request Body:**
    -   `username` (string, required): The desired username for the new account.
    -   `password` (string, required): The password for the new account (min 8 characters).
    -   `invite_code` (string, required): A valid, unused invite code.
-   **Success Response:**
    -   Creates a new session for the user.
    -   Redirects to `/dashboard` with a success flash message: `Welcome! Your account has been created.`
-   **Error Response:**
    -   Redirects to `/register` with an error flash message if any validation fails (missing fields, short password, invalid/used code, taken username).
    -   Forwards other database errors to the Express error handler.

### 3. Show Login Page

-   **Endpoint:** `GET /login`
-   **Method:** `GET`
-   **Description:** Renders the user login page.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders the `login.ejs` view.

### 4. Log In User

-   **Endpoint:** `POST /login`
-   **Method:** `POST`
-   **Description:** Authenticates a user's credentials. If successful, it creates a session cookie.
-   **Request Body:**
    -   `username` (string, required): The user's username.
    -   `password` (string, required): The user's password.
-   **Success Response:**
    -   Creates a new session for the user.
    -   Redirects to `/dashboard`.
-   **Error Response:**
    -   Redirects to `/login` with an error flash message if credentials are incorrect or the account is suspended (`permission_level: 0`).
    -   Forwards other database errors to the Express error handler.

### 5. Log Out User

-   **Endpoint:** `GET /logout`
-   **Method:** `GET`
-   **Description:** Destroys the user's current session and clears their session cookie.
-   **Success Response:**
    -   Redirects to the home page (`/`).
-   **Error Response:**
    -   Forwards any session destruction errors to the Express error handler.

---

## Dashboard & Sessions API

Handles the main user dashboard and the creation/management of individual rage sessions. All routes are defined in `routes/dashboard.js` and require authentication.

### 1. Show Dashboard (Session List)

-   **Endpoint:** `GET /dashboard`
-   **Method:** `GET`
-   **Description:** Retrieves a paginated list of all sessions created by the authenticated user, ordered by the most recent.
-   **Query Parameters:**
    -   `page` (integer, optional): The page number to display. Defaults to `1`.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders the `dashboard.ejs` view with `user`, `sessions`, `currentPage`, and `totalPages` variables.
-   **Error Response:**
    -   **Status:** `500 Internal Server Error`

### 2. Create Session

-   **Endpoint:** `POST /dashboard/sessions`
-   **Method:** `POST`
-   **Description:** Creates a new, named session for the user.
-   **Request Body:**
    -   `sessionName` (string, required): The name for the new session.
-   **Success Response:**
    -   Redirects to the new session's detail page: `/dashboard/session/:id`.
-   **Error Response:**
    -   Redirects to `/dashboard` with a flash error message if `sessionName` is empty.

### 3. View Session Details

-   **Endpoint:** `GET /dashboard/session/:id`
-   **Method:** `GET`
-   **Description:** Fetches a specific session and its aggregate statistics, verifying that the session belongs to the authenticated user.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the session to view.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders the `session.ejs` view with `user`, `session`, and `stats` objects.
-   **Error Response:**
    -   **Status:** `403 Forbidden` if the user does not own the session.

### 4. Add Rage Log to Session

-   **Endpoint:** `POST /dashboard/session/:id/rage`
-   **Method:** `POST`
-   **Description:** Records a new rage log within a session. In a transaction, it adds the log and updates the user's global `total_rage` and `total_deaths`.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the session.
-   **Request Body:**
    -   `rageLevel` (integer, required): A number between 1 and 10.
    -   `ragePhrase` (string, required): The phrase associated with the event.
-   **Success Response:**
    -   Redirects to the session detail page: `/dashboard/session/:id?updated=true`.
-   **Error Response:**
    -   **Status:** `400 Bad Request` if validation fails.
    -   **Status:** `403 Forbidden` if the user does not own the session.

### 5. Rename Session

-   **Endpoint:** `POST /dashboard/session/:id/rename`
-   **Method:** `POST`
-   **Description:** Changes the name of a session after verifying ownership.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the session to rename.
-   **Request Body:**
    -   `newName` (string, required): The new name for the session.
-   **Success Response:**
    -   Redirects to `/dashboard/session/:id` with a success flash message.
-   **Error Response:**
    -   Redirects to `/dashboard/session/:id` with an error flash message on failure.

### 6. Delete Session

-   **Endpoint:** `POST /dashboard/session/:id/delete`
-   **Method:** `POST`
-   **Description:** Permanently deletes a session and its logs. In a transaction, it calculates the session's stats, deletes the session (cascading to logs), and subtracts the stats from the user's global totals to keep them in sync.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the session to delete.
-   **Success Response:**
    -   Redirects to `/dashboard` with a success flash message.
-   **Error Response:**
    -   Redirects to `/dashboard` with an error flash message on failure.

---

## Account Management API

Handles user-specific settings, stats, and data management. All routes are defined in `routes/account.js` and require authentication.

### 1. Show Account Page

-   **Endpoint:** `GET /account`
-   **Method:** `GET`
-   **Description:** Renders the main user account page with lifetime statistics, available invite codes, and invite code generation eligibility.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders `account.ejs` with `stats`, `inviteCodes`, and `canGenerateCode` objects.
-   **Error Response:**
    -   Forwards database errors to the Express error handler.

### 2. Generate Invite Code (Account)

-   **Endpoint:** `POST /account/generate-invite`
-   **Method:** `POST`
-   **Description:** Creates a new unique invite code. Standard users are limited to one code generation per calendar month.
-   **Success Response:**
    -   Redirects to `/account` with a success flash message.
-   **Error Response:**
    -   Redirects to `/account` with an error flash message if the user has already generated a code this month.

### 3. Get Rage Progression Analytics

-   **Endpoint:** `GET /account/analytics/rage-progression`
-   **Method:** `GET`
-   **Description:** Fetches aggregated data for the rage progression chart, showing average rage per death number in a session. Designed for an AJAX request.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Content-Type:** `application/json`
    -   **Body:** `[ { "death_number": 1, "average_rage": "5.5" }, ... ]`
-   **Error Response:**
    -   **Status:** `500 Internal Server Error`
    -   **Body:** `{ "message": "Failed to fetch chart data." }`

### 4. Change Password

-   **Endpoint:** `POST /account/change-password`
-   **Method:** `POST`
-   **Description:** Allows a user to change their password after verifying the current one.
-   **Request Body:**
    -   `currentPassword` (string, required): The user's existing password.
    -   `newPassword` (string, required): The new password (min 8 characters).
    -   `confirmPassword` (string, required): Confirmation of the new password.
-   **Success Response:**
    -   Redirects to `/account` with a success flash message.
-   **Error Response:**
    -   Redirects to `/account` with an error flash message on validation failure.

### 5. Clear User Data

-   **Endpoint:** `POST /account/clear-data`
-   **Method:** `POST`
-   **Description:** Permanently deletes all of the user's `sessions` and associated `rage_logs` in a transaction. Resets `total_rage` and `total_deaths` to zero.
-   **Success Response:**
    -   Redirects to `/account` with a success flash message.
-   **Error Response:**
    -   Redirects to `/account` with an error flash message on failure.

---

## Admin Panel API

Handles administrative tasks like user management, invite code generation, and server monitoring. All routes are defined in `routes/admin.js` and require administrator permissions.

### 1. Show Admin Panel

-   **Endpoint:** `GET /admin`
-   **Method:** `GET`
-   **Description:** Renders the main admin dashboard with lists of users, invite codes, and server metrics (CPU/RAM, DB connections, uptime).
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders `admin.ejs` with `users`, `invites`, and `serverMetrics` objects.
-   **Error Response:**
    -   Forwards errors to the Express error handler.

### 2. Create User

-   **Endpoint:** `POST /admin/create-user`
-   **Method:** `POST`
-   **Description:** Creates a new user with a username, password, and permission level.
-   **Request Body:**
    -   `username` (string, required)
    -   `password` (string, required)
    -   `permission_level` (integer, required)
-   **Success Response:**
    -   Redirects to `/admin` with a success flash message.
-   **Error Response:**
    -   Redirects to `/admin` with an error flash message on validation failure.

### 3. Generate Invite Code (Admin)

-   **Endpoint:** `POST /admin/generate-invite`
-   **Method:** `POST`
-   **Description:** Creates a new unique invite code, associated with the creating admin. No rate limits apply.
-   **Success Response:**
    -   Redirects to `/admin` with a success flash message.
-   **Error Response:**
    -   Redirects to `/admin` with an error flash message on failure.

### 4. Delete Invite Code

-   **Endpoint:** `POST /admin/delete-invite/:id`
-   **Method:** `POST`
-   **Description:** Deletes an invite code by its ID.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the invite code to delete.
-   **Success Response:**
    -   Redirects to `/admin` with a success flash message.
-   **Error Response:**
    -   Redirects to `/admin` with an error flash message on failure.

### 5. Purge Cache

-   **Endpoint:** `POST /admin/purge-cache`
-   **Method:** `POST`
-   **Description:** Flushes all data from the application cache (e.g., leaderboard data).
-   **Success Response:**
    -   Redirects to `/admin` with a success flash message.

### 6. Edit User Permissions

-   **Endpoint:** `POST /admin/edit-user/:id`
-   **Method:** `POST`
-   **Description:** Updates the `permission_level` for a specific user. An admin cannot change their own permissions.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the user to edit.
-   **Request Body:**
    -   `permission_level` (integer, required): Valid values are `0` (Suspended), `1` (User), `5` (Admin).
-   **Success Response:**
    -   Redirects to `/admin` with a success flash message.
-   **Error Response:**
    -   Redirects to `/admin` with an error flash message on failure.

### 7. Delete User

-   **Endpoint:** `POST /admin/delete-user/:id`
-   **Method:** `POST`
-   **Description:** Permanently deletes a user. An admin cannot delete their own account.
-   **URL Parameters:**
    -   `id` (integer, required): The ID of the user to delete.
-   **Success Response:**
    -   Redirects to `/admin` with a success flash message.
-   **Error Response:**
    -   Redirects to `/admin` with an error flash message on failure.

---

## Leaderboard API

Handles the public-facing leaderboard. This route is defined in `routes/leaderboard.js` and does not require authentication.

### 1. Show Leaderboards

-   **Endpoint:** `GET /leaderboard`
-   **Method:** `GET`
-   **Description:** Retrieves top users ranked by total rage and total deaths. Data is cached server-side by the `leaderboardService`. Response headers are set to prevent client-side caching.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders `leaderboard.ejs` with `rageLeaders` and `deathLeaders` arrays.
-   **Error Response:**
    -   Forwards errors to the Express error handler.

---

## Legacy API (app.js)

**Note:** These routes appear to be from an earlier version of the application. The functionality in `/dashboard` has been superseded by the more advanced session-based routes in `routes/dashboard.js`. These routes are defined in `routes/app.js` and require authentication.

### 1. Show Dashboard (Legacy)

-   **Endpoint:** `GET /dashboard`
-   **Method:** `GET`
-   **Description:** Retrieves the user's global total rage, average rage, and most common phrase.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders `index.ejs` with `totalRage`, `averageRage`, and `mostCommonPhrase`.

### 2. Submit Rage (Legacy)

-   **Endpoint:** `POST /rage`
-   **Method:** `POST`
-   **Description:** Records a new rage log entry (not associated with a session) and updates the user's global `total_rage`.
-   **Request Body:**
    -   `rageLevel` (integer, required)
    -   `ragePhrase` (string, required)
-   **Success Response:**
    -   Redirects to `/dashboard?updated=true`.

### 3. Show Settings Page (Legacy)

-   **Endpoint:** `GET /settings`
-   **Method:** `GET`
-   **Description:** Renders the user settings page, using query parameters for feedback messages.
-   **Success Response:**
    -   **Status:** `200 OK`
    -   **Action:** Renders `settings.ejs`.

### 4. Change Password (Legacy)

-   **Endpoint:** `POST /settings/change-password`
-   **Method:** `POST`
-   **Description:** Updates the user's password.
-   **Success Response:**
    -   Redirects to `/settings?success=...`
-   **Error Response:**
    -   Redirects to `/settings?error=...`

### 5. Delete Rage History (Legacy)

-   **Endpoint:** `POST /settings/delete-history`
-   **Method:** `POST`
-   **Description:** Deletes all of a user's `rage_logs` and resets their `total_rage` counter.
-   **Success Response:**
    -   Redirects to `/settings?success=...`
-   **Error Response:**
    -   Redirects to `/settings?error=...`