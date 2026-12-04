[README.md](https://github.com/user-attachments/files/35866718/README.md)
# StayEase – Hotel Reservation Management System

A desktop application designed for hotel administrators and receptionists to manage rooms, customers, bookings, check-ins, check-outs, billing, and reports.

* **Institution:** Limkokwing University of Creative Technology, Sierra Leone
* **Course:** PROG209 – Event Driven Programming
* **Academic Level:** University Final-Year Degree Project

---

## Technical Specifications

* **Language:** Java (OpenJDK 21)
* **Graphical Interface:** Java Swing (with FlatLaf modern styling)
* **Database Management:** MySQL 8.0 & JDBC (with fallback demo mode)
* **Build & Dependency Automation:** Apache Maven 3.9+
* **Architecture:** Model-View-Controller (MVC) + Data Access Object (DAO) Pattern

---

## Core Features & System Modules

### 1. Secure Authentication & Role-Based Access Control
* Role distinction: **Administrator** and **Receptionist**.
* Cryptographic password storage using salted SHA-256 hashing.
* Interactive password visibility toggle.
* Graceful logout and session termination.

### 2. Executive Management Dashboard
* Real-time metrics: Total rooms, available rooms, occupied rooms, total reservations, today's check-ins, today's check-outs, and total revenue.
* Anti-aliased Java2D charts: Room Occupancy Donut chart and Monthly Revenue Bar chart.
* Recent reservations table with live color-coded status badges.

### 3. Room Inventory Management
* Room addition, modification, and deletion.
* Room categories: Single, Double, Deluxe, and Executive Suite.
* Custom pricing per night and floor allocation.
* Instant search and multi-criteria filtering by category and availability.

### 4. Guest & Customer Management
* Registration: full name, phone number, email address, national identity/passport number, and residential address.
* Instant search across guest fields.
* Comprehensive guest booking history viewer.

### 5. Reservation & Booking Engine
* Customer assignment and available room selection.
* Check-in and check-out date management.
* Automatic stay duration and booking cost calculation.
* **Strict Double-Booking Guard:** SQL-level overlap validation prevents rooms from being booked for conflicting date ranges.
* Automated unique booking reference generation (`SE-YYYYMMDD-XXXX`).
* Reservation cancellation with automatic room status synchronization.

### 6. Front Desk Operations (Check-In & Check-Out)
* Daily scheduled arrival and departure views.
* Single-click check-in confirmation updating room occupancy.
* Checkout processing with balance verification and immediate room release.

### 7. Multi-Channel Payment & Receipt Generation
* Transaction recording supporting: Cash, Bank Transfer, Mobile Money (Orange Money / Africell Money), and Cards.
* Calculation of total paid and remaining balance.
* Formatted, printable receipt generator with print and file save options.

### 8. Analytics & CSV Export
* Specialized reporting tabs: Daily reservations, monthly summaries, revenue analysis, room occupancy, and customer directory.
* Direct export of any report table into standard CSV format.

---

## Academic Requirements Mapping (PROG209)

### Object-Oriented Programming (OOP)
* **Abstract Superclass:** `com.stayease.model.Person` defines shared attributes and abstract methods:
  * `getRoleDescription()`
  * `getFormattedContactCard()`
  * `getIdentifierBadge()`
* **Subclasses:**
  * `com.stayease.model.Customer` extends `Person` with guest attributes.
  * `com.stayease.model.Employee` extends `Person` with department, role, salary, and hire date.
* **Polymorphism:** Demonstrated dynamically in the staff view (`EmployeesPanel`), invoking overridden methods through polymorphic superclass references.

### Event-Driven Programming
* `ActionListener`: Button triggers, menu clicks, date pickers, form submissions.
* `MouseListener` / `MouseAdapter`: Table row selection, double-click to edit, hover effects.
* `DocumentListener`: Real-time instant search filtering as the user types.
* `ItemListener`: Dropdown filter changes.
* `ListSelectionListener`: Selection synchronization in tables.

### Swing Components Used
1. `JButton` (Custom rounded buttons with hover states)
2. `JLabel` (Dynamic labels, formatted status badges)
3. `JTextField` (Single-line inputs, placeholder search fields)
4. `JPasswordField` (Masked input with visibility checkbox)
5. `JComboBox` (Dropdown selectors for rooms, categories, and payment methods)
6. `JTable` (Custom alternating row styling and cell renderers)
7. `JCheckBox` (Password reveal toggle)
8. `JTabbedPane` (Report tabs and check-in/out sections)
9. `JPanel` (Container components with custom Graphics2D rendering)
10. `JScrollPane` (Scrollable table and text views)
11. `JSpinner` (Numeric floor selection)
12. `JTextArea` (Multi-line text for special requests and notes)

### Layout Managers Implemented
1. `BorderLayout` (Primary window frames, dialog structures, panel layouts)
2. `GridLayout` (Dashboard KPI cards, chart grids, form label pairings)
3. `FlowLayout` (Search toolbars, action button groups)
4. `CardLayout` (Seamless main window sidebar view switching)
5. `GridBagLayout` (Structured forms in modal dialogs)

---

## Database Architecture & Setup

### Database Script
The complete schema and initial data script is located at:
`stayease_db.sql`

Tables created:
1. `employees`
2. `users`
3. `customers`
4. `rooms`
5. `reservations`
6. `payments`

### Connecting to MySQL
Configure your MySQL credentials in `src/main/resources/db.properties` or via the application interface:
```properties
db.engine=mysql
db.host=localhost
db.port=3306
db.name=stayease_db
db.user=root
db.password=your_password_here
```

*Note: If MySQL is not running or credentials are yet to be configured, StayEase automatically initializes an in-memory database to allow immediate demonstration.*

---

## Default User Accounts

| Role | Username | Default Password | Access Level |
|---|---|---|---|
| **Administrator** | `admin` | `admin123` | Full administrative access, reports, staff management |
| **Receptionist** | `receptionist` | `receptionist123` | Front desk, reservations, check-in/out, payments |

---

## How to Build and Run

### Running with Maven
```bash
mvn clean package
java -jar target/StayEase-Hotel-Management-1.0.0.jar
```

### Running Directly via Executable JAR
```bash
java -jar target/StayEase-Hotel-Management-1.0.0.jar
```
