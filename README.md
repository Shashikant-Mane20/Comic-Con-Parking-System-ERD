# Comic-Con Parking System - ER Diagram

This project presents the Entity-Relationship (ER) diagram for a multi-zone parking management system designed for a large-scale event like Comic-Con.

## 📌 Overview

The system manages vehicle entry, parking spot allocation, ticket generation, session tracking, and payment processing. It supports multiple vehicle types, reserved parking categories, and structured parking zones with levels.

---

## 🧩 Entities Included

* **Vehicles** – Stores vehicle details
* **Vehicle Categories** – Defines types such as bike, car, SUV, EV
* **Parking Zones** – Represents different zones and levels in the venue
* **Spot Categories** – Defines reserved types like VIP, staff, EV, general
* **Parking Spots** – Individual parking spaces linked to zones and categories
* **Parking Sessions** – Tracks entry, exit, and assigned spot for each visit
* **Tickets** – Represents issued parking tickets for sessions
* **Payments** – Stores payment details for each parking session

---

## 🔗 Key Relationships

* A vehicle belongs to a vehicle category
* A vehicle can have multiple parking sessions
* A parking spot belongs to a zone and a category
* A parking spot can be reused across multiple sessions
* Each parking session assigns one parking spot
* Tickets are generated for parking sessions
* Payments are recorded per parking session

---

## 🧠 Design Decisions

* **Parking Sessions as Core Entity:**
  All entry, exit, and allocation logic is handled through parking sessions.

* **Separation of Vehicle and Spot Types:**
  Vehicle categories and spot categories are modeled separately to handle compatibility and reserved parking.

* **Reusable Parking Spots:**
  A parking spot can be reused across different sessions, ensuring efficient utilization.

* **Normalized Structure:**
  Data is split into multiple entities to avoid redundancy and improve scalability.

---

## 🛠️ Tools Used

* Eraser (for ER diagram design)

---

## 📷 Output

The ER diagram is included in this repository as an image.

---

## 👨‍💻 Author

Shashikant Mane
