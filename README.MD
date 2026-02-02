<div align="center">

# 🔐 REGISTRA-LARAVEL

### User Registration System Built with Laravel

![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4?style=flat-square&logo=php&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-3.x-07405E?style=flat-square&logo=sqlite&logoColor=white)

**Cairo University | Faculty of Computers & Artificial Intelligence**

---

</div>

## 📖 Overview

Registra-Laravel is a user registration system built with the Laravel framework. This project was developed as part of the Web Development course at the Faculty of Computers and Artificial Intelligence, Cairo University, demonstrating practical implementation of modern web development concepts.

---

## ✨ Features

- User Registration with validation
- Secure password management (hashing)
- Form validation (client & server-side)
- Responsive design
- User management
- Session handling
- SQLite database integration

---

## 🛠️ Technologies Used

### Backend
- **Laravel** - PHP web framework
- **PHP 8.1+** - Server-side language
- **SQLite** - Database
- **Composer** - Dependency management

### Frontend
- **HTML5** - Structure
- **CSS3** - Styling
- **JavaScript** - Interactivity
- **Blade** - Laravel templating engine

### Tools
- **Git** - Version control
- **Node.js & NPM** - Asset compilation

---

## 🏗️ Project Structure

```
Registra-Laravel/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/          # Request handlers
│   │   ├── Middleware/           # Request filters
│   │   └── Requests/             # Form validation
│   └── Models/                   # Database models
│
├── database/
│   ├── migrations/               # Database schema
│   └── seeders/                  # Test data
│
├── resources/
│   ├── views/                    # Blade templates
│   ├── css/                      # Stylesheets
│   └── js/                       # JavaScript files
│
├── routes/                       # Application routes
├── public/                       # Public assets
└── config/                       # Configuration files
```

---

## 📋 Prerequisites

- PHP >= 8.1
- Composer
- Node.js & NPM
- SQLite3

---

## 🚀 Installation

**1. Clone the repository**
```bash
git clone https://github.com/YassenAlk/Registra-Laravel.git
cd Registra-Laravel
```

**2. Install PHP dependencies**
```bash
composer install
```

**3. Install Node dependencies**
```bash
npm install
```

**4. Configure environment**
```bash
cp .env.example .env
php artisan key:generate
```

**5. Set up database**
```bash
# Create SQLite database file
touch database/database.sqlite

# Run migrations
php artisan migrate
```

**6. Start development server**
```bash
php artisan serve
```

**7. Access the application**
```
http://localhost:8000
```

---

## 🎓 Academic Context

This project was developed as part of the **Web Development course** at:
- **Institution:** Cairo University
- **Faculty:** Computers & Artificial Intelligence
- **Purpose:** Educational/Course Project

---

## 💻 Key Implementation

### Registration Flow
1. User submits registration form
2. Form validation (client-side and server-side)
3. Password hashing using bcrypt
4. Store user in SQLite database
5. Session creation and user login
6. Redirect to dashboard

### Security Features
- Password hashing with bcrypt
- CSRF protection (Laravel built-in)
- SQL injection prevention (Eloquent ORM)
- Form validation
- Session management

---

## 📚 Resources

- [Laravel Documentation](https://laravel.com/docs)
- [PHP Documentation](https://www.php.net/docs.php)
- [SQLite Documentation](https://www.sqlite.org/docs.html)

---

## 🤝 Contributing

This is an academic project. Suggestions and improvements are welcome:

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

---

## 📝 License

This project is created for educational purposes as part of the Web Development course at Cairo University.

---

## 👤 Author

**Malak Gamil**

GitHub: [@MalakGamil](https://github.com/MalakGamil)

---

## 🙏 Acknowledgments

- Laravel framework team
- Cairo University faculty
- Course instructors

---

<div align="center">

**Built with Laravel & PHP**

Cairo University | FCAI

</div>
