# Electricity Billing System

A desktop-based Electricity Billing System built using Java Swing and JDBC.  
The application allows administrators to manage customers, calculate electricity bills, and view previous billing details through a graphical user interface.

## Features

- **User Authentication**
  - Login screen for secure access.

- **Customer Management**
  - Add new customers with details such as name, meter number, address, state, city, email, and phone.
  - View customer details in a tabular format.
  - Print customer details.

- **Billing**
  - Calculate monthly electricity bills based on units consumed.
  - Store bill details (meter number, units, month, amount) in a MySQL database.
  - Generate detailed electricity bills for a selected customer and month.
  - View previous bills for a customer.

- **Utilities**
  - Open Notepad, Calculator, and a web browser directly from the main application.
  - Open an online electricity bill payment page inside the application.

- **Splash & Main Dashboard**
  - Splash screen on startup.
  - Main dashboard with menu options for all major operations.

## Technologies Used

- **Language**: Java (JDK 8 or later)
- **GUI**: Java Swing / AWT
- **Database**: MySQL
- **Database Connectivity**: JDBC

## Database Structure

The MySQL database (for example, named `ebs`) is expected to have at least the following tables:

- **login**  
  - `username`, `password`

- **emp** (customer information)  
  - `name`, `meter_number`, `address`, `state`, `city`, `email`, `phone`

- **bill**  
  - `meter_number`, `units`, `month`, `amount`

- **tax**  
  - `meter_location`, `meter_type`, `phase_code`, `bill_type`, `days`,  
    `meter_rent`, `mcb_rent`, `service_rent`, `gst`

> Adjust column names and types as needed to match your actual database schema.

## Setup and Run

1. **Import the project into your IDE**  
   Recommended: IntelliJ IDEA, Eclipse, or NetBeans.

2. **Configure the MySQL database**
   - Create a database (for example, `ebs`).
   - Create the `login`, `emp`, `bill`, and `tax` tables as described above.
   - Insert at least one user record into the `login` table for testing.

3. **Add the MySQL JDBC driver**
   - Download the MySQL Connector/J JAR.
   - Add it to your project’s classpath / module dependencies.

4. **Update database connection settings**
   - Open `src/conn.java`.
   - Update:
     - JDBC URL (database name / port if needed)
     - Username
     - Password

5. **Ensure resources are available**
   - Check that the `images` folder is on the classpath so all icons and background images load correctly.

6. **Run the application**
   - Run `splash.java` to start with the splash screen, which then opens the login window.
   - Alternatively, run `login.java` or `Project.java` directly from your IDE.

## Notes

- The billing formula and charges are hardcoded for demonstration purposes and can be adjusted in the billing logic classes.
- For better security in a real application, consider:
  - Using prepared statements instead of string concatenation for SQL.
  - Hashing and salting passwords instead of storing plain-text passwords.
  - Adding input validation and more detailed error handling.