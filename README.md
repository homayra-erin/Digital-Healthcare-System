# 🏥 Digital Healthcare System – DigitalCare.bd

### CSE495 | Final Year Project | Computer Science & Engineering

**DigitalCare.bd** is a web-based Digital Healthcare Management Platform designed to make healthcare services more accessible, convenient, and organized through a centralized online system.

The platform connects patients, doctors, healthcare staff, and administrators through dedicated portals, allowing users to access healthcare services and manage medical activities digitally.

## 🚀 Key Features

### 👨‍⚕️ Doctor Search & Appointment Management
- Search and explore specialist doctors.
- Filter doctors by name, specialization, hospital, and consultation fees.
- Book doctor appointments.
- Manage appointment schedules and statuses.
- Support for online video consultation appointments.

### 🎥 Online Video Consultation
- Real-time video consultation using WebRTC.
- Camera and microphone access.
- Audio and video controls.
- Appointment-based consultation access.
- Patient-doctor communication.

### 🧑‍💻 Role-Based Dashboards
The platform provides dedicated dashboards for different users:

- **Patient Portal:** Manage appointments, prescriptions, medical records, lab bookings, and medicine reminders.
- **Doctor Portal:** Manage doctor profiles, appointments, prescriptions, and patient-related information.
- **Admin Panel:** Monitor users, doctors, appointments, platform statistics, and audit logs.
- **Staff Portal:** Manage laboratory bookings and upload diagnostic reports.

### 🧪 Diagnostic Lab Services
- Browse available diagnostic tests.
- Book laboratory tests online.
- Track lab bookings.
- Upload and access diagnostic reports.

### 🩸 Blood Donor Management
- Search available blood donors.
- Filter donors by blood group.
- Register as a blood donor.

### 🏠 Home Healthcare Services
- Request home-based healthcare services.
- Manage home healthcare requests.

### 💊 Medicine Reminders
- Create and manage medicine reminders.
- Receive browser-based reminder notifications.

### 📋 Medical Record & Prescription Management
- Manage digital medical records.
- Create and access prescriptions.
- Maintain patient-related healthcare information.
- Apply role-based access restrictions to patient records.

### 🔐 Authentication & Security
- User registration and login.
- JWT-based authentication.
- Role-based access control.
- Password hashing.
- Protected API endpoints.
- Audit logging for sensitive record access.

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python |
| Database | SQLite |
| Authentication | JWT, HMAC-SHA256, PBKDF2 |
| Video Communication | WebRTC |
| API | REST-style HTTP endpoints |
| Development Tools | VS Code, Git, GitHub |

## 🏗️ Project Structure

```text
digital-healthcare-system/
│
├── server.py
├── auth.py
├── database.py
├── healthcare.db
├── package.json
│
└── public/
    ├── index.html
    ├── blood-donors.html
    ├── home-care.html
    │
    ├── css/
    │   ├── style.css
    │   ├── dashboard.css
    │   └── consultation.css
    │
    └── js/
        ├── app.js
        ├── auth.js
        ├── patientDashboard.js
        ├── doctorDashboard.js
        ├── adminDashboard.js
        ├── staffDashboard.js
        ├── videoConsult.js
        ├── payment.js
        ├── medicineReminder.js
        ├── search.js
        └── pdfGenerator.js
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd digital-healthcare-system
```

### 3. Run the Backend Server

Make sure Python is installed.

```bash
python server.py
```

### 4. Open the Application

Visit the following address in your browser:

```text
http://localhost:5001
```

**Note:** Video consultation requires browser camera and microphone permissions. For deployment on other devices, configure HTTPS and the appropriate WebRTC network settings.

## 🎯 Project Objectives

- Develop a centralized digital healthcare platform.
- Improve accessibility to doctors and healthcare services.
- Simplify appointment booking and management.
- Enable remote patient-doctor consultations.
- Digitize medical records and prescriptions.
- Provide integrated healthcare service management.
- Implement secure, role-based access to healthcare information.

## 🔮 Future Improvements

- Integration with production-ready payment gateways.
- Mobile application development.
- Advanced healthcare analytics and reporting.
- Enhanced real-time notification services.
- Improved video consultation infrastructure.
- Cloud deployment and scalability improvements.

## 🎓 Academic Information

**Course:** CSE495 – Final Year Project  
**Department:** Computer Science & Engineering

**Project Name:** Digital Healthcare System (DigitalCare.bd)

## 👩‍💻 Contributors

Developed as an academic project for CSE495.

---

⭐ If you find this project interesting, feel free to explore the repository!
