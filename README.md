# 📚 Prep Buddy — AI-Powered Placement Preparation Platform

Prep Buddy is a full-stack web application designed to help engineering students prepare for technical placements through structured learning, AI assistance, and progress tracking. The platform enables users to study Data Structures & Algorithms (DSA), Core Computer Science subjects, and Aptitude while maintaining daily consistency through streaks and completion analytics. Once users achieve 60% overall preparation, they unlock real-time job listings to begin applying for opportunities.

---

## ✨ Key Features

* 📈 Track progress across **DSA, Core CS Subjects, and Aptitude**
* 🔥 Maintain a **daily study streak** to build consistency
* 🤖 AI-powered study assistant using **Groq (Llama 3.1)** for interview preparation, DSA doubts, aptitude questions, and concept explanations
* 💼 Unlock **real job opportunities** through the **JSearch API** after reaching **60% overall completion**
* 📚 Access curated PDF study resources for every topic
* 🔖 Bookmark topics for revision and revisit them later
* ✅ Prevent false progress by ensuring study resources are opened before marking topics as completed
* 🔐 Secure user authentication using **JWT** and **bcryptjs**
* 📱 Fully responsive interface optimized for desktop and mobile devices

---

## 🛠️ Tech Stack

| Category       | Technologies                                |
| -------------- | ------------------------------------------- |
| Frontend       | React 19, Tailwind CSS, Framer Motion, Vite |
| Backend        | Node.js, Express.js                         |
| Database       | MongoDB Atlas, Mongoose                     |
| Authentication | JWT, bcryptjs                               |
| AI Integration | Groq API (Llama 3.1)                        |
| Job Listings   | JSearch API (RapidAPI)                      |

---

## 🚀 Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/your-username/prep-buddy.git
cd prep-buddy
```

### Install Dependencies

Frontend

```bash
npm install
```

Backend

```bash
cd backend
npm install
```

### Configure Environment Variables

Create a `.env` file in both the frontend and backend directories.

Frontend

```env
VITE_API_URL=http://localhost:3000
```

Backend

```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
FRONTEND_URL=http://localhost:5173
GROQ_API_KEY=your_groq_api_key
RAPIDAPI_KEY=your_rapidapi_key
```

### Run the Application

Backend

```bash
cd backend
node server.js
```

Frontend

```bash
npm run dev
```

Open **http://localhost:5173** in your browser.

---

## 📂 Project Structure

```text
prep-buddy/
├── src/
│   ├── components/
│   ├── context/
│   ├── data/
│   ├── lib/
│   └── pages/
│
├── backend/
│   ├── server.js
│   ├── catalogSeedData.js
│   └── .env.example
│
├── .env.example
└── README.md
```

---

## 🎯 Project Highlights

* AI-powered personalized placement preparation
* Gamified learning through progress tracking and streaks
* Personalized study recommendations and revision reminders
* Secure authentication with cloud-based data storage
* Real-time job recommendations based on preparation progress
* Clean, modern, and responsive user interface

---

## 🔮 Future Enhancements

* AI-generated mock interviews
* Company-wise preparation roadmaps
* Coding contest integration
* Resume review and ATS scoring
* Placement analytics dashboard
* Email and notification reminders

---
# 📚 Prep Buddy — AI-Powered Placement Preparation Platform

A full-stack placement preparation platform that helps engineering students track progress, prepare for interviews, and unlock job opportunities.

### 🔗 Live Demo
👉 **https://prep-buddy-5kth.vercel.app**

### 📹 Demo

<p align="center">
  <img src="assets/prep-buddy-demo.gif" alt="Prep Buddy Demo" width="900">
</p>

## 👨‍💻 Author

**Rishu Kundu**
<br>
B.Tech – Computer Science Engineering

📧 Email: rishukundu5678@gmail.com

🔗 LinkedIn: www.linkedin.com/in/rishukundu

💻 GitHub: https://github.com/rishukundu5678-art


If you found this project useful, consider giving it a ⭐ on GitHub!
