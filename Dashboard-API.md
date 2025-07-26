# Dashboard & Sessions API Documentation

This document outlines the API endpoints for the main user dashboard and session management. These routes allow users to organize their rage logs into distinct sessions.

## Authentication

All routes documented here are protected and require the user to be authenticated. Access is controlled by the `isAuthenticated` middleware.

---

## Endpoints

### 1. Show Dashboard (Session List)

Fetches and displays a paginated list of the user's sessions.

*   **Endpoint:** `GET /dashboard`
*   **Method:** `GET`
*   **Description:** Retrieves a list of all sessions created by the authenticated user, ordered by the most recent. The list is paginated to handle a large number of sessions.
*   **Query Parameters:**
    *   `page` (integer, optional): The page number to display. Defaults to `1`.
*   **Success Response:**
    *   **Status:** `200 OK`
    *   **Action:** Renders the `dashboard.ejs` view with `user`, `sessions`, `currentPage`, and `totalPages` variables.
*   **Error Response:**
    *   **Status:** `500 Internal Server Error`
    *   **Body:** A plain text response: `Server error.`

---

### 2. Create Session

Creates a new session for the user.

*   **Endpoint:** `POST /dashboard/sessions`
*   **Method:** `POST`
*   **Description:** Creates a new, named session associated with the authenticated user.
*   **Request Body:**
    *   `sessionName` (string, required): The name for the new session.
*   **Success Response:**
    *   Redirects to the new session's detail page: `/dashboard/session/:id`.
*   **Error Response:**
    *   Redirects to `/dashboard` with a flash error message if `sessionName` is empty.
    *   **Status:** `500 Internal Server Error` on database failure.

---

### 3. View Session Details

Displays the details and statistics for a single session.

*   **Endpoint:** `GET /dashboard/session/:id`
*   **Method:** `GET`
*   **Description:** Fetches a specific session and calculates its aggregate statistics (total deaths, total rage, average rage, and most common phrase). It verifies that the session belongs to the authenticated user.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the session to view.
*   **Success Response:**
    *   **Status:** `200 OK`
    *   **Action:** Renders the `session.ejs` view with `user`, `session`, and `stats` objects.
*   **Error Response:**
    *   **Status:** `403 Forbidden` if the user does not own the session.
    *   **Status:** `500 Internal Server Error` on database failure.

---

### 4. Add Rage Log to Session

Adds a new rage event to a specific session.

*   **Endpoint:** `POST /dashboard/session/:id/rage`
*   **Method:** `POST`
*   **Description:** Records a new rage log entry within a specific session. In a single transaction, it adds the log, updates the user's global `total_rage`, and increments their global `total_deaths`.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the session to add the log to.
*   **Request Body:**
    *   `rageLevel` (integer, required): A number between 1 and 10.
    *   `ragePhrase` (string, required): The phrase associated with the rage event.
*   **Success Response:**
    *   Redirects to the session detail page: `/dashboard/session/:id?updated=true`.
*   **Error Response:**
    *   **Status:** `400 Bad Request` if validation fails.
    *   **Status:** `403 Forbidden` if the user does not own the session.
    *   **Status:** `500 Internal Server Error` on database failure.

---

### 5. Rename Session

Updates the name of an existing session.

*   **Endpoint:** `POST /dashboard/session/:id/rename`
*   **Method:** `POST`
*   **Description:** Changes the name of a session after verifying the user owns it.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the session to rename.
*   **Request Body:**
    *   `newName` (string, required): The new name for the session.
*   **Success Response:**
    *   Redirects to `/dashboard/session/:id` with a success flash message.
*   **Error Response:**
    *   Redirects to `/dashboard/session/:id` with an error flash message if:
        *   The `newName` is empty.
        *   The user does not have permission to rename the session.
        *   A server error occurs.

---

### 6. Delete Session

Deletes a session and all of its associated data.

*   **Endpoint:** `POST /dashboard/session/:id/delete`
*   **Method:** `POST`
*   **Description:** Permanently deletes a session and all of its associated `rage_logs`. This action is performed in a transaction. It first calculates the total rage and deaths from the session being deleted, then deletes the session (which cascades to the logs), and finally subtracts the calculated totals from the user's global stats to keep them in sync.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the session to delete.
*   **Success Response:**
    *   Redirects to `/dashboard` with a success flash message.
*   **Error Response:**
    *   Redirects to `/dashboard` with an error flash message if:
        *   The user does not have permission to delete the session.
        *   A server error occurs.