# Smart Park System

A Smart Parking Management System developed as a Graduation Project using Flutter, Laravel, and MySQL.

## About The Project

Smart Park System is a software solution designed to support smart parking management through a mobile application and a backend API.

The project consists of two main components:

- **Mobile Application:** Developed using Flutter.
- **Backend:** Developed using Laravel and connected to a MySQL database.

## Technologies Used

| Technology | Purpose |
|---|---|
| Flutter | Mobile Application |
| Dart | Mobile Development |
| Laravel | Backend Development |
| PHP | Backend Programming |
| MySQL | Database Management |
| REST API | Communication between Mobile App and Backend |

## Project Structure

```text
Smart-Park-System/
│
├── smart_park/
│   └── Flutter Mobile Application
│
├── smart-park-backend/
│   └── Laravel Backend
│
└── README.md
```

## Main Components

### Mobile Application
- Built with Flutter.
- Provides the mobile application interface.
- Communicates with the backend through APIs.

### Backend
- Built with Laravel.
- Handles backend operations and API requests.
- Uses MySQL for database management.

## Installation

### Backend Setup

1. Navigate to the backend directory.
2. Install dependencies:

```bash
composer install
```

3. Configure your `.env` file using `.env.example`.
4. Generate the application key:

```bash
php artisan key:generate
```

5. Configure your database connection.
6. Run database migrations:

```bash
php artisan migrate
```

7. Start the Laravel server:

```bash
php artisan serve
```

### Flutter Setup

1. Navigate to the Flutter directory.
2. Install dependencies:

```bash
flutter pub get
```

3. Run the application:

```bash
flutter run
```

## Project Purpose

This project was developed to apply practical software engineering concepts, mobile application development, backend development, API integration, and database management.

## Developer

**Hashem Ahmad Megdadi**

Software Engineering Graduate

GitHub: [@3Meg](https://github.com/3Meg)

---

*Graduation Project – Smart Park System*
