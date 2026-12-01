# 🌊 Coastal Care

### Disaster Management & Relief Coordination System

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?logo=leaflet&logoColor=white)
![License](https://img.shields.io/badge/License-Academic-blue)

> One platform to bring emergency information, relief resources and community coordination together when it matters most.

---

## 📌 Overview

**Coastal Care** is a web-based disaster management system built to support coastal and rural communities during emergencies such as cyclones, floods and other natural disasters.

It connects **affected citizens, volunteers, hospitals and relief camps** through a centralized platform for emergency information, relief coordination, donations and disaster alerts, with a focus on communities that face communication and accessibility challenges.

## 🎯 Objectives

- Deliver timely disaster alerts and emergency information
- Connect people in need with food and medicine donations
- Support coordination between citizens, volunteers, hospitals and relief camps
- Provide location-based information through interactive maps
- Explore low-network communication support for emergencies
- Improve community preparedness and disaster response

## 📸 Screenshots

### Landing Page
![Landing Page](landing.png)

### Login & Sign Up
![Login](login.png)

### Dashboard
![Dashboard](dashboard.png)

### Live Cyclone & Wind Tracker
![Cyclone Tracker](cyclone-tracker.png)

## ✨ Key Features

| Feature | Description |
|---|---|
| 🚨 **Disaster Alerts** | Disaster notifications, cyclone updates and emergency warnings |
| 🍞 **Food & Medicine Donations** | Coordination of essential supplies for affected communities |
| 🤝 **Volunteer Coordination** | Tools for volunteers involved in relief and assistance |
| 🏥 **Hospital & Relief Camp Info** | Details of nearby hospitals and relief camps |
| 🌀 **Live Cyclone & Wind Tracker** | Real-time wind and cyclone visualization (Windy embed) with a timeline slider |
| 🗺️ **Map Integration** | Interactive Leaflet maps showing relevant locations |
| 📍 **Affected Area View** | View impacted coastal regions |
| 🏕️ **Shelter Camp Information** | Available shelter and relief camp details |
| 📦 **Relief Needs & Resource Allocation** | Monitor relief requirements and allocate resources efficiently |
| 💰 **Donor Management** | Manage donor contributions |
| 📢 **Emergency Alerts** | Send emergency notifications from the dashboard |
| 📞 **Helpline Banner** | Disaster Helpline (108) and Control Room (1077) on the landing page |
| 📘 **Emergency Information** | Disaster preparedness and safety guidance |
| 📶 **Low-Network Support** | Exploring SMS and Bluetooth options for poor connectivity |
| 🔐 **Role-Based Access** | Separate access for Admin, User and Volunteer roles |

## 🧭 Dashboard Modules

`Home` · `Donors` · `Affected Area` · `Cyclone Tracker` · `Relief Needs` · `Shelter Camp` · `Emergency Alert` · `Resource Allocation`

## 👥 User Roles

| Role | Description |
|---|---|
| **Admin** | Manages platform information, alerts and system operations |
| **User** | Accesses emergency information and requests assistance |
| **Volunteer** | Supports relief coordination and community assistance |

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP |
| Database | MySQL |
| Maps | Leaflet |
| Weather / Wind | Windy.com embedded map |
| Environment | Visual Studio Code, XAMPP |
| Version Control | Git & GitHub |

## 🚀 Installation & Setup

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (Apache, MySQL, PHP)
- [Git](https://git-scm.com/)

### Steps

1. Clone the repository into your XAMPP `htdocs` folder:
   ```bash
   cd C:/xampp/htdocs
   git clone https://github.com/divyalogi/coastal_care.git
   ```
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Create the database in phpMyAdmin (`http://localhost/phpmyadmin`), for example named `coastal_care`.
4. Import the SQL file (if included in the repository) using the **Import** tab in phpMyAdmin.
5. Configure the database connection in the PHP connection file:
   ```php
   $host = "localhost";
   $user = "root";
   $pass = "";
   $db   = "coastal_care";
   ```
6. Open the project in your browser:
   ```
   http://localhost/coastal_care/
   ```

### Troubleshooting
- **Port 80 or 3306 already in use:** change the port in XAMPP's config or stop the conflicting service.
- **Database connection error:** recheck the credentials and database name in your PHP connection file.
- **Map not loading:** make sure you are online, since map tiles are fetched from the internet.

## 🔮 Future Enhancements

- SMS-based alerts and requests for low-network areas
- Bluetooth-based offline communication
- Multi-language support (including regional languages)
- Real-time alert integration with official weather and disaster sources
- Mobile-friendly / PWA version

## 🌍 Impact

Coastal Care aims to strengthen community-level disaster response by placing emergency information, relief resources and coordination in one accessible platform, helping communities access information and organize assistance during challenging times.

## 🤝 Contributing

Suggestions and improvements are welcome:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to the branch and open a Pull Request

## 👩‍💻 Developer

**Divya Moorthy**
B.Sc. Information Technology
GitHub: [@divyalogi](https://github.com/divyalogi)

## 📄 License

This project is developed for academic and educational purposes.
