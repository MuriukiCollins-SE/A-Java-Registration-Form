# Registration Form Application

A Java Swing-based desktop application for user registration with SQLite database integration. This application provides a user-friendly GUI for collecting user information and displaying saved records in a table format.

## About This Project

### What Is This Project?

The **Registration Form Application** is a desktop-based user registration system built entirely in Java. It demonstrates core concepts in Java development including:

- **GUI Development** using Java Swing for creating an interactive, cross-platform graphical interface
- **Database Management** with SQLite for persistent data storage
- **Event Handling** for form submissions and user interactions
- **JDBC (Java Database Connectivity)** for communicating between Java and the database
- **Data Display** using JTable for viewing stored records in a tabular format

### Purpose & Use Cases

This application is designed for scenarios where you need to:

1. **Collect User Information** – Register new users with personal details (name, mobile, gender, DOB, address)
2. **Store Data Permanently** – Save all registrations to a local SQLite database that persists even after the application closes
3. **View Records** – Instantly display all registered users in a table format within the same application window
4. **Validate Input** – Ensure users accept terms before submission to maintain data quality
5. **Educational Learning** – Understand how to build complete Java applications with:
   - Swing GUI components (JFrame, JTextField, JTable, JButton, etc.)
   - Database operations (CREATE TABLE, INSERT, SELECT queries)
   - JDBC driver integration (SQLite)
   - Real-time UI updates from database changes

### Real-World Applications

Similar systems are used in:
- **Event Registration** – Conferences, webinars, competitions
- **School/College Enrollment** – Student admission and registration forms
- **HR Systems** – Employee registration and onboarding
- **Membership Programs** – Customer sign-ups with data storage
- **Surveys & Forms** – Data collection with local database persistence

### Technical Architecture

```
User Input (Swing GUI)
         ↓
Form Validation (Check Terms & Conditions)
         ↓
Java Application (RegistrationForm.java)
         ↓
JDBC Driver (sqlite-jdbc.jar)
         ↓
SQLite Database (registration.db)
         ↓
Data Retrieved & Displayed in JTable
```

### Why SQLite?

- **Lightweight** – No server required; embedded in the application
- **File-Based** – All data stored in a single portable `.db` file
- **No Installation** – Batteries included; works out of the box
- **Perfect for Desktop Apps** – Ideal for standalone applications
- **SQL Compliant** – Standard SQL queries work as expected

### Who Should Use This?

- **Students** learning Java Swing and databases
- **Developers** prototyping desktop applications
- **Teams** needing a simple registration tool for local use
- **Anyone** wanting a lightweight, dependency-free registration system

## Features

- **User Registration Form** – Intuitive GUI with the following fields:
  - Name (text input)
  - Mobile number (text input)
  - Gender (radio buttons: Male/Female)
  - Date of Birth (dropdown selectors for day, month, year)
  - Address (multi-line text area)
  - Terms & Conditions acceptance (checkbox)

- **Data Persistence** – All submitted records are automatically saved to an SQLite database (`registration.db`)

- **Live Data Display** – A JTable on the right side displays all registered users in real-time:
  - Updates automatically after each successful submission
  - Shows columns: Name, Mobile, Gender, DOB, Address

- **Input Validation** – Form ensures users accept Terms & Conditions before submission

- **Reset Functionality** – Clear form button to reset all fields for the next registration

## Project Structure

```
Java-CAT3/
├── RegistrationForm.java         # Main application source code
├── RegistrationForm.class        # Compiled bytecode
├── registration.db               # SQLite database (created at runtime)
├── sqlite-jdbc.jar               # SQLite JDBC driver
├── slf4j-api-1.7.36.jar          # SLF4J API (logging)
├── slf4j-simple-1.7.36.jar       # SLF4J simple implementation
├── README.md                      # This file
└── .gitignore                     # Git ignore rules
```

## System Requirements

- **Java**: JDK 8 or higher (Java Runtime Environment 8+)
- **Operating System**: Windows, macOS, or Linux
- **Dependencies**:
  - sqlite-jdbc-3.45.2.0.jar (or sqlite-jdbc.jar)
  - slf4j-api-1.7.36.jar
  - slf4j-simple-1.7.36.jar
- **Optional**: sqlite3 command-line tool (for viewing database directly)

## Installation & Setup

### Step 1: Verify Prerequisites

Ensure Java is installed on your system:

```bash
java -version
```

You should see Java 8 or higher. If not, download and install from [oracle.com/java](https://www.oracle.com/java/) or use your package manager.

### Step 2: Navigate to Project Directory

Open a terminal and go to the project folder:

```bash
cd /path/to/Java-CAT3
```

Replace `/path/to/Java-CAT3` with the actual path to your project.

### Step 3: Verify Dependencies

Ensure all required JAR files are present in the project directory:

```bash
ls -la *.jar
```

You should see:
- `sqlite-jdbc.jar` (or `sqlite-jdbc-3.45.2.0.jar`)
- `slf4j-api-1.7.36.jar`
- `slf4j-simple-1.7.36.jar`

**If any JAR files are missing**, download them using:

```bash
# Download SQLite JDBC driver (if not present)
wget -O sqlite-jdbc.jar https://repo1.maven.org/maven2/org/sqlite/sqlite-jdbc/3.45.2.0/sqlite-jdbc-3.45.2.0.jar

# Download SLF4J API
wget -O slf4j-api-1.7.36.jar https://repo1.maven.org/maven2/org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar

# Download SLF4J Simple implementation
wget -O slf4j-simple-1.7.36.jar https://repo1.maven.org/maven2/org/slf4j/slf4j-simple/1.7.36/slf4j-simple-1.7.36.jar
```

### Step 4: Compile the Source Code

Compile `RegistrationForm.java` with the SQLite driver on the classpath:

```bash
javac -cp ".:sqlite-jdbc.jar" RegistrationForm.java
```

**Note for Windows users**: Replace `:` with `;`
```bash
javac -cp ".;sqlite-jdbc.jar" RegistrationForm.java
```

You should see no errors. A new file `RegistrationForm.class` will be created.

## Running the Application

### Basic Execution

Run the compiled application with all required JAR files on the classpath:

```bash
java -cp ".:sqlite-jdbc.jar:slf4j-api-1.7.36.jar:slf4j-simple-1.7.36.jar" RegistrationForm
```

**Note for Windows users**: Replace `:` with `;`
```bash
java -cp ".;sqlite-jdbc.jar;slf4j-api-1.7.36.jar;slf4j-simple-1.7.36.jar" RegistrationForm
```

### Alternative: Using lib/ Directory (Convenient for Multiple JARs)

If you prefer to organize JAR files, create a `lib/` directory and place all JAR files there:

```bash
mkdir -p lib
mv sqlite-jdbc.jar slf4j-*.jar lib/
javac -cp ".:lib/*" RegistrationForm.java
java -cp ".:lib/*" RegistrationForm
```

### Expected Behavior

1. **GUI Window Opens** – A Swing window titled "Registration Form" appears with:
   - Input fields on the left (Name, Mobile, etc.)
   - A data table on the right showing existing records

2. **Fill the Form** – Enter your details:
   - Name and Mobile (text)
   - Gender (select Male or Female)
   - DOB (select day, month, year from dropdowns)
   - Address (multi-line text)
   - Check "Accept Terms & Conditions"

3. **Click Submit** – After submission:
   - A success dialog appears: "Saved successfully!"
   - The JTable automatically refreshes and displays the new record
   - The form fields are retained (not auto-cleared)

4. **View Data** – The table displays all saved records in real-time

5. **Reset** – Click the Reset button to clear all form fields for the next registration

## Viewing the Database

### Using SQLite Command Line

View all registered users:

```bash
sqlite3 registration.db "SELECT id, name, mobile, gender, dob, address FROM users;"
```

Interactive exploration:

```bash
sqlite3 registration.db
sqlite> .headers on
sqlite> .mode column
sqlite> SELECT * FROM users;
sqlite> SELECT COUNT(*) FROM users;
sqlite> .quit
```

### Using GUI Database Browser (Optional)

Install and open SQLite Browser:

```bash
sudo apt install sqlitebrowser -y    # Linux
brew install sqlitebrowser           # macOS
sqlitebrowser registration.db
```

Or download from [sqlitebrowser.org](https://sqlitebrowser.org/)

### Export Data to CSV

```bash
sqlite3 -header -csv registration.db "SELECT * FROM users;" > users.csv
```

## Troubleshooting

### Error: "Could not find or load main class RegistrationForm"

**Cause**: The compiled `RegistrationForm.class` is not in the current directory or the classpath is missing `.`

**Solution**:
- Verify `RegistrationForm.class` exists in the current directory:
  ```bash
  ls -la RegistrationForm.class
  ```
- Always include `.` (current directory) in the classpath:
  ```bash
  java -cp ".:sqlite-jdbc.jar:slf4j-api-1.7.36.jar:slf4j-simple-1.7.36.jar" RegistrationForm
  ```

### Error: "NoClassDefFoundError: org/slf4j/LoggerFactory"

**Cause**: SLF4J JAR files are missing from the classpath

**Solution**:
- Ensure `slf4j-api-1.7.36.jar` and `slf4j-simple-1.7.36.jar` are present
- Include them in the classpath (see Running the Application section above)

### Error: "Compilation Error" after editing the source

**Cause**: Syntax errors in the Java code

**Solution**:
- Review the compilation error messages
- Fix the issues in `RegistrationForm.java`
- Re-compile:
  ```bash
  javac -cp ".:sqlite-jdbc.jar" RegistrationForm.java
  ```

### GUI Window Opens But No Data Appears in Table

**Possible Causes**:
1. Database hasn't been created yet (first run)
2. No records have been submitted
3. The database file is in a different location

**Solution**:
- Submit at least one registration form entry
- Verify the database file exists:
  ```bash
  ls -la registration.db
  ```
- Query the database directly to check data:
  ```bash
  sqlite3 registration.db "SELECT COUNT(*) FROM users;"
  ```

### On Linux/Mac: "Permission Denied" Errors

**Cause**: JAR files may not have read permissions

**Solution**:
```bash
chmod +r *.jar
```

## Database Schema

The SQLite database contains a single table `users`:

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT,
    mobile TEXT,
    gender TEXT,
    dob TEXT,
    address TEXT
);
```

### Column Descriptions:
- `id` – Unique identifier (auto-incremented)
- `name` – User's full name
- `mobile` – Phone number
- `gender` – "Male" or "Female"
- `dob` – Date of Birth (format: "DD MMM YYYY", e.g., "15 Jan 1990")
- `address` – Full address

## File Descriptions

| File | Purpose |
|------|---------|
| `RegistrationForm.java` | Main source code (GUI + Database logic) |
| `RegistrationForm.class` | Compiled bytecode (auto-generated) |
| `registration.db` | SQLite database (auto-created on first run) |
| `sqlite-jdbc.jar` | JDBC driver for SQLite |
| `slf4j-api-1.7.36.jar` | Logging API |
| `slf4j-simple-1.7.36.jar` | Logging implementation |
| `.gitignore` | Git ignore rules (excludes .class, .db, logs, IDE files) |
| `README.md` | This documentation |

## Notes

- The database file (`registration.db`) is created automatically in the project directory on the first run
- All data is persisted to disk; closing and reopening the app will retain all records
- The application uses prepared statements to prevent SQL injection
- The `.gitignore` file ensures compiled classes and database files are not committed to version control

## License

This project is provided as-is for educational purposes.

## Support

If you encounter issues:
1. Verify all JAR files are present in the project directory
2. Check that Java is properly installed and configured
3. Ensure the classpath separator is correct for your OS (`:` for Linux/Mac, `;` for Windows)
4. Review the console output for detailed error messages
5. Consult the Troubleshooting section above
