# Plan for GitHub Profile Fetcher

This document explains the steps involved in building and running the GitHub Profile Fetcher application.

## How It Works (Step-by-Step Process)

### 1. User Input

- The user starts by typing a GitHub username into the input box provided by the app.
- Example: Enter "octocat" (a sample GitHub username).

### 2. Button Click

- The user clicks the "Fetch Profile" button.
- This triggers the app to communicate with the GitHub API.

### 3. API Call

- The app sends a request to the GitHub API at the following endpoint:
  ```
  https://api.github.com/users/{username}
  ```
- Example: If the username is "octocat," the full request URL is:
  ```
  https://api.github.com/users/octocat
  ```

### 4. Process Response

- The app processes the response depending on the result:
  - **If user exists:** Extract the profile picture URL (`avatar_url`) and display it.
  - **If user does not exist:** Show the error message: "User not found."

### 5. Dynamic Output

- The app dynamically updates the output:
  - If successful, the profile picture is displayed.
  - If unsuccessful, an error message informs the user.

---

## Additional Notes

- An input box allows the user to type the GitHub username.
- A button triggers a network call to fetch the profile data.
- Error handling is included to manage cases when the user doesn't exist.
- The app updates in real-time without needing to reload the page.
