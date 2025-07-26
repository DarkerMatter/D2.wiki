 # Leaderboard API Documentation
 
 This document outlines the API endpoint for the public leaderboards.
 
 ## Authentication
 
 This endpoint is public and does not require user authentication.
 
 ---
 
 ## Endpoints
 
 ### 1. Show Leaderboards
 
 Fetches and displays the top users ranked by total rage and total deaths.
 
 *   **Endpoint:** `GET /leaderboard`
 *   **Method:** `GET`
 *   **Description:** Retrieves leaderboard data from the `leaderboardService`. The service itself handles server-side caching of the data. This endpoint explicitly sets response headers to prevent any client-side or proxy caching, ensuring users always receive the most up-to-date data from the server's cache.
 *   **Request:** None.
 *   **Success Response:**
     *   **Status:** `200 OK`
     *   **Headers:**
         *   `Cache-Control: no-cache, no-store, must-revalidate`
         *   `Pragma: no-cache`
         *   `Expires: 0`
     *   **Action:** Renders the `leaderboard.ejs` view with the following data:
         *   `rageLeaders`: An array of user objects, sorted by `total_rage` in descending order.
         *   `deathLeaders`: An array of user objects, sorted by `total_deaths` in descending order.
     *   **Example Data Structure for `rageLeaders` / `deathLeaders`:**