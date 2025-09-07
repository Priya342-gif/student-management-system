# Student Management System

A web-based **Student Management System** built using **Spring Boot**, **RESTful APIs**, and **MySQL** as the database.  
This project allows you to **add students** (based on Name, Email, and Course) and also **view/manage student details** easily.
project description 
Student Management Project is a Spring Boot application designed to manage student data efficiently. It allows users to add, view,
and list students, demonstrating basic CRUD operations and RESTful API design. 
The project uses MySQL for persistent storage and follows a clean, organized structure. It is currently a work in progress and
aims to simplify student data handling for educational institutions.


## 🚀 Features
- Add a new student with **Name, Email, and Course**
- View all registered students
- Update student details
- RESTful API integration for backend operations
- Simple and responsive frontend with **HTML, CSS, and JavaScript**

---

## 🛠️ Tech Stack
- **Backend:** Java, Spring Boot, RESTful APIs  
- **Frontend:** HTML, CSS, JavaScript  
- **Database:** MySQL  
- **Build Tool:** Maven  

---

## 📂 Project Structure
```
student-management-system/
 ├── src/main/java/...       # Java source code (controllers, services, entities)
 ├── src/main/resources/...  # Application properties, static files, templates
 ├── pom.xml                 # Maven build configuration
 └── README.md               # Project documentation
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository
```bash
git clone https://github.com/Priya342-gif/student-management-system.git
cd student-management-system
```

### 2️⃣ Configure the database
- Create a MySQL database (e.g., `student_db`)
- Update **`src/main/resources/application.properties`**:
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update
```

### 3️⃣ Build and Run the project
```bash
mvn spring-boot:run
```

### 4️⃣ Access the application
- **API Endpoints:**
  - `GET /students` → Get all students  
  - `POST /students` → Add new student  
  - `PUT /students/{id}` → Update student  
  - `DELETE /students/{id}` → Delete student  

- **Frontend:** Open [http://localhost:8080](http://localhost:8080) in your browser

---

## 📊 API Documentation (Sample)
| Method | Endpoint        | Description          | Request Body Example |
|--------|----------------|----------------------|-----------------------|
| GET    | `/students`     | Fetch all students  | – |
| POST   | `/students`     | Add a student       | `{ "name": "Priya", "email": "priya@mail.com", "course": "Java" }` |
| PUT    | `/students/1`   | Update a student    | `{ "name": "Priya Chauhan", "email": "priya@mail.com", "course": "Spring Boot" }` |
| DELETE | `/students/1`   | Delete a student    | – |

---

## 📸 Screenshots (Optional)



---

## 🤝 Contributing
Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📜 License
This project is licensed under the MIT License.
