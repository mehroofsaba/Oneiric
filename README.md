# Oneiric

*A little space to put your thoughts.*

Oneiric is a personal journaling application built around the idea of having a private space to write, reflect, and keep pieces of your day. It brings together journaling, personal organization, and a calm, distraction-free experience.

## Features

- User registration and login
- Create, edit, and manage journal entries
- Save favorite entries
- Move unwanted entries to trash
- Upload images to journal entries
- Track moods and view journaling statistics
- A personal space designed for reflection

## How Oneiric Works

Oneiric provides a private space where users can record their thoughts and revisit their experiences. Users can manage their journal entries, organize favorites, and explore their journaling activity through mood history and statistics.

## Tech Stack

Oneiric is built using:

- **Language:** Java 17
- **Backend Framework:** Spring Boot
- **Frontend:** Thymeleaf, HTML, CSS, JavaScript
- **Database:** MySQL
- **Data Persistence:** Spring Data JPA, Hibernate
- **Security:** Spring Security
- **HTML Parsing:** Jsoup
- **Build Tool:** Apache Maven

## Project Structure

The project follows a standard Spring Boot application structure:

```text
Oneiric/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/oneiric/oneiric/
│   │   │       ├── controller/
│   │   │       ├── model/
│   │   │       ├── repository/
│   │   │       ├── service/
│   │   │       └── config/
│   │   └── resources/
│   │       ├── static/
│   │       ├── templates/
│   │       └── application.properties
│   └── test/
├── uploads/
├── pom.xml
└── README.md

## Installation and Setup

### Prerequisites

Make sure you have the following installed:

- Java 17 or later
- Apache Maven
- MySQL Server
- Git

### 1. Clone the repository

```bash
git clone https://github.com/mehroofsaba/Oneiric.git
cd Oneiric
```

### 2. Create the database

Open MySQL and execute:

```sql
CREATE DATABASE oneiric;
```

### 3. Configure database credentials

The application uses environment variables for its database configuration:

- `MYSQLHOST` — MySQL host
- `MYSQLPORT` — MySQL port
- `MYSQLDATABASE` — Database name
- `MYSQLUSER` — MySQL username
- `MYSQLPASSWORD` — MySQL password

Configure these variables with your local MySQL credentials before starting the application.

### 4. Run the application

From the project root, execute:

```bash
mvn spring-boot:run
```

### 5. Open Oneiric

Once the application starts, visit:

```text
http://localhost:8080
```

## Using Oneiric

Once Oneiric is running, users can follow a simple journey through their personal journaling space.

### 1. Create an Account or Log In

New users can create an account through the registration page. Existing users can log in using their credentials to access their personal chamber.

### 2. Enter Your Chamber

After logging in, users arrive at their personal chamber. It provides an overview of their journaling activity, including their total number of entries, current journaling streak, and most-used mood.

The chamber also includes an **On This Day** section, which brings back entries written on the same date in previous years.

### 3. Create a Journal Entry

Users can create a new entry by adding a title and writing their thoughts. Each entry can also include:

- A mood to describe how they are feeling.
- Tags to organize their thoughts into categories.
- Images uploaded directly into the entry.

### 4. Organize and Manage Entries

The Entries section brings all saved journal entries together. Users can search and filter entries, edit existing content, and mark important entries as favourites.

Entries that are no longer needed can be moved to the Trash instead of being immediately deleted.

### 5. Favorites and Trash

The Favorites section keeps bookmarked entries easy to find.

The Trash section stores deleted entries for up to 30 days. Users can restore entries or permanently delete individual entries. They can also empty the entire trash.

### 6. Explore Mood History

Oneiric includes a Mood History page that displays mood records from the last 30 days. Users can revisit their recent moods and see the journal entries associated with them.

### 7. Personalize the Experience

Users can switch between the available visual themes to change the appearance of their journaling space.
