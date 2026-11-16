<div align="center">

<!-- Animated Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6366f1,100:a855f7&height=200&section=header&text=Personal%20Web%20Portfolio&fontSize=36&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" />

<!-- Dynamic Typing Animation -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=818cf8&center=true&vCenter=true&width=750&lines=Modern+%26+Responsive+Personal+Portfolio;Built+with+PHP%2C+MySQL%2C+%26+Bootstrap;Secure+CRUD+Operations+%26+Contact+Form" alt="Typing SVG" />
</a>

<br/><br/>

<!-- Tech Badges -->
[![PHP](https://img.shields.io/badge/PHP-Native-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Laragon](https://img.shields.io/badge/Laragon-Environment-00B4D8?style=for-the-badge&logo=laragon&logoColor=white)](https://laragon.org/)
[![License](https://img.shields.io/badge/License-MIT-success?style=for-the-badge)](#-license)

*A modern, sleek, and fully responsive personal portfolio website designed to showcase professional identity, technical skills, projects, and a secure visitor contact system.*

[✨ Features](#-features) • [🛠️ Tech Stack](#️-tech-stack) • [📁 Project Structure](#-project-structure) • [🚀 Installation](#-installation--local-setup) • [🔐 Security](#-security)

</div>

---

## ✨ Features & Highlights

| Module / Section | Description & Capabilities |
| :--- | :--- |
| 🏠 **Home / Landing** | Engaging introduction, personal branding, and quick call-to-action buttons. |
| 👤 **About Me** | Background information, career objectives, and professional profile overview. |
| 💻 **Skills Showcase** | Highlight of technical competencies, frameworks, tools, and technologies. |
| 📂 **Projects Portfolio** | Showcase of completed web works with descriptions and tech stacks used. |
| 📞 **Contact Form** | Interactive visitor message submission securely linked to the database. |
| 🎨 **Modern UI/UX** | Clean layout, smooth transitions, and polished typography. |
| 📱 **Fully Responsive** | Optimized fluid grid layout across desktops, tablets, and mobile devices. |

---

## 🛠️ Tech Stack

* **Backend:** PHP (Native / Procedural & OOP Database handling)
* **Database Management:** MySQL, HeidiSQL
* **Frontend:** HTML5, CSS3, JavaScript (ES6+)
* **UI Framework:** Bootstrap 5 (Responsive Layouts)
* **Local Server Environment:** Laragon / XAMPP

---

## 📁 Project Structure

```text
Portfolio/
│
├── 📄 index.php          # Landing page
├── 📄 about.php          # About profile page
├── 📄 projects.php       # Portfolio projects page
├── 📄 contact.php        # Contact form & submission handler
├── 📄 config.php         # Database connection setup (PDO)
├── 📄 style.css          # Custom styling & animations
├── 📄 script.js          # Interactive frontend functionality
│
├── 📂 assets/
│   ├── 📂 images/        # Profile pictures & project mockups
│   ├── 📂 icons/         # Social & tech vector icons
│   └── 📂 uploads/       # User-uploaded files or media
│
├── 📂 database/
│   └── 📄 portfolio.sql  # Database schema & initial dump
│
└── 📄 README.md          # Documentation

```

> [!NOTE]
> The exact directory layout may vary slightly depending on your branch version or local custom configurations.

---

## 🚀 Installation & Local Setup

### 1. Clone Repository

Clone the project repository using Git or download it as a ZIP file:

```bash
git clone [https://github.com/syifarizkaangeli/Portfolio-Basic-CRUD.git](https://github.com/syifarizkaangeli/Portfolio-Basic-CRUD.git)

```

Place the extracted project folder into your Laragon root directory:

```text
C:\laragon\www\Portfolio

```

### 2. Start Local Server

Open **Laragon** and click **Start All** (ensuring Apache and MySQL are running).

### 3. Create the Database

1. Open your browser and go to phpMyAdmin (`http://localhost/phpmyadmin`) or use **HeidiSQL**.
2. Create a new database named:
```text
portfolio

```


3. Import the provided SQL schema or execute the following SQL script:

```sql
CREATE TABLE IF NOT EXISTS kontak (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nama VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    pesan TEXT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

```

### 4. Run the Application

Open your browser and navigate to:

```text
http://localhost/Portfolio/

```

---

## 🗄️ Database Structure

Database Name: **`portfolio`**

Table Name: **`kontak`**

| Column Name | Data Type | Description |
| --- | --- | --- |
| `id` | `INT` (PK, AI) | Unique Message ID |
| `nama` | `VARCHAR(255)` | Sender Name |
| `email` | `VARCHAR(255)` | Sender Email Address |
| `pesan` | `TEXT` | Message Content / Body |
| `created_at` | `TIMESTAMP` | Submission Timestamp |

---

## 🔐 Security Best Practices

To protect user data and prevent common web vulnerabilities, this project incorporates:

* **PDO Prepared Statements:** Eliminates raw SQL injection risks during database queries.
* **Form Validation & Sanitization:** Ensures incoming input data is cleaned before processing.
* **Output Escaping:** Prevents Cross-Site Scripting (XSS) attacks when rendering data on the browser.

---

## 📱 Responsive Testing

The interface adapts smoothly across all screen sizes. You can test responsiveness easily:

1. Open the project in your browser.
2. Press `F12` or Right Click → **Inspect**.
3. Toggle Device Toolbar (`Ctrl + Shift + M`).
4. Select various devices (iPhone, iPad, Samsung Galaxy, Laptop).

---

## 📄 License

This project is created for educational, professional portfolio building, and web development practice purposes. Feel free to fork, modify, and adapt it to your own needs!

---
