# 🎯 Bored-Work

Bored-Work is a simple web application that helps users find interesting activities to do when they're bored. Users can discover random activities or filter suggestions based on activity type and number of participants.

## ✨ Features

- Get a random activity suggestion when visiting the homepage.
- Filter activities by category.
- Choose the number of participants.
- Display a randomly selected activity matching the selected criteria.
- Show an error message when no matching activities are available.

## 🛠️ Technologies Used

- **Node.js** – JavaScript runtime environment.
- **Express.js** – Backend web framework.
- **Axios** – Making HTTP requests to external APIs.
- **EJS** – Dynamic HTML templating.
- **HTML & CSS** – Frontend structure and styling.
- **Bored API** – Fetching activity suggestions.

## 📂 Project Structure

```text
5.3 Axios/
│
├── public/
│   └── styles/
│       └── main.css
│
├── views/
│   └── index.ejs
│
├── index.js
├── package.json
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Kaif126/Bored-Work.git
```

### 2. Navigate to the project directory

```bash
cd Bored-Work
```

### 3. Install dependencies

```bash
npm install
```

### 4. Start the server

```bash
node index.js
```

### 5. Open in your browser

Visit:

```text
http://localhost:3000
```

## 🔄 How It Works

1. When users visit the homepage, the application fetches a random activity using the Bored API.
2. Users can select an activity category and the number of participants.
3. The application sends these selections to the backend through a POST request.
4. Axios makes an API request with the selected filters.
5. A random activity from the matching results is displayed using EJS.

## 📚 What I Learned

- Making API requests using Axios.
- Working with external REST APIs.
- Handling GET and POST routes in Express.js.
- Understanding query parameters.
- Processing JSON responses.
- Rendering dynamic data using EJS.
- Handling API errors using try-catch.

---

**Developed by Mohd Kaif**

[GitHub Repository](https://github.com/Kaif126/Bored-Work)
