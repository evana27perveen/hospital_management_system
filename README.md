# Hospital Management System

A Django-based hospital management application designed to organize day-to-day workflows for administrators, doctors, receptionists, and patients.

## Features

- **Role-based access:** Separate experiences for administrators, doctors, receptionists, and patients.
- **Patient and doctor management:** Manage patient and doctor records.
- **Appointment workflows:** Patients can book appointments, while staff can manage appointment records.
- **Hospital operations:** Support for admissions, discharges, and billing workflows.
- **Dedicated dashboards:** Role-specific dashboards help users access the functions relevant to their responsibilities.

## Technology

- Python
- Django

## Getting Started

The steps below are a standard local setup for a Django project. Check the repository's dependency files and project settings for any additional environment-specific requirements.

### 1. Clone the repository

```bash
git clone https://github.com/evana27perveen/hospital_management_system.git
cd hospital_management_system
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

macOS / Linux:

```bash
source .venv/bin/activate
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

If the repository contains `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Start the development server

```bash
python manage.py runserver
```

Open `http://127.0.0.1:8000/` in your browser.

## Project Structure

The application separates major areas of functionality into Django apps, including application workflows and user authentication. Refer to the source tree for the complete module structure.

## Notes

- This project is intended as a demonstration of Django application development and role-based workflow management.
- Configure secrets and environment-specific settings locally. Do not commit passwords, secret keys, or other credentials.

## Author

**Evana Perveen**

- GitHub: [@evana27perveen](https://github.com/evana27perveen)



## hospital_management_system ScreenShots
Receptionist Dashboard
![image](https://user-images.githubusercontent.com/76217577/116882435-4463a000-ac46-11eb-86fb-85204cab1bed.png)

Doctor Dashboard
![image](https://user-images.githubusercontent.com/76217577/116882581-6ceb9a00-ac46-11eb-9764-3d1179b01cd2.png)

Admin Dashboard 
![image](https://user-images.githubusercontent.com/76217577/116882835-b63be980-ac46-11eb-84ca-8f3e0d3a7d22.png)
Admin Patient view
![image](https://user-images.githubusercontent.com/76217577/116882859-bfc55180-ac46-11eb-99b7-43d9986d8e8c.png)
Admin Doctor view
![image](https://user-images.githubusercontent.com/76217577/116882907-cb187d00-ac46-11eb-9003-e3bc809fc4a8.png)

