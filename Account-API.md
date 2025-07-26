 # Account API Documentation
 
 This document outlines the API endpoints available for user account management.
 
 ## Authentication
 
 All account routes are protected and require the user to be authenticated. Access is controlled by the `isAuthenticated` middleware.
 
 ---
 
 ## Endpoints
 
 ### 1. Show Account Page
 
 Fetches all necessary data and renders the main user account page.
 
 *   **Endpoint:** `GET /account`
 *   **Method:** `GET`
 *   **Description:** Retrieves the user's lifetime statistics, any available invite codes they have generated, and determines if they are eligible to generate a new invite code.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Action:** Renders the `account.ejs` view with the following objects:
         *   `stats`: An object containing `total_rage`, `total_deaths`, `averageRage`, and `mostCommonPhrase`.
         *   `inviteCodes`: An array of unused invite codes created by the user.
         *   `canGenerateCode`: A boolean indicating if the user can generate a new code.
 *   **Error Response:**
     *   Forwards any database errors to the Express error handler.

---
 
 ### 2. Generate Invite Code
 
 Generates a new invite code for the authenticated user.
 
 *   **Endpoint:** `POST /account/generate-invite`
 *   **Method:** `POST`
 *   **Description:** Creates a new unique invite code. Standard users are limited to one code generation per calendar month. Administrators (`permission_level: 5`) have no restrictions.
 *   **Request Body:** None.
 *   **Success Response:**
     *   Redirects to `/account` with a success flash message: `New invite code generated successfully!`
 *   **Error Response:**
     *   Redirects to `/account` with an error flash message if the user has already generated a code this month.
     *   Forwards any database errors to the Express error handler.

 ---
 
 ### 3. Get Rage Progression Analytics
 
 Provides data for the rage progression chart.
 
 *   **Endpoint:** `GET /account/analytics/rage-progression`
 *   **Method:** `GET`
 *   **Description:** Fetches aggregated data showing the user's average rage level per death number within a session, limited to the first 50 deaths. This is designed to be called via an AJAX request from the account page.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Content-Type:** `application/json`
     *   **Body:** An array of objects, where each object represents a point on the chart.
         