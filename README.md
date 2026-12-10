# 💧 Drip Irrigation Zone Controller (C++)

A console-based agriculture management system written in C++ that simulates and tracks daily water usage across different irrigation zones. This project demonstrates core Object-Oriented Programming (OOP) principles including inheritance, runtime polymorphism, and constant member initialization.

## ✨ Features
* **Multi-Zone Management:** Supports distinct watering schedules, flow rates, and behaviors for **Vegetable**, **Orchard**, and **Lawn** zones.
* **Safety Flow Limits:** Enforces a strict maximum flow rate per zone using `const` data members.
* **Polymorphic Execution:** Processes all irrigation zones uniformly through an array of base-class pointers (`Zone*`).
* **Daily Irrigation Report:** Automatically calculates and displays water consumed per zone alongside total daily water usage.

## 🧠 OOP Concepts Demonstrated
* **Inheritance:** `VegetableZone`, `OrchardZone`, and `LawnZone` inherit common attributes and methods from the base `Zone` class.
* **Virtual Functions & Overriding:** Each derived class overrides `virtual void water()` to implement its own irrigation schedule and flow logic.
* **Constant Members & Member Initializer Lists:** `maxFlowRate` is declared `const` and initialized via constructor initializer lists.
* **Dynamic Dispatch & Memory Management:** Uses an array of base-class pointers inside `IrrigationController` with a `virtual` destructor to prevent memory leaks.

## 🛠️ How to Compile and Run

1. **Clone the repository:**
 
   git clone https://github.com
   cd drip-irrigation-controller
   ```

2. **Compile the code using GCC (`g++`):**

   g++ main.cpp -o irrigation_controller
 

3. **Run the executable:**
   /irrigation_controller

## 📋 Sample Output

==========================================
       DAILY DRIP IRRIGATION PLAN         
==========================================

[Vegetable Zone: Tomatoes & Peppers]
  Schedule   : 06:00 AM Daily
  Flow Limit : 12.5 L/min (Max)
  Duration   : 30 mins
  Water Used : 375 Liters

[Orchard Zone: Apple & Citrus]
  Schedule   : 05:00 AM Mon/Wed/Fri (40 trees)
  Flow Limit : 25 L/min (Operating at 85%)
  Duration   : 45 mins
  Water Used : 956.25 Liters

[Lawn Zone: Front Yard Turf]
  Schedule   : 07:00 AM & 06:30 PM (Split into 2 cycles)
  Flow Limit : 18 L/min (Max)
  Duration   : 20 mins total
  Water Used : 360 Liters

==========================================
TOTAL WATER USED TODAY: 1691.25 Liters
==========================================
```
