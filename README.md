# PHP CRUD Application Tutorial - Student Guide

Welcome! This repository contains a static HTML and CSS skeleton of a dashboard application. 

Your task is to turn this static design into a fully functional dynamic web application using **PHP, MySQL, and Sessions**. Follow the step-by-step instructions below.

---

## Roadmap Overview

```mermaid
graph TD
    A[1. Setup Project] --> B[2. Rename files to .php]
    B --> C[3. Create Database]
    C --> D[4. Connect PHP to DB]
    D --> E[5. Implement Login & Sessions]
    E --> F[6. Implement CRUD Operations]
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style F fill:#9f9,stroke:#333,stroke-width:2px
```

---

## Step 1: Download the Template
First, get these files onto your computer:
1. Open your terminal or command prompt.
2. Navigate to your web server root directory (e.g., `htdocs` for XAMPP, or your workspace folder).
3. Clone this repository:
   ```bash
   git clone https://github.com/Geriththanan/temp_PS.git
   ```

---

## Step 2: Convert to PHP Structure
Since static `.html` files cannot execute server-side PHP code, you need to change their extensions and create a central entrypoint layout:

1. **Rename the files**:
   - Rename `login.html` to `login.php`
   - Rename `dashboard.html` to `dashboard.php`
   - Rename `items.html` to `items.php`
2. **Extract Common Sections**:
   - To avoid repeating the sidebar code on every page, copy the `<aside class="sidebar">...</aside>` code out of `dashboard.php` and paste it into a new file named `sidebar.php` inside a subfolder (e.g., `views/dashboard/sidebar.php`).
   - Use PHP's `include` statement to load the sidebar dynamically:
     ```php
     <?php include 'views/dashboard/sidebar.php'; ?>
     ```

---

## Step 3: Create the MySQL Database
You need a database to store users and items:

1. Open **phpMyAdmin** (usually `http://localhost/phpmyadmin`).
2. Create a new database named `academy_db`.
3. Run the following SQL code to create your tables:

```sql
-- 1. Create a table for users (to login)
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL
);

-- 2. Create a table for items
CREATE TABLE items (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    category VARCHAR(100) NOT NULL,
    status ENUM('Active', 'Inactive') DEFAULT 'Active'
);

-- 3. Insert a demo user (password is 'password123')
INSERT INTO users (name, email, password) 
VALUES ('John Doe', 'john@example.com', 'password123');
```

---

## Step 4: Connect PHP to the Database
Create a database connection file to connect your PHP code to the MySQL server:

1. Create a folder named `config/` and create `config.php` inside it:
   ```php
   <?php
   define('DB_HOST', '127.0.0.1');
   define('DB_NAME', 'academy_db');
   define('DB_USER', 'root');
   define('DB_PASS', ''); // default password is empty in XAMPP
   ```
2. Create a file named `db.php` in the root of your project:
   ```php
   <?php
   require_once __DIR__ . '/config/config.php';

   try {
       $dsn = "mysql:host=" . DB_HOST . ";dbname=" . DB_NAME . ";charset=utf8mb4";
       $pdo = new PDO($dsn, DB_USER, DB_PASS);
       $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
       $pdo->setAttribute(PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC);
   } catch (PDOException $e) {
       die("Connection failed: " . $e->getMessage());
   }
   ```

---

## Step 5: Implement Login with PHP Sessions
Secure your pages so unauthenticated users cannot access them:

### A. In `login.php`
1. At the very top of the file, start the session:
   ```php
   <?php
   session_start();
   require_once 'db.php';
   ```
2. Handle the login submission:
   ```php
   if ($_SERVER['REQUEST_METHOD'] === 'POST') {
       $email = $_POST['email'];
       $password = $_POST['password'];

       // Query database
       $stmt = $pdo->prepare("SELECT * FROM users WHERE email = ?");
       $stmt->execute([$email]);
       $user = $stmt->fetch();

       if ($user && $password === $user['password']) {
           // Store info in session
           $_SESSION['user_id'] = $user['id'];
           $_SESSION['user_name'] = $user['name'];
           
           header("Location: dashboard.php");
           exit();
       } else {
           $error_msg = "Invalid email or password.";
       }
   }
   ```
3. Update the HTML form tag:
   ```html
   <form action="login.php" method="POST" class="login-form">
   ```

### B. Protect `dashboard.php` and `items.php`
Add this check at the very top of protected pages:
```php
<?php
session_start();
if (!isset($_SESSION['user_id'])) {
    header("Location: login.php");
    exit();
}
?>
```

### C. Implement Logout
To log out, destroy the session. Add a route or check in `login.php`:
```php
if (isset($_GET['action']) && $_GET['action'] === 'logout') {
    session_destroy();
    header("Location: login.php?success=Logged+out");
    exit();
}
```
Update your sidebar's Logout link:
```html
<a href="login.php?action=logout" class="btn btn-secondary">Logout</a>
```

---

## Step 6: Implement CRUD Operations
In `items.php`, retrieve, create, update, and delete items from your database:

### Read (Select)
Replace the hardcoded table rows with a loop that reads database records:
```php
<?php
$stmt = $pdo->query("SELECT * FROM items ORDER BY id DESC");
$items = $stmt->fetchAll();
?>

<!-- Loop through array to output rows -->
<?php foreach ($items as $item): ?>
    <tr>
        <td><?= htmlspecialchars($item['id']) ?></td>
        <td><?= htmlspecialchars($item['name']) ?></td>
        <td><?= htmlspecialchars($item['category']) ?></td>
        <td><?= htmlspecialchars($item['status']) ?></td>
        <td>
             <!-- Edit & Delete buttons -->
        </td>
    </tr>
<?php endforeach; ?>
```

### Create (Insert)
Process the form submission when a user adds a new item:
```php
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'create') {
    $name = $_POST['name'];
    $category = $_POST['category'];
    $status = $_POST['status'];

    $stmt = $pdo->prepare("INSERT INTO items (name, category, status) VALUES (?, ?, ?)");
    $stmt->execute([$name, $category, $status]);
    
    header("Location: items.php?success=Item+Added");
    exit();
}
```

### Update (Edit)
Use JavaScript to populate the edit modal fields (using the `onclick` handler), then execute the SQL UPDATE command on submission:
```php
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'update') {
    $id = $_POST['id'];
    $name = $_POST['name'];
    $category = $_POST['category'];
    $status = $_POST['status'];

    $stmt = $pdo->prepare("UPDATE items SET name = ?, category = ?, status = ? WHERE id = ?");
    $stmt->execute([$name, $category, $status, $id]);

    header("Location: items.php?success=Item+Updated");
    exit();
}
```

### Delete
Handle the delete operation via form POST request:
```php
if ($_SERVER['REQUEST_METHOD'] === 'POST' && isset($_POST['action']) && $_POST['action'] === 'delete') {
    $id = $_POST['id'];

    $stmt = $pdo->prepare("DELETE FROM items WHERE id = ?");
    $stmt->execute([$id]);

    header("Location: items.php?success=Item+Deleted");
    exit();
}
```

---

## Helpful Tips for Beginners
- **Always Sanitize Output**: Use `htmlspecialchars()` whenever you output database values to HTML to prevent XSS vulnerability attacks.
- **Start Sessions First**: `session_start()` must be the very first line of your PHP script, before outputting any HTML content.
- **Prepare Statements**: Use `$pdo->prepare()` with placeholder question marks (`?`) instead of concatenating variables directly into queries to prevent SQL injections.
