# PermaList-Project
The PermaList project is a full-stack web application where users can maintain a permanent list of tasks or notes. Unlike a temporary to-do list, this app stores all data in a database so it persists even after restarting or refreshing the app.

🔹 Features

Add new items to the list.
Delete items once completed.
Data is stored permanently in a database.
Each user can maintain their own personalized list .
Clean and simple UI (HTML, CSS, EJS).

🔹 Tech Stack

Frontend: HTML, CSS, JavaScript (EJS templates )
Backend: Node.js with Express
Database: PostgreSQL(for permanent storage)
Optional: Sessions or authentication for multiple users

🔹 Workflow

Homepage → Displays current list items.
Add Item → Submits through a form to the backend and inserts into the DB.
Delete Item → Removes entry from DB.
Persistent Storage → On refresh, app loads data from DB.