<p align="center">
  <h1 align="center">🌏 Tourism Victoria Web Application</h1>
  <p align="center">
    Dynamic tourism website built with PHP & MySQL
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-Backend-blue?logo=php">
  <img src="https://img.shields.io/badge/MySQL-Database-orange?logo=mysql">
  <img src="https://img.shields.io/badge/HTML5-Markup-red?logo=html5">
  <img src="https://img.shields.io/badge/CSS3-Styling-blue?logo=css3">
  <img src="https://img.shields.io/badge/Status-Student%20Project-success">
</p>

---

## 📖 Overview

This dynamic tourism website allows users to explore popular destinations in **Victoria, Australia**.

The application demonstrates PHP & MySQL integration with full CRUD functionality and search features.

---

## 🚀 Features

✔ Browse tourism destinations  
✔ View detailed location information  
✔ Search destinations  
✔ Add new tourism locations  
✔ Update existing records  
✔ Delete entries  
✔ Image support for locations  
✔ Reusable layout components  

---

## 🛠️ Technologies Used

- **Backend:** PHP  
- **Database:** MySQL  
- **Frontend:** HTML5, CSS3  
- **Server:** Apache (XAMPP/WAMP recommended)

---

## 📁 Project Structure

```
webDesign/
│
├── config.php
├── db_class.php
├── display_all.php
├── details.php
├── search.php
│
├── insert_form.php
├── insert.php
├── update_form.php
├── update.php
├── delete.php
├── delete_confirm.php
│
├── includes/
│   ├── head.php
│   ├── nav.php
│   └── footer.php
│
├── css/style.css
├── data_tourism/images/
└── sql backup/tourismvictoria.sql
```

---

## ⚙️ Setup & Installation

### 1️⃣ Install Local Server

Install one of:

- XAMPP  
- WAMP  
- MAMP  

---

### 2️⃣ Move Project Folder

Copy project into:

```
htdocs/     (XAMPP)
www/        (WAMP)
```

---

### 3️⃣ Create Database

1. Open **phpMyAdmin**
2. Create database:

```
tourismvictoria
```

3. Import:

```
sql backup/tourismvictoria.sql
```

---

### 4️⃣ Configure Database Connection

Open `config.php` and update:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "tourismvictoria";
```

---

## ▶️ Run the Application

Open your browser:

```bash
http://localhost/webDesign-master/display_all.php
```

If you renamed the folder:

```bash
http://localhost/your-folder-name/display_all.php
```

---

## 🔎 Main Functionalities

- Display all tourism destinations  
- View detailed location pages  
- Search for destinations  
- Add new locations  
- Edit existing entries  
- Delete records  

---

## 🎯 Purpose of the Project

This project was developed to:

- demonstrate PHP & MySQL integration  
- practice CRUD operations  
- build dynamic web applications  
- manage structured tourism data  
- develop reusable UI components  

---

## 🚧 Future Improvements

- Improve UI & responsiveness  
- Add user authentication  
- Enhance security (prepared statements & validation)  
- Add pagination & filters  
- Deploy online  

---

## 👨‍💻 Author

**Thinh Chi Do**  
🔗 https://github.com/thinhChiDo1007

---

## ⭐ Support

If you find this project useful, consider giving it a ⭐

