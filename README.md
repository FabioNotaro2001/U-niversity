# 🏫 U‑niversity

**Live demo**: [https://u-niversity.ooguy.com](https://u-niversity.ooguy.com)

U‑niversity is a student‑led web application built in **PHP** and **Hack (HHVM)**, with **JavaScript** and **SCSS/CSS** for the frontend :contentReference[oaicite:1]{index=1}. It was developed as the final project for a Web Technologies course by Fabio Notaro and collaborators (Leo Giaco, Andrea Bedei) :contentReference[oaicite:2]{index=2}.

---

## 🧩 Features

- Responsive frontend using **SCSS → CSS** styling  
- Dynamic pages powered by **PHP / Hack**
- **JavaScript** for interactive UI elements
- MySQL database support for user authentication, course listings, etc.
- Development prototypes presented in `/mockup/` as design reference
- Static assets under `/img/`, and source for website pages in `/sito/`

---

## 📂 Project Structure

U‑niversity/
├── database/
│ └─ *.sql ← database schema & sample data
├── img/ ← images used in UI
├── mockup/ ← design mockups (wireframes/screenshots)
├── sito/ ← PHP/Hack source files (controllers/views)
├── .vscode/ ← repo or editor configuration files
├── RELAZIONE.pdf ← technical report submitted for the course
└── README.md ← this file
ℹ️ Directory contents derived from GitHub repo metadata :contentReference[oaicite:3]{index=3}.

---

## 🛠 Prerequisites

- PHP **7.x or later**, or **HHVM** (for Hack support)
- **MySQL** (or MariaDB) database
- **Node.js + npm** if you need to rebuild SCSS/JS assets
- Web server such as **Apache** or **Nginx** configured for PHP / Hack

---

## ⚡ Setup & Run Guide

1. **Clone the repository**  
   ```bash
   git clone https://github.com/FabioNotaro2001/U‑niversity.git
   cd U‑niversity

Import the database (adjust according to .sql file names in /database/)
mysql -u YOUR_DB_USER -p YOUR_DB_NAME < database/schema.sql

Configure the app
Copy or create a configuration file (e.g. sito/config.php or sito/db.conf.php) with your DB credentials:
<?php
define('DB_HOST', 'localhost');
define('DB_NAME', 'YOUR_DB_NAME');
define('DB_USER', 'YOUR_DB_USER');
define('DB_PASS', 'YOUR_DB_PASSWORD');

Place it in the /sito/ directory or wherever the app expects it.

Install node packages (optional, if SCSS/JS build required)
cd sito
npm install

cd sito
npm install

And to build assets:
npm run build

onfigure your web server

    Point the document root to the sito/ folder (e.g., "/path/to/U‑niversity/sito")

    Ensure .htaccess files are allowed (if using Apache)

    If using HHVM, configure it in place of PHP

Browse the site
Open your browser to http://localhost/ or the public demo URL above. You should see the home page, and can navigate through links, log in, etc.
Credentials (Sample or Admin)

Depending on the initial database import, the app might include pre‑loaded users. Typical credentials might be:
| Role        | Username   | Password    |
| ----------- | ---------- | ----------- |
| **Admin**   | `admin`    | `changeme`  |
| **Student** | `student1` | `password1` |

 Development Tips

    To modify styles, edit .scss files under /sito/assets/ and recompile to .css

    Modify PHP/Hack files in /sito/ to update routing, controllers, and views

    Use /mockup/ for design reference

📄 Project Report

The file RELAZIONE.pdf contains the technical documentation, design choices, and development reflections created for the course submission.
💡 Future Enhancements

    Improve password security with hashing algorithms

    Add automated tests for core functionality

    Support responsive assets via build tools (e.g. Webpack, Sass CLI)

    Internationalization and accessibility improvements

    User registration and course enrollment flows

📝 License

MIT License — feel free to reuse or adapt this project for learning or demo purposes.
🧠 Credits

    Primary Developer: Fabio Notaro (and co‑contributors Leo Giaco, Andrea Bedei)
    GitHub

    Final project for the Web Technologies course at university level

✅ Quick Start (at a glance)

    Clone repo

    Import DB

    Configure credentials

    Build assets (optional)

    Serve with PHP/HHVM

    Visit local web root
