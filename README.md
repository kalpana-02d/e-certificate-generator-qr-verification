# E-Certificate Generator with QR Code Verification

## Project Overview

E-Certificate Generator is a Django-based web application designed to automate certificate creation, distribution, and verification. The system allows administrators to upload participant details, generate personalized PDF certificates, embed QR codes for authenticity verification, and distribute certificates efficiently.

## Features

* Automated certificate generation
* QR code-based certificate verification
* CSV file upload for bulk certificate creation
* PDF certificate generation
* Email distribution of certificates
* User authentication and admin management
* Certificate download and management

## Tech Stack

### Backend

* Python
* Django

### Database

* SQLite

### Frontend

* HTML
* CSS
* Bootstrap
* JavaScript

### Libraries & Tools

* ReportLab
* QRCode
* Pillow
* SendGrid

## Project Structure

```text
quickcert/
├── certificate_generator/
├── quickcert/
├── static/
├── templates/
├── manage.py
├── requirements.txt
└── README.md
```

## Installation

### Clone Repository

```bash
git clone https://github.com/kalpana-02d/e-certificate-generator-qr-verification.git
cd e-certificate-generator-qr-verification
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Migrations

```bash
python manage.py migrate
```

### Start Development Server

```bash
python manage.py runserver
```

### Open Browser

```text
http://127.0.0.1:8000/
```

## Future Enhancements

* Certificate templates customization
* Cloud storage integration
* Analytics dashboard
* Multi-user role management
* Enhanced security and audit logs

## Screenshots

### Login Page
![Login](screenshots/login.PNG)

### Dashboard
![Dashboard](screenshots/dashboard.PNG)

### Upload Certificates
![Upload](screenshots/upload.PNG)

### Certificate Preview
![Preview](screenshots/preview.PNG)

### Generated Certificates
![Certificates](screenshots/certificates.PNG)

## Author

Kalpana D

MCA Graduate | Python & Django Enthusiast
