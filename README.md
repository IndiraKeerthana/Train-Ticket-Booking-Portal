## 🚆 Train Ticket Booking Portal 


This project started as a way for me to understand how real-world booking systems are designed behind the scenes.

When we book a train ticket, a lot happens in the background, passenger details are stored, seat availability is updated, payments are recorded, and cancellations are handled correctly. I wanted to build the database that powers all of that.

Using MySQL, I designed a relational database prototype for a Train Ticket Booking Portal. The project focuses on creating a clean schema, maintaining relationships between entities, and automating business logic using stored procedures and triggers.

---

## 🌟 What This Project Does

The database supports the core operations of a railway reservation system:

- Storing passenger information
- Managing trains and schedules
- Booking tickets
- Cancelling reservations
- Tracking payments
- Viewing booking history

---

##  Tech Used

- MySQL
- MySQL Workbench
- Git & GitHub

---

## 📂 Project Files

```text
Train-Ticket-Booking-Portal/
├── train_ticket_booking.sql
├── README.md
└── ER-Diagram.jpg
```

---

## Database Concepts Applied

While building this project, I worked with:

* Primary and Foreign Keys
* One-to-Many Relationships
* Normalization
* Stored Procedures
* Triggers
* Views

---

## How to Run

1. Clone this repository.
2. Open MySQL Workbench.
3. Create a disposable schema; inspect the script before executing it because it contains `DROP TABLE` statements.
4. Import `train_ticket_booking.sql` using a compatible MySQL server. Review any `DEFINER` clauses for your environment.
5. Verify the tables, views, procedures and triggers before using the demo.

This is a SQL-only project, not a deployed ticket-booking application. Do not use real passenger records or import into an existing production database.

---

##  Why I Built This

I wanted to move beyond writing simple SQL queries and build something that reflects how databases are used in real applications.

This project helped me understand how to design systems where multiple entities are connected and where data integrity is critical.

---

## What I Learned

Through this project, I gained practical experience in:

* Designing normalized schemas
* Handling relationships between tables
* Writing advanced SQL queries
* Implementing business logic with procedures and triggers
* Organizing and publishing a project on GitHub

---

## Future Improvements

I plan to extend this project by adding:

* A backend using Node.js and Express
* A frontend using React
* User authentication
* Real-time seat availability
* Online payment integration

---


## 👩‍💻 Author

**Indira Keerthana**

GitHub: [https://github.com/IndiraKeerthana](https://github.com/IndiraKeerthana)

---

If you found this project interesting, feel free to explore it or leave a ⭐.
