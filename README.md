📌 Real-Time Character Counter – README

📖 Project Overview

This project demonstrates how to create a textarea with a real-time character counter using HTML, JavaScript, and Tailwind CSS.
As the user types a message, the application dynamically displays the number of characters typed and the remaining characters allowed.

This is a beginner-friendly project useful for forms, feedback boxes, comments, and messages.

⸻

🎯 Features
	•	Textarea with a maximum character limit (200 characters)
	•	Real-time character counter updates while typing
	•	Displays characters in the format typed / total (example: 150 / 200)
	•	Prevents further typing once the limit is reached
	•	Shows a warning message when the character limit is exceeded
	•	Clean and responsive UI using Tailwind CSS

⸻

🛠️ Technologies Used
	•	HTML – Structure of the page
	•	Tailwind CSS – Styling and layout
	•	JavaScript – Real-time character counting logic

⸻

⚙️ How It Works
	1.	The user types text into the textarea
	2.	A JavaScript input event listener tracks each keystroke
	3.	The total number of characters is calculated using .length
	4.	The counter updates instantly showing:

characters typed / maximum characters


	5.	If the user exceeds the limit:
	•	Extra characters are automatically removed
	•	A warning message is displayed

⸻

📂 Project Structure

/character-counter
│
├── index.html   # HTML structure with Tailwind CSS
├── script.js    # JavaScript logic for character counting
└── README.md    # Project documentation


⸻

🚀 How to Run the Project
	1.	Download or clone the repository
	2.	Open index.html in any modern web browser
	3.	Start typing in the textarea to see the real-time counter

No server or installation required ✅

⸻

✅ Use Cases
	•	Feedback forms
	•	Contact forms
	•	Comment sections
	•	Chat message boxes
	•	Learning JavaScript DOM events

⸻

📝 Conclusion

This project helps beginners understand DOM manipulation, event listeners, and real-time UI updates using JavaScript.
It is a simple yet powerful example commonly asked in lab exams and interviews.
