# ServiceHub - Service Provider Management System

ServiceHub is a full-stack web application designed to connect customers with professional home service providers. The platform simplifies service discovery, online bookings, provider management and payment processing through a centralized system.

## Live Demo

https://servicehub-g6vm.onrender.com/

> The application is hosted on Render's free plan. Initial loading may take approximately one minute after inactivity.

## Key Features

### Customer
- User registration and authentication
- Email OTP verification
- Password recovery
- Browse service categories
- Online service booking
- Online payment using Razorpay test mode
- Booking history and cancellation
- Service ratings and reviews
- Profile management

### Service Provider
- Provider registration and application
- Secure document submission
- Dedicated provider dashboard
- Booking management
- Service completion tracking
- Earnings overview

### Administrator
- Dedicated custom admin dashboard
- User and provider management
- Provider application approval and rejection
- Category and service management
- Booking and payment monitoring
- Contact message management

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Django |
| Database | Neon PostgreSQL |
| Media Storage | Cloudinary |
| Email Service | Brevo |
| Payment Gateway | Razorpay (Test Mode) |
| Web Server | Gunicorn |
| Static Files | WhiteNoise |
| Hosting | Render |
| Version Control | Git and GitHub |

## System Architecture

```text
Customer / Provider / Administrator
                |
         Django Templates
                |
        Django Application
                |
         Neon PostgreSQL
                |
    External Service Integrations
    Cloudinary | Brevo | Razorpay
```

## Project Structure

```text
servicehub/
|-- admin_panel/
|-- bookings/
|-- contact/
|-- providers/
|-- service_platform/
|-- services/
|-- users/
|-- static/
|-- templates/
|-- manage.py
|-- requirements.txt
|-- Procfile
|-- .gitignore
|-- README.md
```

## Local Installation

### 1. Clone the repository

```bash
git clone https://github.com/BiswojitSahooWorks/servicehub.git
cd servicehub
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local `.env` file and configure the required settings:

```env
SECRET_KEY=your_secret_key
DEBUG=True
DATABASE_URL=your_database_url

BREVO_API_KEY=your_brevo_api_key
DEFAULT_FROM_EMAIL=your_verified_sender_email

RAZORPAY_KEY_ID=your_test_key
RAZORPAY_KEY_SECRET=your_test_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

ADMIN_RECEIVER_EMAIL=your_admin_email
```

Use your own development database and API credentials.
Never commit the `.env` file to GitHub.

### 5. Apply database migrations

```bash
python manage.py migrate
```

### 6. Start the development server

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/

## Security Features

- Role-based access control
- Email OTP expiration and attempt limits
- CSRF protection
- Payment signature verification
- Secure provider document access
- Environment-based credential management
- Production HTTPS configuration
- Custom 404 and 500 error pages

## Testing

The project includes 35 automated tests covering authentication, bookings, payments, services, provider management, contact forms and administrative operations.

Run tests using an isolated test database:

```bash
python manage.py test admin_panel.tests bookings.tests contact.tests providers.tests services.tests users.tests --settings=service_platform.test_settings --verbosity=2
```

Latest local test result: 35 tests passed.

## Deployment

The application is deployed on Render with Neon PostgreSQL as its cloud database.

GitHub commits pushed to the main branch trigger automatic deployment.

## Project Status

- Core application implemented
- Cloud database integrated
- Application deployed
- Automatic deployment configured
- Automated tests passing
- Final production feature verification ongoing

## Disclaimer

This project is intended for educational, demonstration and portfolio purposes. Razorpay is configured in test mode and does not process real payments.

## Maintainer

**Biswojit Sahoo**

GitHub: https://github.com/BiswojitSahooWorks

## Acknowledgements

Thanks to the original project collaborators and the open-source community for their contributions and development resources.