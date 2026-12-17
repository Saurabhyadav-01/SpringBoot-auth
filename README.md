# 🔐 Full Stack Authentication App — React + Vite + Spring Boot

 **authentication system** built using **React (Vite)** on the frontend and **Spring Boot** on the backend.  
Supports **JWT-based authentication** with **username/password login**, as well as **Google** and **GitHub OAuth2 login**.


### 🖥️ Frontend

- React (Vite)
- Tailwind CSS
- Axios
- React Router DOM
- ShadCN UI (optional)

### ⚙️ Backend

- Spring Boot 3.x
- Spring Security 6.x
- Spring Data JPA (MySQL)
- OAuth2 Client (Google, GitHub)
- JWT Authentication
- Lombok + HikariCP

---

## Screenshots

### Home page

![Homepage](./screenshots/sc1.png)

### Login page

![Login Page](./screenshots/sc2.png)

### Login page with error

![Login Page](./screenshots/sc3.png)

### Register page

![Register Page](./screenshots/sc4.png)

### Dashboard

![Dashboard](./screenshots/sc5.png)

📍 Backend runs on **http://localhost:8081**

---

## 💻 Frontend Setup (React + Vite)


📍 Frontend runs on **http://localhost:5173**

---



1. **User Login (Email/Password):**

   
   - Returns JWT tokens (access + refresh).

2. **OAuth Login (Google / GitHub):**

  
3. **Token Refresh:**

   - When access token expires, refresh token is used silently to generate a new one.

4. **Logout:**
   - Cookies/tokens are cleared; session invalidated.


