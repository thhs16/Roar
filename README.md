
[![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)](https://laravel.com/)
[![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-181717?logo=github)](https://github.com/thhs16/Roar)

# Roar — English Speaking Consultation Platform

An educational web platform that connects English learners with speaking consultants through an online consultation service.

Roar provides a centralized platform where learners can explore consultation services, discover tutors, schedule appointments, and share feedback about their learning experiences.

---

## Overview

Learning to speak English confidently requires practice, guidance, and interaction with experienced speakers. However, finding suitable speaking consultants and organizing consultation sessions can be challenging.

**Roar** aims to simplify this process by providing an online platform for discovering English-speaking consultation services and managing interactions between learners and consultants.

The platform brings essential consultation-related features together in one place, creating a more accessible and organized learning experience.

## Features

### Authentication & Account Management
- User registration and login
- User logout
- Password recovery functionality
- Account authentication and session management

### Consultation Services
- Browse available consultation services
- Explore tutor and consultant profiles
- View service details
- Search and filter available services by category

### Appointment Management
- Schedule consultation appointments
- Manage consultation-related information
- Access appointment details

### User Feedback
- Submit ratings and comments
- Share feedback about consultation experiences

### Payment Support
- Upload payment screenshots for payment verification

---

## Tech Stack

| Category | Technology |
|---|---|
| Backend | PHP |
| Framework | Laravel 11 |
| Frontend | Blade Templates |
| Styling | Tailwind CSS |
| JavaScript | Alpine.js |
| Build Tool | Vite |
| Authentication | Laravel Breeze |
| Dependency Management | Composer, npm |

---


## Application Workflows

Roar provides separate workflows for learners and administrators to support consultation booking and platform management.

### 1. User Workflow

The user workflow illustrates how learners browse consultants, explore their profiles, select consultation services, submit booking details, attend consultations, and provide feedback.

```mermaid
flowchart TD
    A([Start]) --> B[Browse Consultants]
    B --> C[Explore Consultant Profiles]
    C --> D[Select Consultation Service]
    D --> E[Submit Booking Details]
    E --> F[Attend Consultation]
    F --> G[Submit Rating and Feedback]
    G --> H([End])

    style A fill:#d1fae5,stroke:#059669,color:#065f46
    style H fill:#d1fae5,stroke:#059669,color:#065f46
```

### 2. Admin Workflow

The admin workflow illustrates how administrators log in, access the admin dashboard, and manage bookings, feedback, users, and consultants.

```mermaid
flowchart TD
    A([Start]) --> B[Admin Login]
    B --> C[Access Admin Dashboard]

    C --> D[Manage Bookings]
    C --> E[Manage Feedback]
    C --> F[Manage Users]
    C --> G[Manage Consultants]

    D --> H[Admin Logout]
    E --> H
    F --> H
    G --> H

    H --> I([End])

    style A fill:#dbeafe,stroke:#2563eb,color:#1e40af
    style I fill:#dbeafe,stroke:#2563eb,color:#1e40af
```

## Project Structure

```text
Roar/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Providers/
│
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── factories/
│   └── seeders/
│
├── public/
├── resources/
│   ├── css/
│   ├── js/
│   └── views/
│
├── routes/
├── storage/
├── tests/
│
├── .env.example
├── artisan
├── composer.json
├── package.json
└── README.md
```

---

## Getting Started

Follow these instructions to set up the project locally.

### Prerequisites

Make sure you have installed:

- PHP 8.2 or later
- Composer
- Node.js and npm
- A database supported by your Laravel configuration

### 1. Clone the Repository

```bash
git clone https://github.com/thhs16/Roar.git
```

Navigate to the project directory:

```bash
cd Roar
```

### 2. Install PHP Dependencies

```bash
composer install
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create your environment configuration file:

```bash
cp .env.example .env
```

Generate the application key:

```bash
php artisan key:generate
```

Configure your database credentials and other required environment variables in the `.env` file.

### 5. Run Database Migrations

```bash
php artisan migrate
```

If the project requires initial data, run the appropriate database seeders.

### 6. Build Frontend Assets

For development:

```bash
npm run dev
```

Alternatively, build production assets:

```bash
npm run build
```

### 7. Start the Development Server

```bash
php artisan serve
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

---

## Environment Configuration

The application uses Laravel environment variables for local configuration.

Important settings include:

| Variable | Description |
|---|---|
| `APP_NAME` | Application name |
| `APP_ENV` | Application environment |
| `APP_KEY` | Application encryption key |
| `APP_DEBUG` | Debug mode |
| `APP_URL` | Application URL |
| `DB_CONNECTION` | Database driver |
| `DB_HOST` | Database host |
| `DB_PORT` | Database port |
| `DB_DATABASE` | Database name |
| `DB_USERNAME` | Database username |
| `DB_PASSWORD` | Database password |

Refer to `.env.example` for the available configuration options.

**Important:** Never commit your `.env` file, credentials, or other sensitive configuration values to version control.

---

## Screenshots

Screenshots of the application's main interfaces will be added here.

| Interface | Preview |
|---|---|
| Homepage | Coming soon |
| Login & Registration | Coming soon |
| Consultation Services | Coming soon |
| Consultant Profiles | Coming soon |
| Appointment Management | Coming soon |

---

## Testing

The project includes a Laravel testing structure.

To execute the available automated tests, run:

```bash
php artisan test
```

---

## Future Improvements

Potential areas for further development include:

- Enhanced appointment scheduling and management
- Improved consultation discovery and filtering
- More comprehensive payment verification
- Enhanced user experience and interface responsiveness
- Expanded automated testing coverage

---

## Contributing

Contributions, suggestions, and bug reports are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request describing your changes.

---

## License

No license has been specified for this repository yet. Please contact the repository owner before reusing or distributing the project's source code.

---

## Author

**Miss Thae Htape Htar San**


**Computer Engineering Undergraduate Student, King Mongkut's University of Technology Thonburi (KMUTT)**

GitHub: [@thhs16](https://github.com/thhs16)

Repository: [https://github.com/thhs16/Roar](https://github.com/thhs16/Roar)
