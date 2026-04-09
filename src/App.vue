<template>
  <div id="app">
    <!-- Input box: for entering GitHub username -->
    <input v-model="username" placeholder="Enter GitHub username" />

    <!-- Button: Fetch user data -->
    <button @click="fetchGitHubUser">Fetch Profile</button>

    <!-- Displaying user profile picture or error -->
    <div v-if="profilePicture">
      <img :src="profilePicture" alt="GitHub User Avatar" />
    </div>
    <p v-if="errorMessage">{{ errorMessage }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      username: '', // Stores the GitHub username entered by the user
      profilePicture: '', // URL for the user’s avatar, fetched from the API
      errorMessage: '', // Stores error messages (e.g., User not found)
    }
  },
  methods: {
    async fetchGitHubUser() {
      // Clear previous error and profile data
      this.errorMessage = ''
      this.profilePicture = ''

      try {
        // Fetch data from the GitHub API
        const response = await fetch(`https://api.github.com/users/${this.username}`)
        if (!response.ok) {
          throw new Error('User not found') // Handle API errors (e.g., 404 User not found)
        }
        const data = await response.json() // Parse the fetched data
        this.profilePicture = data.avatar_url // Set profile picture URL to display it
      } catch (error) {
        this.errorMessage = 'User not found' // Display error message when something goes wrong
      }
    },
  },
}
</script>

<style>
/* Center the app and style elements */
#app {
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column; /* Stack input, button, and results vertically */
  height: 100vh;
  font-family: Consolas, monospace;
}

input {
  padding: 10px;
  margin-bottom: 10px;
  border: 1px solid #ccc;
  border-radius: 5px;
}

button {
  padding: 10px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}

img {
  margin-top: 20px;
  width: 150px;
  height: 150px;
  border-radius: 50%; /* Make the image circular */
}

p {
  margin-top: 20px;
  font-size: 1.2rem;
  color: red; /* Highlight error messages */
}
</style>
