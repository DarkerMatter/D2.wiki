 # Application API Documentation
 
 This document outlines the core application API endpoints for user-facing features like the dashboard and settings.
 
 ## Authentication
 
 All routes documented here are protected and require the user to be authenticated. Access is controlled by the `isAuthenticated` middleware.
 
 ---
 
 ## Endpoints
 
 ### 1. Show Dashboard
 
 Fetches and displays the main user dashboard with their key statistics.
 
 *   **Endpoint:** `GET /dashboard`
 *   **Method:** `GET`
 *   **Description:** Retrieves the user's total rage count, average rage level, and most frequently used rage phrase to render the main application page.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Action:** Renders the `index.ejs` view with `totalRage`, `averageRage`, and `mostCommonPhrase` variables.
 *   **Error Response:**
     *   **Status:** `500 Internal Server Error`
     *   **Body:** A plain text response: `Server error.`

 ---
 
 ### 2. Submit Rage
 
 Submits a new rage event for the authenticated user.
 
 *   **Endpoint:** `POST /rage`
 *   **Method:** `POST`
 *   **Description:** Records a new rage log entry and updates the user's `total_rage` counter. This is performed within a database transaction.
 *   **Request Body:**
     *   `rageLevel` (integer, required): A number between 1 and 10.
     *   `ragePhrase` (string, required): The phrase associated with the rage event.
 *   **Success Response:**
     *   Redirects to `/dashboard?updated=true`.
 *   **Error Response:**
     *   **Status:** `400 Bad Request` with message `Invalid rage level or phrase.` if validation fails.
     *   **Status:** `500 Internal Server Error` with message `Server error while submitting rage.` if a database error occurs.
 
 ---
 
 ### 3. Show Settings Page
 
 Renders the user settings page.
 
 *   **Endpoint:** `GET /settings`
 *   **Method:** `GET`
 *   **Description:** Displays the settings page. This endpoint also reads `success` and `error` query parameters to display feedback messages from other setting actions.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Action:** Renders the `settings.ejs` view.

---
 
 ### 4. Change Password (Settings)
 
 Updates the authenticated user's password from the settings page.
 
 *   **Endpoint:** `POST /settings/change-password`
 *   **Method:** `POST`
 *   **Description:** Allows a user to change their account password after verifying their current one.
 *   **Request Body:**
     *   `currentPassword` (string, required): The user's existing password.
     *   `newPassword` (string, required): The desired new password (min 8 characters).
 *   **Success Response:**
     *   Redirects to `/settings?success=Password changed successfully.`
 *   **Error Response:**
     *   Redirects to `/settings` with an appropriate `error` query parameter, for example:
         *   `/settings?error=All fields are required.`
         *   `/settings?error=New password must be at least 8 characters long.`
         *   `/settings?error=Incorrect current password.`
         *   `/settings?error=A server error occurred.`
 
 ---
 
 ### 5. Delete Rage History
 
 Deletes all rage log data for the authenticated user.
 
 *   **Endpoint:** `POST /settings/delete-history`
 *   **Method:** `POST`
 *   **Description:** Permanently deletes all of the user's `rage_logs` and resets their `total_rage` counter to zero. This action is performed within a database transaction.
 *   **Request Body:** None.
 *   **Success Response:**
     *   Redirects to `/settings?success=Your rage history has been deleted.`
 *   **Error Response:**
     *   Redirects to `/settings?error=A server error occurred while deleting your history.`