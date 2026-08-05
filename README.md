# Multi-Company Invoicing System

A full-stack invoicing application for managing multiple companies, clients, and invoices through a centralized interface.

The application uses Django REST Framework for the backend API and Angular with Ionic Framework for the frontend. It supports client management, invoice creation and tracking, multi-company management, authentication, and PDF invoice generation.

## Features

### Client Management

* Create, view, update, and delete clients
* Search and filter client records
* Store client contact and organization information
* Maintain additional client notes

### Invoice Management

* Create and manage invoices
* Add customizable invoice line items
* Automatically calculate subtotals, taxes, and totals
* Track invoice status as Draft, Pending, Paid, Overdue, or Cancelled
* Generate PDF invoices
* View invoice history

### Company Management

* Manage multiple companies
* Store and maintain company information
* Organize business data across companies

### Authentication

* User registration and login
* Token-based authentication
* Secure access to application functionality

## Tech Stack

### Backend

| Technology            | Usage                           |
| --------------------- | ------------------------------- |
| Python                | Backend development             |
| Django 5.x            | Web framework                   |
| Django REST Framework | REST API                        |
| SQLite                | Development database            |
| PostgreSQL            | Recommended production database |
| Token Authentication  | API authentication              |

### Frontend

| Technology             | Usage                     |
| ---------------------- | ------------------------- |
| Angular 19.x           | Frontend framework        |
| TypeScript             | Application development   |
| Ionic Framework 8.x    | UI components             |
| Angular HttpClient     | Backend API communication |
| Angular Reactive Forms | Form handling             |
| jsPDF                  | PDF generation            |

## Architecture

The project follows a separated frontend and backend architecture.

```text
Angular / Ionic Frontend
          |
          | HTTP
          v
Django REST Framework API
          |
          v
       Database
```

## Project Structure

```text
multi-company-invoicing/
|
├── backend/
│   ├── accounts/              # Authentication and user management
│   ├── client_management/     # Client models and API endpoints
│   ├── companies/             # Company models
│   ├── config/                # Django configuration
│   ├── invoices/              # Invoice models and API endpoints
│   └── manage.py
│
└── frontend/
    ├── src/
    │   ├── app/
    │   │   ├── auth/          # Authentication components
    │   │   ├── clients/       # Client management
    │   │   ├── dashboard/     # Dashboard
    │   │   ├── invoices/      # Invoice management
    │   │   ├── models/        # TypeScript interfaces
    │   │   └── services/      # API services
    │   ├── assets/
    │   └── environments/
    └── package.json
```

## Getting Started

### Prerequisites

Ensure the following are installed:

* Python
* pip
* Node.js
* npm

## Backend Setup

Clone the repository and navigate to the backend directory:

```bash
cd multi-company-invoicing/backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

Windows:

```bash
venv\Scripts\activate
```

macOS/Linux:

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Apply database migrations:

```bash
python manage.py migrate
```

Create an administrative user if required:

```bash
python manage.py createsuperuser
```

Start the backend development server:

```bash
python manage.py runserver
```

## Frontend Setup

Navigate to the frontend directory:

```bash
cd multi-company-invoicing/frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

The frontend will be available at:

```text
http://localhost:4200
```

## API Endpoints

| Resource       | Endpoint         |
| -------------- | ---------------- |
| Authentication | `/api/auth/`     |
| Clients        | `/api/clients/`  |
| Invoices       | `/api/invoices/` |

## Development

### Backend

Run tests:

```bash
python manage.py test
```

Create a new Django application:

```bash
python manage.py startapp app_name
```

### Frontend

Run tests:

```bash
npm test
```

Create a production build:

```bash
npm run build
```

Run linting:

```bash
npm run lint
```

## Application Workflow

```text
Authentication
      |
      v
  Dashboard
      |
      +----------------+
      |                |
      v                v
  Companies          Clients
      |                |
      +-------+--------+
              |
              v
           Invoices
              |
              v
        Line Items
              |
              v
     Tax / Total Calculation
              |
              v
       Invoice Status
              |
              v
        PDF Generation
```

## Future Improvements

Potential improvements include:

* Email-based invoice delivery
* Payment gateway integration
* Analytics and reporting
* Role-based access control
* Recurring invoices
* Custom invoice templates
* Cloud deployment

## License

This project is licensed under the MIT License.
# Multi-Company-Invoicing-System
