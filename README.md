# RFID Based Access System

## Overview

RFID Based Access System is a web-based access control and attendance management solution built using ESP32, RC522 RFID Reader, PHP, MySQL, HTML, CSS, and JavaScript. The system authenticates RFID cards, records access logs in real time, and provides an admin dashboard for managing registered RFID cards.

## Features

* RFID Card Authentication
* Real-Time Access Logging
* Secure Access Control
* Admin Login System
* RFID Card Enrollment
* Add, Edit, and Delete RFID Cards
* Automatic UID Detection
* Attendance & Access Monitoring
* Search Student Records
* Responsive Web Dashboard
* Auto Refresh Logs

## System Workflow

1. User scans an RFID card using the RC522 reader.
2. ESP32 reads the card UID.
3. UID is sent to the PHP server through Wi-Fi.
4. Server checks the UID against the database.
5. Access is granted or denied.
6. Scan details are stored in MySQL.
7. Dashboard displays logs in real time.
8. Administrators can manage RFID cards through the Card Management Panel.

## Technologies Used

### Hardware

* ESP32
* RC522 RFID Reader

### Software

* PHP
* MySQL
* HTML5
* CSS3
* JavaScript
* XAMPP

## Project Structure

RFID_PROJECT/

├── arduino_rfid2.ino

├── index.php

├── login.php

├── logout.php

├── manage_cards.php

├── data_upload.php

├── latest_uid.php

├── get_uid.php

├── check_uid.php

├── dbcon.php

└── README.md

## Database Tables

### authorized_cards

Stores all authorized RFID cards.

### access_log

Stores access history with UID, Name, Status, and Scan Time.

## Installation

1. Install XAMPP.
2. Start Apache and MySQL.
3. Create a database named:

```sql
access
```

4. Import required tables.
5. Copy project files into:

```text
htdocs/RFID_PROJECT
```

6. Update database credentials in:

```php
dbcon.php
```

7. Upload Arduino code to ESP32.
8. Connect ESP32 and RC522 RFID Reader.
9. Run:

```text
http://localhost/RFID_PROJECT
```

## Screenshots

* Dashboard
* Admin Login
* Card Management Panel
* RFID Scan Logs

## Future Enhancements

* Email Notifications
* SMS Alerts
* Face Recognition Integration
* Fingerprint Authentication
* Cloud Database Support
* Mobile Application

## Author

**Susom Sing**

BCA Student
EIILM Kolkata

## License

This project is developed for educational and learning purposes.
