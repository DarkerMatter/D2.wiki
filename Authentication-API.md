# Authentication API Documentation
 
 This document outlines the API endpoints for user authentication, including registration, login, and logout.
 
 ---
 
 ## Endpoints
 
 ### 1. Show Registration Page
 
 *   **Endpoint:** `GET /register`
 *   **Method:** `GET`
 *   **Description:** Renders the user registration page.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Action:** Renders the `register.ejs` view.

---
 
 ### 2. Register New User
 
 Creates a new user account using a valid invite code.
 
 *   **Endpoint:** `POST /register`
 *   **Method:** `POST`
 *   **Description:** Validates an invite code, checks for username availability, creates a new user, and marks the invite code as used. This entire process is wrapped in a database transaction to ensure data integrity. Upon successful registration, the user is automatically logged in.
 *   **Request Body:**
     *   `username` (string, required): The desired username for the new account.
     *   `password` (string, required): The password for the new account (min 8 characters).
     *   `invite_code` (string, required): A valid, unused invite code.
 *   **Success Response:**
     *   Creates a new session for the user.
     *   Redirects to `/dashboard` with a success flash message: `Welcome! Your account has been created.`
 *   **Error Response:**
     *   Redirects to `/register` with an error flash message if:
         *   Any required fields are missing.
         *   The password is less than 8 characters.
         *   The invite code is invalid or has already been used.
         *   The username is already taken.
     *   Forwards any other database errors to the Express error handler.
 
 ---
 
 ### 3. Show Login Page
 
 *   **Endpoint:** `GET /login`
 *   **Method:** `GET`
 *   **Description:** Renders the user login page.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Action:** Renders the `login.ejs` view.

 ---
 
 ### 4. Log In User
 
 Authenticates a user and creates a session.
 
 *   **Endpoint:** `POST /login`
 *   **Method:** `POST`
 *   **Description:** Verifies a user's credentials. If successful, it creates a session cookie to authenticate subsequent requests.
 *   **Request Body:**
     *   `username` (string, required): The user's username.
     *   `password` (string, required): The user's password.
 *   **Success Response:**
     *   Creates a new session for the user.
     *   Redirects to `/dashboard`.
 *   **Error Response:**
     *   Redirects to `/login` with an error flash message if:
         *   The username/password combination is incorrect.
         *   The account has been suspended (`permission_level: 0`).
     *   Forwards any other database errors to the Express error handler.
 
 ---
 
 ### 5. Log Out User
 
 *   **Endpoint:** `GET /logout`
 *   **Method:** `GET`
 *   **Description:** Destroys the user's current session and clears their session cookie.
 *   **Request:** None.
 *   **Success Response:**
     *   Redirects to the home page (`/`).
 *   **Error Response:**
     *   Forwards any session destruction errors to the Express error handler.