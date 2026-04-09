# GitHub Scout

## Project Overview
This is a simple Vue 3 app where users can type a GitHub username, click a button, and see the user's profile picture.  
If the user does not exist, the app shows "User not found".
---

## What I Learned

I learned how to:
- Connect a button to an action
- Send a request to an API (GitHub)
- Display data on a webpage
- Handle errors when data is not found

---

## Questions I asked the AI

### Question: explain how does border and padding work

### Answer: 
	Imagine a Picture Frame for a Photo 
        Think of an element on a webpage like a photo framed on a wall. The different parts of the frame represent the content, padding, border, and margin.

### Question: why after pressing submit, the text after "hello, " follows my input, It should freeze on last output and change when submit is pressed

### Answer: 
	The AI answers directly with:
	The current behavior occurs because the text displayed dynamically updates with the input field whenever the user types. 
	And explains that because The v-model directive in Vue automatically links the name variable to the input field.
  	This means every time you type, the name variable updates instantly.

### Question: explain what is await and throw new

### Answer: 
	What is await?
	- Analogy:
  	Imagine you’re ordering a pizza 🛵. You don’t want to sit and stare at the door the whole time while you’re waiting. Instead, you can do other things (watch TV, 	do your homework, etc.) until the pizza arrives.
  	- await is like saying, "Hold on! Wait for the pizza to arrive before moving to the next step."
  	- While waiting, you let the program do other things in the background.
	
	What is throw new?
	- Analogy:
  	Imagine you’re solving a math problem for your teacher. If something goes terribly wrong (like losing your pencil), you raise your hand, yell "Problem!", and 	tell the teacher to handle it. The teacher stops what they are doing to help.
  	- throw new is like throwing up a flag or signaling, "Something bad happened, and we can’t continue. Let’s alert someone to deal with it."