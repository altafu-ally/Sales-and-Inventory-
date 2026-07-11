# Sales and Inventory Management System
> **Project Classification:** Enterprise Retail Operations Ledger & Inventory Tracking Suite
> **Core Technology Stack:** PHP (Hypertext Preprocessor) & MySQL/MariaDB Relational Database

---

## 🏛️ System Architecture & Workflow Diagram

The system operates on a clean Client-Server Request architecture using server-side PHP processing loops to query an indexed MySQL database. This architecture isolates application computational rules from persistent data records, preventing data corruption during concurrent transactions.

```text
  [ Front-End Client Web Interface ]
       │              ▲
       │ (HTTP POST)  │ (HTML/CSS Render View)
       ▼              │
  [ PHP Processing Engine Layer ] 
       │              ▲
       │ (SQL Queries)│ (Data Records Array)
       ▼              │
  [ MySQL/MariaDB Database Daemon ] <───► [ Relational Schema Tables ]
                                            ├── inventory
                                            ├── sales_ledger
                                            └── user_credentials
```

---

## 🔍 Detailed Project Overview

The **Sales and Inventory Management System** is an institutional web-based tool designed to automate commercial retail workflows, track warehouse asset movements, and maintain clean accounting transaction histories. 

By eliminating reliance on physical spreadsheets, the application provides businesses with a single source of truth for stock balances, multi-product tracking, and immediate daily revenue tracking.

The system scales smoothly from single terminal setups to multi-device retail operations without data lag, keeping your data perfectly synchronized across all devices.

---

## ⚙️ Core Operational Engine Modules

### 📦 1. Real-Time Stock Management Matrix
*   **Dynamic Inventory Balances:** Automatically updates stock amounts across all channels as soon as warehouse modifications or retail activities happen.
*   **Low Stock Alerts System:** Includes built-in checks that flag products when stock falls below pre-configured safety thresholds, prompting managers to reorder.
*   **Product Categorization:** Organizes items cleanly using custom system parameters like SKU serial barcodes, categories, cost metrics, and supplier details.

### 💰 2. Transaction Processing & Automated Deductions
*   **Atomic Stock Barriers:** Server-side conditional branches parse each purchase payload against live database values. If stock is available, it allows the transaction; if stock is insufficient, it blocks the query to prevent negative balances.
*   **Sales History Tracking:** Every transaction generates a persistent entry in the ledger, capturing item quantities, final billing metrics, operator names, and precise timestamps.
*   **Relational Database Constraints:** Links transactional foreign keys directly to corresponding inventory records to ensure your reports remain consistent and audit-ready.

### 👥 3. Multi-User Authentication & Access Controls
*   **Role-Based Access Control (RBAC):** Restricts dangerous system operations (like changing prices or deleting product logs) to administrators, while allowing cashiers to focus exclusively on checking out customers.
*   **Secure Session Validation:** Implements native PHP session state wrappers to block unauthenticated web traffic from bypassing login workflows or viewing protected dashboard menus.

---

## 🛡️ Hardened System Security Implementation

To protect sensitive retail data and financial ledgers, the codebase includes built-in security features designed to block common web application attack vectors:

1.  **Prepared SQL Statements:** Uses PHP Data Objects (PDO) or `mysqli` prepared statements with parameterized input bindings. This completely neuralizes SQL Injection (SQLi) attacks by treating all user input as strict data literals rather than executable commands.
2.  **Input Sanitization & XSS Filtering:** Passes all global form parameters (`$_POST`, `$_GET`) through strict filtering mechanisms (`htmlspecialchars()`). This protects your interface from Cross-Site Scripting (XSS) payload executions.
3.  **Cryptographic Password Hashing:** Secures user database credentials using the industry-standard `PASSWORD_BCRYPT` hashing algorithm, ensuring passwords are never stored in plain text.
4.  **Session Security Hardening:** Restricts session tokens across cookie exchanges using `session.cookie_httponly` and `session.cookie_secure` parameters to mitigate session-hijacking attempts.

---

## 🗄️ Relational Database Schema Architecture

Import this SQL structure into your local **phpMyAdmin** dashboard or terminal to set up the system's foundation:

```sql
CREATE DATABASE IF NOT EXISTS sales_inventory_db DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE sales_inventory_db;

-- 1. Table schema to track warehouse inventory assets
CREATE TABLE IF NOT EXISTS inventory (
    id INT AUTO_INCREMENT PRIMARY KEY,
    sku_code VARCHAR(50) UNIQUE NOT NULL,
    product_name VARCHAR(150) NOT NULL,
    stock_quantity INT NOT NULL DEFAULT 0 CHECK (stock_quantity >= 0),
    price_per_unit DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- 2. Table schema to record transactional retail operations
CREATE TABLE IF NOT EXISTS sales_ledger (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_id INT NOT NULL,
    quantity_sold INT NOT NULL CHECK (quantity_sold > 0),
    total_revenue DECIMAL(10,2) NOT NULL,
    cashier_identity VARCHAR(100) DEFAULT 'Walk-in Terminal',
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES inventory(id) ON DELETE RESTRICT ON UPDATE CASCADE
) ENGINE=InnoDB;

-- 3. Table schema to manage protected staff system authorization
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    user_role ENUM('Administrator', 'Cashier') NOT NULL DEFAULT 'Cashier',
    last_login DATETIME DEFAULT NULL
) ENGINE=InnoDB;
```

---

## 🚀 Deployment & Installation Workflow

### Prerequisites
*   A local web server environment container bundle like **XAMPP**, **WAMP**, or **MAMP**.
*   PHP Version `8.0` or higher recommended.
*   MySQL / MariaDB database environment engine active.

### Execution Steps
1.  **Clone the Repository:** Pull these application files into your local root serving directory (e.g., `C:/xampp/htdocs/`).
2.  **Configure Database Connections:** Open your internal configuration code file (e.g., `db_connect.php`) and adjust your system configuration keys to match your database settings:
    ```php
    <?php
    \$host = '127.0.0.1';
    \(db   = 'sales_inventory_db';\)user = 'root';
    \(pass = ''; // Set your database password here\)charset = 'utf8mb4';

    dsn = "mysql:host=host;dbname=db;charset=charset";
    try {
         pdo = new PDO(dsn, user, pass, [
             PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
             PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
         ]);
    } catch (\PDOException \$e) {
         throw new \PDOException(e->getMessage(), (int)e->getCode());
    }
    ?>
    ```
3.  **Import Schema Topology:** Launch `http://localhost/phpmyadmin/`, create a database named `sales_inventory_db`, and use the Import tab to upload your database structural configuration script.
4.  **Run Application Server View:** Open your browser and navigate to `http://localhost/your-project-folder/` to log into your inventory portal screen!

---

## 📞 Developer Contact & Collaboration Details

For technical feature updates, systems deployment validation queries, or platform customization feedback, please reach out directly:

*   **Author / Core Architect:** Altafu Ally
*   **Email Communication Portal:** Altafuakalama@gmail.com
*   **Mobile Phone Infrastructure:** +255 683 218 814
