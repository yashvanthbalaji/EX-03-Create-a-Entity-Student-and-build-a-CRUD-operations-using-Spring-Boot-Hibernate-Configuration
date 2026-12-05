# Exp 03 - Student Entity and CRUD Operations using Spring Boot Hibernate

## Name: BALAJI A
## Register Number: 212223040023

## AIM

To develop a Spring Boot application that performs **CRUD (Create, Read, Update, Delete)** operations on a `Student` entity using **Spring Data JPA (Hibernate)** with an **H2 in-memory database**.

---

## ALGORITHM

 1\. Start the process.

2\. Create a new Spring Boot project using IntelliJ IDEA or Spring Initializr.

3\. Add the required dependencies: Spring Web, Spring Data JPA, H2 Database or MySQL Driver, and Spring Boot DevTools.

4\. Open the `application.properties` file and configure the database connection details.

5\. Enable Hibernate automatic table creation or updating using `spring.jpa.hibernate.ddl-auto=update`.

6\. Create a `Student` entity class and annotate it with `@Entity`.

7\. Define the student fields such as `id`, `name`, `department`, and `age`.

8\. Use `@Id` and `@GeneratedValue` annotations to define the primary key.

9\. Create a `StudentRepository` interface and extend `JpaRepository<Student, Long>` to perform CRUD operations.

10\. Create a `StudentController` class and annotate it with `@RestController`.

11\. Map the controller to the `/students` endpoint using `@RequestMapping`.

12\. Implement the following REST API operations:

- **POST&#x20;**`/students` – Add a new student.
- **GET&#x20;**`/students` – Retrieve all students.
- **GET&#x20;**`/students/{id}` – Retrieve a student by ID.
- **PUT&#x20;**`/students/{id}` – Update student details.
- **DELETE&#x20;**`/students/{id}` – Delete a student by ID.

13\. Run the Spring Boot application and verify that it starts successfully.

14\. Open Postman and test all the CRUD operations using the corresponding HTTP methods and URLs.

15\. Verify the inserted, retrieved, updated, and deleted student records in the database.

16\. Stop the application.

17\. End the process.

# PROGRAM CODE

## 1. pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.1.2</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>student-crud</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <name>Student CRUD</name>
    <description>Spring Boot Student CRUD Application</description>

    <dependencies>

        <!-- Spring Boot Web -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Spring Boot JPA -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <!-- H2 Database (In-memory) -->
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>

            <!-- Spring Boot Maven Plugin -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>

        </plugins>
    </build>

</project>
```

---

## 2. application.properties

```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update

spring.h2.console.enabled=true
```

---

## 3. Student.java

**Entity Class**

```java
package com.example.demo.model;

import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
    private String department;
    private int age;

    // Getters and Setters

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getDepartment() {
        return department;
    }

    public void setDepartment(String department) {
        this.department = department;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }
}
```

---

## 4. StudentRepository.java

**Repository Interface**

```java
package com.example.demo.repository;

import com.example.demo.model.Student;
import org.springframework.data.jpa.repository.JpaRepository;

public interface StudentRepository extends JpaRepository<Student, Long> {
}
```

---

## 5. StudentController.java

**REST Controller**

```java
package com.example.demo.controller;

import com.example.demo.model.Student;
import com.example.demo.repository.StudentRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;
import java.util.Optional;

@RestController
@RequestMapping("/students")
public class StudentController {

    @Autowired
    private StudentRepository studentRepository;

    // Create
    @PostMapping
    public Student addStudent(@RequestBody Student student) {
        return studentRepository.save(student);
    }

    // Read All
    @GetMapping
    public List<Student> getAllStudents() {
        return studentRepository.findAll();
    }

    // Read One
    @GetMapping("/{id}")
    public Optional<Student> getStudent(@PathVariable Long id) {
        return studentRepository.findById(id);
    }

    // Update
    @PutMapping("/{id}")
    public Student updateStudent(
            @PathVariable Long id,
            @RequestBody Student studentDetails) {

        Student student = studentRepository.findById(id).orElseThrow();

        student.setName(studentDetails.getName());
        student.setAge(studentDetails.getAge());
        student.setDepartment(studentDetails.getDepartment());

        return studentRepository.save(student);
    }

    // Delete
    @DeleteMapping("/{id}")
    public String deleteStudent(@PathVariable Long id) {

        studentRepository.deleteById(id);

        return "Student with ID " + id + " deleted successfully!";
    }
}
```

---

## 6. DemoApplication.java

**Main Application Class**

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Output:

### POST /students/data

<img width="1357" height="680" alt="image" src="https://github.com/user-attachments/assets/3fcdaa78-5e00-444d-aeb5-584850af55aa" />


### GET /students

<img width="1362" height="693" alt="image" src="https://github.com/user-attachments/assets/fef58cc8-22f2-45da-b6c5-5891437cd437" />

### GET /students/:id

<img width="1362" height="693" alt="image" src="https://github.com/user-attachments/assets/ada11012-b31f-499d-a73f-6dac8f497978" />

### PUT /students/:id

<img width="1362" height="692" alt="image" src="https://github.com/user-attachments/assets/04b23841-82a1-4f2c-b207-1a84c0ff8a3f" />

### DELETE /students/:id

<img width="1352" height="672" alt="image" src="https://github.com/user-attachments/assets/85430196-be74-4048-97eb-09b92d17c606" />


### Result:
Thus, The program to develop a Spring Boot application that performs CRUD (Create, Read, Update, Delete) operations on a Student entity using Spring Data JPA (Hibernate) is executed successfully. 
