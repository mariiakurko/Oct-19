# Property Management System

## Project Description

This is a Java Property Management System that I created for my Data Management System (DMS) project at Valencia College.

The application uses a graphical user interface (GUI) built with Java Swing and an SQLite database to store property and guest reservation information.

The main purpose of this project is to help property managers organize their properties, manage guest reservations, and keep information updated in one place.

## Features

**Property Management**
- Display all properties in a table.
- Add new properties to the database.
- Update existing property information.
- Remove properties that do not have reservations.
- Prevent duplicate Property IDs.
- Validate property information before saving.

**Reservation Management**
- Create guest reservations.
- Display all reservations in the main table.
- Update existing reservations.
- Delete reservations with confirmation.
- Automatically calculate the number of nights and total reservation cost.
- Prevent overlapping reservations for the same property.
- Allow same-day check-out and check-in.
- Prevent reservations for unavailable properties.

**Additional Features**
- Automatically connect to the SQLite database when the application starts.
- Switch between property and reservation tables.
- Display error and confirmation messages.
- Save all changes directly to SQLite.
- Keep records saved after closing and reopening the application.

## Technologies Used

- Java 21
- Java Swing for the graphical user interface
- SQLite for database storage
- SQLite JDBC driver
- JUnit 5 for automated testing
- Visual Studio Code for development
- Git and GitHub for version control

## How to Run the Project

1. Install Java 21.
2. Download the project from GitHub and extract the ZIP file.
3. Open the `PMS_Final_Submission` folder.
4. Make sure the `PropertyManagementSystem` and `lib` folders are in the same location.
5. Open Terminal and navigate to the application folder:

   `cd PropertyManagementSystem`

6. Run the application:

   `java -jar PropertyManagementSystem.jar`

7. The Property Management System window will open and automatically connect to the SQLite database.
8. Properties will appear in the main table. Click **Display Reservations** to view guest bookings.

**Important:** Keep the `PropertyManagementSystem` and `lib` folders in their original relative locations. The application requires the SQLite JDBC driver from the `lib` folder.

The application can be launched through Terminal even if your operating system does not support opening the JAR by double-clicking it.

## Database

The project includes a sample SQLite database named `properties.db`, containing more than 20 property records.

The database stores property information and guest reservations.

When a property or reservation is added, updated, or deleted, the change is saved directly to SQLite.

The application automatically loads the database when it starts.

## Input Validation

The application validates user input to prevent incorrect information from being saved.

Examples include:

- Rejecting empty or duplicate Property IDs.
- Rejecting negative or zero nightly rates.
- Allowing no more than two decimal places for nightly rates.
- Rejecting invalid bedroom counts.
- Requiring property addresses and owner names.
- Requiring guest names and valid Property IDs.
- Rejecting invalid reservation date formats.
- Requiring check-out dates to be after check-in dates.
- Preventing overlapping guest reservations.
- Preventing deletion of properties with existing reservations.
- Preventing reservations for unavailable properties.

The program displays error messages instead of closing when invalid information is entered.

## Testing

I tested the application using manual testing and JUnit automated tests.

**Manual Testing**

I tested all four CRUD operations (Create, Read, Update, and Delete) for properties and reservations.

I also tested input validation, reservation date conflicts, automatic database connection, and database persistence after restarting the application.

**JUnit Testing**

I created 10 automated tests using JUnit 5.

These tests cover:
- Adding properties.
- Updating properties.
- Removing properties.
- Duplicate property detection.
- Invalid property updates and removals.
- Loading property records from a file.
- Handling missing files.
- Creating guest reservations.
- Preventing overlapping reservations.

**JUnit Results:**
- 10 tests executed.
- 10 tests passed.
- 0 tests failed.

These results confirm that the tested property management functions and business rules work as expected.

## Project Files

- `PropertyManagementSystem/src/` — Java source code
- `PropertyManagementSystem/test/` — JUnit test files
- `PropertyManagementSystem/properties.db` — SQLite database
- `PropertyManagementSystem/properties.txt` — Sample property records
- `PropertyManagementSystem/PropertyManagementSystem.jar` — Executable application
- `PropertyManagementSystem/driver-manifest.txt` — JAR configuration
- `lib/` — SQLite JDBC driver and JUnit testing library

## Development Process

I developed this project in several phases.

1. **Program Logic:** Created Java classes and implemented basic property management operations.
2. **Unit Testing:** Used JUnit to test the main functions and handle errors.
3. **Graphical User Interface:** Created a Java Swing interface with buttons, tables, and input forms.
4. **Database Integration:** Connected the application to SQLite using JDBC and added persistent storage.
5. **Final Improvements:** Added reservation management, automatic database connection, additional validation, and GUI improvements.

Throughout development, I tested the application, fixed errors, and improved the interface to make it easier to use.

## Author

Mariia Svereniak

Data Management System (DMS) Project  
Valencia College