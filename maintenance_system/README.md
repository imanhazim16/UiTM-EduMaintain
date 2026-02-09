# 🛠️ UiTM EduMaintain

**UiTM EduMaintain** is a premium Smart Maintenance & Facilities Management System (CMMS) specifically designed for university ecosystems. It streamlines the entire lifecycle of maintenance work orders—from initial reporting by students and staff to technician assignment, execution, and administrative reporting.

---

## ✨ Key Features

- **🛡️ Multi-Role Ecosystem**: 
  - **Admin**: Full control over users, technicians, work orders, and high-level reports.
  - **Technician**: Dedicated task management dashboard with "In Progress" tracking and completion proof.
  - **Staff/Student**: Easy-to-use reporting interface with real-time status updates.
- **📊 Smart Priority Matrix**: Automatically calculates issue urgency based on category (e.g., Safety Hazards are critical).
- **📸 Visual Evidence**: Support for image uploads at both the reporting and completion stages.
- **📢 Announcement System**: Real-time broadcasts for emergency maintenance or university-wide updates.
- **📈 Advanced Analytics**: 
  - Technician performance tracking (completion rates, workload).
  - Maintenance cost analysis and browser-based PDF report generation (Print to PDF).
- **🎨 Premium UI**: Modern glassmorphism design with a signature purple theme and responsive layout.

---

## 🚀 Getting Started (Setup)

To set up the project locally using **XAMPP**, follow these steps:

### 1. Project Files
Extract the project folder into your XAMPP's `htdocs` directory:
`C:\xampp\htdocs\maintenance_system`

### 2. Start Services
Open the **XAMPP Control Panel** and start both **Apache** and **MySQL**.

### 3. Import Database
1.  Go to [http://localhost/phpmyadmin](http://localhost/phpmyadmin) in your browser.
2.  Create a new database named `maintenance_system`.
3.  Click the **Import** tab.
4.  Choose the `maintenance_db.sql` file from the project root.
5.  Click **Go/Import**.

### 4. Configuration
Ensure your database credentials match in `config.php`:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'maintenance_system');
```

### 5. Access
Open your browser and navigate to:
[http://localhost/maintenance_system/login.php](http://localhost/maintenance_system/login.php)

---

## 🔑 Default Credentials (Demo)

| Role | Email | Password |
| :--- | :--- | :--- |
| **Administrator** | `admin@admin.com` | `admin123` |
| **Staff** | `hazimiman46@gmail.com` | `123456` |
| **Student** | `2022624586@student.uitm.edu.my` | `123456` |
| **Technician** | `amirajmal741@gmail.com` | `123456` |

> [!TIP]
> Use the **Admin** account to add new technicians via the **Technician Performance** page.
> For Staff, Student and Technician password is same (123456). Basically we have 8 Technician, 1 Admin, 2 Staff and 1 Student.

---

## 📝 How to Make a Complaint

For **Students** and **Staff**, reporting an issue is simple and takes less than 2 minutes:

1.  **Login**: Use your student/staff credentials to access your dashboard.
2.  **Navigate to Create Request**: Click on the **"Create New Request"** button in the sidebar.
3.  **Fill in the Details**:
    *   **Asset/Machine ID**: Provide the ID of the equipment (if applicable).
    *   **Problem Description**: Briefly explain the issue.
    *   **Location**: Select the College/Block and specify the Room number.
    *   **Category**: Choose the type of maintenance (e.g., Electrical, Plumbing, ICT).
4.  **Attach Proof**: Upload images or capture photos using your camera to help technicians understand the problem.
5.  **Submit**: Click **"Submit Request"**. You can track the progress in real-time from your dashboard.

---

## ⚙️ Administrative & Technical Workflow

Once a complaint is submitted, the system follows a structured lifecycle:

1.  **Submission (Pending)**: The request is logged with a priority automatically calculated by the **Smart Priority Matrix**.
2.  **Assignment (Assigned)**: An administrator reviews the request and assigns it to a specialized **Technician**.
3.  **Execution (In Progress)**: The technician receives a notification, views the details, and starts the repair. They can update the status to "In Progress".
4.  **Completion (Completed)**:
    *   The technician notes the **Resolution** (Repair or Replacement).
    *   Technician enters **Repair/Replacement Costs**.
    *   The technician provides **visual proof** of the fixed issue.
5.  **Reporting**: Completed work orders are automatically indexed for monthly PDF reports and cost analysis.

---

## 📂 Project Structure

- `/css` - External and custom stylesheets (Vanilla CSS + Bootstrap).
- `/js` - Frontend logic and utility scripts.
- `/uploads` - Storage for uploaded work order images.
- `config.php` - Database connection and global helper functions.
- `maintenance_db.sql` - Full database schema and default data.
- `index.php` - Auto-routing to login or dashboard.


