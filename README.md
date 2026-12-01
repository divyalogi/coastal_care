🌊 Coastal Care
Disaster Management & Relief Coordination System
📌 Overview

Coastal Care is a web-based disaster management system built to support coastal and rural communities during emergencies such as cyclones, floods and other natural disasters.

It connects affected citizens, volunteers, hospitals and relief camps through a centralized platform for emergency information, relief coordination, donations and disaster alerts, with a focus on communities that face communication and accessibility challenges.

🎯 Objectives
Deliver timely disaster alerts and emergency information
Connect people in need with food and medicine donations
Support coordination between citizens, volunteers, hospitals and relief camps
Provide location-based information through interactive maps
Explore low-network communication support for emergencies
Improve community preparedness and disaster response
✨ Key Features
Feature	Description
🚨 Disaster Alerts	Disaster notifications, cyclone updates and emergency warnings
🍞 Food & Medicine Donations	Coordination of essential supplies for affected communities
🤝 Volunteer Coordination	Tools for volunteers involved in relief and assistance
🏥 Hospital & Relief Camp Info	Details of nearby hospitals and relief camps
🗺️ Map Integration	Interactive Leaflet maps showing relevant locations
📘 Emergency Information	Disaster preparedness and safety guidance
📶 Low-Network Support	Exploring SMS and Bluetooth options for poor connectivity
🔐 Role-Based Access	Separate access for Admin, User and Volunteer roles
👥 User Roles
Role	Description
Admin	Manages platform information, alerts and system operations
User	Accesses emergency information and requests assistance
Volunteer	Supports relief coordination and community assistance
🛠️ Technology Stack
Layer	Technology
Frontend	HTML, CSS, JavaScript
Backend	PHP
Database	MySQL
Maps	Leaflet
Environment	Visual Studio Code, XAMPP
Version Control	Git & GitHub
🏗️ Project Structure
coastal_care/
├── Frontend      → User interface and navigation (HTML, CSS, JS)
├── PHP           → Server-side processing and role handling
├── MySQL         → Database management
├── Maps          → Location-based information (Leaflet)
└── Disaster info → Alerts and emergency resources
🚀 Installation & Setup
Prerequisites
XAMPP (Apache, MySQL, PHP)
Git
Steps
Clone the repository into your XAMPP htdocs folder:
bash
cd C:/xampp/htdocs
git clone https://github.com/divyalogi/coastal_care.git
Start Apache and MySQL from the XAMPP Control Panel.
Create the database in phpMyAdmin (http://localhost/phpmyadmin), for example named coastal_care.
Import the SQL file (if included in the repository) using the Import tab in phpMyAdmin.
Configure the database connection in the PHP connection file:
php
$host = "localhost";
$user = "root";
$pass = "";
$db   = "coastal_care";
Open the project in your browser:
http://localhost/coastal_care/
Troubleshooting
Port 80 or 3306 already in use: change the port in XAMPP's config or stop the conflicting service.
Database connection error: recheck the credentials and database name in your PHP connection file.
Map not loading: make sure you are online, since Leaflet tiles are fetched from the internet.
🔮 Future Enhancements
SMS-based alerts and requests for low-network areas
Bluetooth-based offline communication
Multi-language support (including regional languages)
Real-time alert integration with official weather and disaster sources
Mobile-friendly / PWA version
🌍 Impact

Coastal Care aims to strengthen community-level disaster response by placing emergency information, relief resources and coordination in one accessible platform, helping communities access information and organize assistance during challenging times.

🤝 Contributing

Suggestions and improvements are welcome:

Fork the repository
Create a feature branch (git checkout -b feature/your-feature)
Commit your changes (git commit -m "Add your feature")
Push to the branch and open a Pull Request
👩‍💻 Developer

Divya Moorthy B.Sc. Information Technology GitHub: @divyalogi

📄 License

This project is developed for academic and educational purposes.

