# Admin API Documentation

This document outlines the API endpoints available in the admin panel.

## Authentication

All admin routes are protected and require the user to be authenticated and have an administrator `permission_level`. Access is controlled by the `isAuthenticated` and `isAdmin` middleware. All responses for `POST` requests are redirects to the `/admin` page with a success or error flash message.

---

## Endpoints

### 1. Show Admin Panel

Fetches all necessary data and renders the main admin dashboard.

*   **Endpoint:** `GET /admin`
*   **Method:** `GET`
*   **Description:** Retrieves lists of users and invite codes, along with server metrics (CPU/RAM usage, database connections, uptime).
*   **Request:** None.
*   **Success Response:**
    *   **Status:** `200 OK`
    *   **Action:** Renders the `admin.ejs` view with `users`, `invites`, and `serverMetrics` objects.
*   **Error Response:**
    *   Forwards any database or system information errors to the Express error handler.

---

### 2. Create User

Creates a new user account.

*   **Endpoint:** `POST /admin/create-user`
*   **Method:** `POST`
*   **Description:** Creates a new user with a username, password, and permission level.
*   **Request Body:**
    *   `username` (string, required): The username for the new account.
    *   `password` (string, required): The password for the new account.
    *   `permission_level` (integer, required): The permission level for the user.
*   **Success Response:**
    *   Redirects to `/admin` with a success flash message: `User '<username>' created successfully.`
*   **Error Response:**
    *   Redirects to `/admin` with an error flash message if:
        *   Required fields are missing.
        *   A user with the same username already exists.
        *   A database error occurs.

---

### 3. Generate Invite Code

Generates a new invite code.

*   **Endpoint:** `POST /admin/generate-invite`
*   **Method:** `POST`
*   **Description:** Creates a new unique invite code and associates it with the creating admin.
*   **Request Body:** None.
*   **Success Response:**
    *   Redirects to `/admin` with a success flash message: `New invite code generated.`
*   **Error Response:**
    *   Redirects to `/admin` with an error flash message: `Failed to generate invite code.`

---

### 4. Delete Invite Code

Deletes a specific invite code.

*   **Endpoint:** `POST /admin/delete-invite/:id`
*   **Method:** `POST`
*   **Description:** Deletes an invite code by its ID.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the invite code to delete.
*   **Success Response:**
    *   Redirects to `/admin` with a success flash message: `Invite code has been deleted.`
*   **Error Response:**
    *   Redirects to `/admin` with an error flash message: `Failed to delete invite code.`

---

### 5. Purge Cache

Clears the server's application cache.

*   **Endpoint:** `POST /admin/purge-cache`
*   **Method:** `POST`
*   **Description:** Flushes all data from the application cache.
*   **Request Body:** None.
*   **Success Response:**
    *   Redirects to `/admin` with a success flash message: `Server cache has been successfully purged.`

---

### 6. Edit User Permissions

Updates a user's permission level.

*   **Endpoint:** `POST /admin/edit-user/:id`
*   **Method:** `POST`
*   **Description:** Updates the `permission_level` for a specific user. An admin cannot change their own permissions.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the user to edit.
*   **Request Body:**
    *   `permission_level` (integer, required): The new permission level. Valid values are `0`, `1`, `5`.
*   **Success Response:**
    *   Redirects to `/admin` with a success flash message: `User permissions updated.`
*   **Error Response:**
    *   Redirects to `/admin` with an error flash message if:
        *   The admin attempts to edit their own account.
        *   An invalid permission level is provided.
        *   A database error occurs.

---

### 7. Delete User

Deletes a user account.

*   **Endpoint:** `POST /admin/delete-user/:id`
*   **Method:** `POST`
*   **Description:** Permanently deletes a user from the database. An admin cannot delete their own account.
*   **URL Parameters:**
    *   `id` (integer, required): The ID of the user to delete.
*   **Success Response:**
    *   Redirects to `/admin` with a success flash message: `User has been deleted.`
*   **Error Response:**
    *   Redirects to `/admin` with an error flash message if:
        *   The admin attempts to delete their own account.
        *   A database error occurs.