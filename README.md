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

- **Language:** Java
- **Backend Framework:** Spring Boot
- **Database:** MySQL

Oneiric/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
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
