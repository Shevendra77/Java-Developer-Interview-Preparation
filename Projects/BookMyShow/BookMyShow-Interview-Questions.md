<h1 align="center">🎬 BookMyShow – Technical Interview Preparation</h1>

<p align="center">
  <b>Project-Based Interview Preparation</b>
  <br/>
  Java Backend Developer | Technical Documentation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk" alt="Java 21"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-4-brightgreen?logo=springboot" alt="Spring Boot 4"/>
  <img src="https://img.shields.io/badge/MySQL-Database-blue?logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/Razorpay-Payments-0C2451" alt="Razorpay"/>
  <img src="https://img.shields.io/badge/Status-In%20Progress-yellow" alt="Status"/>
</p>

---

## Project Snapshot

| | |
|---|---|
| **Project** | BookMyShow – Movie Ticket Booking System |
| **Role** | Backend Developer |
| **Stack** | Java 21, Spring Boot 4, Spring Data JPA, Hibernate, MySQL |
| **Integrations** | Razorpay, Email notifications, QR code generation |
| **Highlight** | Custom load balancer across multiple backend instances |
| **Last Updated** | December 2026 |

---

## Q1. Explain your BookMyShow Project.

**Answer:**

### Project Overview

My project is a movie ticket booking system inspired by BookMyShow. It is a full-stack web application developed using Java, Spring Boot, MySQL, Hibernate, REST APIs, and Razorpay.

The main objective of this project is to allow users to browse movies, select theaters and showtimes, book seats, and make online payments.

### Workflow

First, users register and log in to the application. After authentication, they can select a city, browse available movies, choose a theater and showtime, and view available seats.

When users select their seats and confirm the booking, the backend validates the booking details and checks seat availability. If the seats are available, the system creates a booking with a **PENDING** status and calculates the total ticket price.

### Payment Integration

For online payments, I integrated the Razorpay payment gateway using REST APIs. The backend creates a Razorpay order based on the booking amount.

After successful payment, the frontend sends the **payment ID, order ID, and signature** to the backend. The backend verifies the payment signature using the Razorpay secret key. If verification succeeds, the payment status is updated and the booking is confirmed.

### QR-Based Ticket Validation

I also implemented a QR-based ticket validation feature for administrators. After successful booking, the system generates a QR code ticket and sends a confirmation email to the user.

The admin can scan the QR code using a webcam. The backend validates the booking and changes the ticket status from **CONFIRMED** to **USED**, preventing the same ticket from being reused.

### Learning Outcomes

Through this project, I gained practical experience in:

- Java backend development
- Spring Boot
- REST API development
- Database management
- Payment gateway integration
- Exception handling

Most importantly, I learned how to design and implement the core workflow of a real-world ticket booking application.

---

## Q2. What are the main modules?

**Answer:**

The main modules of my project are:

- User Management
- City Management
- Movie Management
- Theater Management
- Screen Management
- Show Management
- Seat Management
- Booking Management

These modules work together to allow users to browse movies, select theaters and show timings, book seats, and manage their bookings efficiently.

---


## Q3. Why did you choose to develop a BookMyShow application?

**Answer:**

I chose this project because online movie ticket booking involves several important backend concepts, such as:

- Database relationships
- REST API development
- Authentication
- Payment integration
- Booking management

It provided an opportunity to understand how a real-world booking application works and how different backend components interact with each other.

---

## Q4. What is the objective of your project?

**Answer:**

The objective of my project is to provide an online movie ticket booking platform where users can browse movies, select theaters and show timings, book seats, and manage their bookings efficiently.

---

## Q5. What technologies did you use?

**Answer:**

I used the following technologies in my project:

- **Programming Language:** Java
- **Backend Framework:** Spring Boot
- **ORM / Database Access:** Spring Data JPA and Hibernate
- **Database:** MySQL
- **Frontend:** HTML, CSS, and JavaScript

For the frontend, I used HTML, CSS, and JavaScript to build a responsive and user-friendly interface.

---

## Q6. What are the main features of your application?

**Answer:**

The main features of my BookMyShow application are:

1. **Movie and City Management:** Allows users to browse movies and select their preferred city.
2. **Theatre and Screen Management:** Manages theatres, screens, and different screen types.
3. **Show Scheduling:** Displays available movie shows and their timings.
4. **Seat Selection and Booking:** Allows users to select seats and book movie tickets.
5. **User Authentication:** Provides user registration and login functionality.
6. **Online Payment Integration:** Supports online payments through Razorpay.
7. **Booking Cancellation:** Allows users to cancel their bookings.
8. **Email Notifications:** Sends booking-related confirmation emails.
9. **QR Code Generation:** Generates QR codes for booked tickets.
10. **Custom Load Balancing:** Distributes incoming API requests across multiple backend instances using the **Round Robin** algorithm.

These features provide users with a convenient end-to-end movie ticket booking experience.

---

## Q7. Explain your project architecture.

**Answer:**

My BookMyShow project follows a layered architecture consisting of five main layers: Controller, Service, Repository, Entity, and DTO.

- **Controller Layer:** Handles incoming HTTP requests from the client and returns appropriate responses.
- **Service Layer:** Contains the business logic and processes application requests.
- **Repository Layer:** Interacts with the MySQL database using Spring Data JPA.
- **Entity Layer:** Represents database tables and defines their relationships.
- **DTO Layer:** Transfers only the required data between the client and server.

---

## Q9. Explain the booking flow in your BookMyShow project.

**Answer:**

The booking process starts when a user selects a city and browses the available movies. After selecting a movie, the user chooses a theatre, screen, and available showtime.

Next, the user views the seat layout and selects their preferred seats. The application processes the booking request through the backend REST APIs.

After selecting the seats, the user proceeds to payment through the Razorpay payment gateway. Once the payment is successfully verified by the backend, the booking is confirmed.

Finally, the application generates a QR code for the ticket and sends a booking confirmation email to the user.

**The overall booking flow is:**

1. Select city.
2. Browse available movies.
3. Select movie and theatre.
4. Choose screen and showtime.
5. View available seats.
6. Select preferred seats.
7. Initiate payment using Razorpay.
8. Verify payment on the backend.
9. Confirm the booking.
10. Generate the ticket QR code.
11. Send booking confirmation email.

This process provides users with a convenient online movie ticket booking experience.

---

## Q10. How do you prevent two users from booking the same seat at the same time?

**Answer:**

In my BookMyShow application, before booking a seat, the backend checks whether the seat is already booked for the selected show.

If the seat is already booked, the system does not allow another user to book it.

At the database level, we can use a **unique constraint** on the combination of **Show ID** and **Seat ID** to prevent duplicate bookings, along with proper **transaction management**.

For example, if two users try to book seat A10 for the same show, only one booking should succeed.

---

## Q11. What database tables did you create, and what relationships did you use?

**Answer:**

In my BookMyShow project, I created several tables to manage users, movies, theatres, shows, seats, bookings, and payments.

**The main tables include:**

- **User:** Stores user information.
- **Movie:** Stores movie details.
- **City:** Stores city information.
- **Theatre:** Stores theatre details.
- **Screen:** Stores screen information.
- **Seat:** Stores seat details.
- **Show:** Stores movie show timings.
- **Booking:** Stores booking information.
- **Payment:** Stores payment details.

**Relationships Used:**

- **One-to-Many:** One city can have multiple theatres.
- **One-to-Many:** One theatre can have multiple screens.
- **One-to-Many:** One screen can have multiple seats.
- **One-to-Many:** One movie can have multiple shows.
- **One-to-Many:** One user can make multiple bookings.
- **One-to-One:** One booking can have one payment record.

These relationships help maintain data consistency and organize the database efficiently.

---

## Q12. Why did you use DTO in your BookMyShow project? Give an example.

**Answer:**

I used DTO (Data Transfer Object) to transfer only the required data between the client and the backend.

Instead of directly returning Entity objects, I use DTOs to control which data is exposed through REST APIs.

**Example:**

Suppose a User Entity contains:

- User ID
- Name
- Email
- Password

But when displaying user details, the frontend only needs:

- User ID
- Name
- Email

So, I create a `UserDTO` that contains only these three fields and return it through the API.

**Benefits of DTO:**

- Protects sensitive information.
- Avoids exposing unnecessary data.
- Makes API responses clean.
- Separates Entity objects from API responses.

---

## Q13. What APIs did you create in your BookMyShow project?

**Answer:**

In my BookMyShow project, I created REST APIs to handle different operations of the movie ticket booking system.

**The main APIs include:**

1. **User APIs:** User registration and login.
2. **Movie APIs:** Add, update, delete, and fetch movies.
3. **City APIs:** Manage and retrieve available cities.
4. **Theatre APIs:** Manage theatres and screens.
5. **Show APIs:** Create and retrieve movie shows.
6. **Seat APIs:** Fetch available seats for a particular show.
7. **Booking APIs:** Create, view, and cancel bookings.
8. **Payment APIs:** Initiate and verify Razorpay payments.

These APIs handle communication between the frontend and backend using HTTP methods such as GET, POST, PUT, and DELETE.

**Example API endpoints:**

| Method | Endpoint | Purpose |
|--------|----------|---------|
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | User login |
| GET | `/api/movies` | Get all movies |
| GET | `/api/cities` | Get all cities |
| GET | `/api/theatres` | Get theatres |
| GET | `/api/shows` | Get available shows |
| GET | `/api/seats` | Get available seats |
| POST | `/api/bookings` | Create booking |
| DELETE | `/api/bookings/{id}` | Cancel booking |
| POST | `/api/payments` | Initiate payment |

---

## Q15. What challenges did you face while developing your BookMyShow project?

**Answer:**

I faced three main challenges during the development of my BookMyShow project.

### 1. Managing Database Relationships

One of the main challenges was managing relationships between different entities like User, Movie, Show, Seat, and Booking.

I resolved this by using proper JPA relationships such as `@OneToMany`, `@ManyToOne`, and `@OneToOne`, along with careful database design to maintain data consistency and avoid unnecessary duplication.

### 2. CORS Issue

Another challenge was a CORS issue while integrating the frontend with the Spring Boot backend.

I fixed it by configuring CORS in the backend using `@CrossOrigin` and global CORS configuration. This allowed the frontend to communicate with the REST APIs successfully.

### 3. Seat Booking Management

Another challenge was preventing users from booking the same seat for the same show.

For example, if two users try to book seat A1 for the same show, the system should prevent duplicate bookings. I handled this by checking seat availability before confirming the booking.

---

## Q16. If you could improve your BookMyShow project, what features would you add?

**Answer:**

If I get an opportunity to improve my project, I would add the following features:

1. **AI-Based Movie Recommendation:** Recommend movies based on users' interests, previous bookings, and ratings.
2. **Advanced Search and Filters:** Allow users to filter movies by genre, language, rating, and release date.
3. **Real-Time Seat Availability:** Update seat availability instantly so users can see the latest booking status.
4. **Review and Rating System:** Allow users to rate movies and share their experiences.
5. **Redis Caching:** Use Redis to cache frequently accessed data, such as movie details and theatre information, to improve application performance.
6. **Microservices Architecture:** Separate major modules like user management, booking, and payment into independent services for better scalability.

**Example:**

For example, I would add an AI-based movie recommendation feature. If a user frequently watches action movies, the system could recommend similar movies based on their booking history and preferences.

---

## Q17. How does your frontend communicate with the backend?

**Answer:**

My frontend communicates with the backend through **REST APIs** using **HTTP requests**. The HTML, CSS, and JavaScript frontend sends requests to the Spring Boot backend, receives **JSON** responses, and updates the UI accordingly.

---

## Q18. What are the roles of users and admins in your BookMyShow project?

**Answer:**

In my BookMyShow project, users and admins have different responsibilities based on their roles.

### 1. User Role

- Register and log in to the application.
- Browse available movies and theatres.
- View show timings and seat availability.
- Select seats and book movie tickets.
- Make payments using Razorpay.
- Cancel bookings and receive booking confirmation.

### 2. Admin Role

- Add, update, and delete movie details.
- Manage cities, theatres, and screens.
- Schedule movie shows.
- Manage movie and theatre information.
- Monitor booking details.

**Example:**

Suppose a new movie is released. The admin adds its details and schedules shows in different theatres. Users can then view the movie, select a show, choose seats, and book tickets online.

---

## Q19. What was your individual contribution to this project?

**Answer:**

I mainly worked on the backend development of this project using Java and Spring Boot.

**My contributions include:**

- Developed REST APIs
- Managed database relationships using MySQL and JPA
- Implemented user authentication and booking functionality
- Integrated Razorpay for payments
- Developed a custom load balancer

Overall, I was responsible for developing and integrating the major backend functionalities of the application.

---

