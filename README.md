# 🏨 Hotel Management Tool

## 📌 Overview
The Hotel Management Tool is a menu-driven Java program designed to simplify hotel operations.  
It allows the management to:
- Store customer details 
- Book rooms of four different types  
- Order food for a specific room  
- Unbook rooms  
- View room features and availability  
- Generate and display bills  

The tool also persists data using file handling, ensuring that all customer, room, and order information is saved when the program exits and restored when it restarts.  

---

## ✨ Features
- 📋 Customer Management – Add, view, and update customer details.  
- 🛏 Room Booking – Four room types available, with availability tracking.  
- 🍽 Food Ordering – Assign orders to specific rooms.  
- ❌ Room Unbooking – Free up rooms and clear associated customer data.  
- 📄 Billing – Automatic bill calculation based on bookings and food orders.  
- 💾 File Persistence – Saves the current hotel status on exit and restores it on startup.  
- ⚡ Multithreading – File writing is handled in a separate thread for efficiency.  
- 🛡 Exception Handling – Includes user-defined exceptions (e.g., booking an already allotted room).  

---

## 🛠 Topics & Concepts Covered
- OOP Principles – Classes, Objects, and Inheritance  
- Interfaces – Implementation for specific functionality  
- Collections – Usage of `ArrayList` for storing dynamic data  
- File Handling – Reading and writing objects to files  
- Multithreading – Background file save process  
- Custom Exceptions – User-defined exception for invalid booking attempts  
- Exception Handling – Graceful error recovery for unexpected situations  

---

## 📂 File Handling
- On program exit, all current data (customer info, booked rooms, food orders) is saved to a file.  
- On program start, the saved data is read back to restore the hotel's previous state.  
- File writing is done in a **separate thread** for non-blocking execution.  

---

## ⚙️ How It Works
1. Launch the Program – Data from the last session is loaded automatically.  
2. Menu Options – Choose from various hotel management operations.  
3. Perform Actions – Book rooms, order food, check availability, etc.  
4. Exit – Data is stored in a file via a separate thread to ensure a smooth shutdown.  

---

## 🚀 Getting Started

### Prerequisites
- Java 8 or higher
- Basic understanding of Java programming

### Running the Project
```bash
# Compile the code
javac HotelManagement.java

##Example MENU
----- HOTEL MANAGEMENT MENU -----
1. View Room Features
2. Check Room Availability
3. Book Room
4. Order Food
5. Unbook Room
6. Show Bill
7. Exit
---------------------------------


# Run the program
java HotelManagement
