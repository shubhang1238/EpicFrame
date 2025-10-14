# 🎬 EpicFrame — Full Stack Movie Ticket Booking Application (MERN Stack)

EpicFrame is a **full-featured Movie Ticket Booking Platform** built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.  
It delivers a **real-time, secure, and interactive experience** for users to browse movies, view showtimes, book tickets, and complete payments seamlessly.

---

## 🚀 Key Features

### 🎟️ Movie & Ticket Management
- Browse **latest, trending, and upcoming movies** with detailed information (ratings, trailers, cast, and genres)
- **Search, filter, and sort** movies dynamically
- **Book tickets** in real time with live seat selection and show availability
- **E-tickets & booking confirmation emails** sent automatically via Brevo

### 🧑‍💻 Authentication & Authorization
- Secure **User Authentication using Clerk** (Email, Google Sign-In, etc.)
- Role-based access: **User / Admin**
- Admin dashboard for managing movies, shows, and user roles

### 💳 Payments & Transactions
- Integrated **Stripe Payment Gateway** for secure and instant payments
- **Transaction tracking & booking history** for users
- Automated **refund and cancellation flow**

### ⚡ Real-Time Updates
- **Live booking status and seat updates** using Inngest event triggers
- Dynamic content refresh without page reload

### 🗂️ Admin Dashboard
- Manage movies, theatres, shows, and schedules
- Real-time analytics (total bookings, revenue, active users)
- Role assignment: easily set `"role":"admin"` in Clerk private metadata

### 🖥️ Responsive Frontend
- Built with **React + Vite** for lightning-fast performance
- Fully **responsive and mobile-friendly** UI using modern CSS and React components
- Clean, minimal, and cinematic UI design

### 🧰 Additional Highlights
- 🎞️ Integrated **TMDB API** for fetching movie data and posters
- 📧 **Brevo Email Integration** for notifications and receipts
- ⚙️ **Environment-based configuration** (development & production modes)
- 🔒 Secure API endpoints with JWT & middleware protection
- 🧾 **Logging & Error Handling** with clean, scalable structure
- 🌐 **Cross-Origin Setup (CORS)** for client-server interaction

---

## 🧠 Tech Stack

**Frontend:** React.js, Vite, HTML, CSS, JavaScript, Clerk, Axios  
**Backend:** Node.js, Express.js, MongoDB, Inngest, Stripe, Brevo  
**Database:** MongoDB (Local)  
**Tools & Utilities:** Git, GitHub, VS Code, Postman, npm, dotenv  

---

## 🛠️ How to Setup & Run Locally

### ⚙️ Prerequisites
- Install [Node.js](https://nodejs.org/en/download/)
- Ensure MongoDB is running locally (`mongodb://localhost:27017/epicframe`)

---

### 🧩 Clone and Run Project

#### 1️⃣ Clone Repository
```bash
git clone https://github.com/shubhang1238/EpicFrame.git
cd EpicFrame
