# 🅿️ Parking Garage System Design (Beginner Friendly Guide)

> ❓ **What does “Design a Parking Garage” mean?**  
It doesn’t mean drawing the physical structure. In **system design**, it refers to designing **software logic** that helps manage a parking facility.

---

## ✅ What Features Does the System Need?

- Assign a spot when a vehicle enters
- Release the spot when it exits
- Calculate parking fee
- Different vehicle types (bike, car, truck)
- Floor-wise management
- Availability display
- Ticketing and billing
- (Optional) Sensors/cameras

---

## 🧩 Topics You Should Learn

| **Topic**                        | **Why It’s Needed**                                |
|----------------------------------|----------------------------------------------------|
| ✅ Object-Oriented Programming   | To model ParkingSlot, Vehicle, Ticket etc.         |
| ✅ UML or Class Diagrams         | To visualize object relationships                  |
| ✅ Basic Database Design         | Store parking data, vehicle logs, ticket info      |
| ✅ REST API Basics               | For operations like park(), leave(), status()      |
| ✅ System Design Fundamentals    | To think modularly, handle large input/output      |
| ✅ Concurrency (Optional)        | To manage simultaneous entries/exits               |
| ✅ Design Patterns (Optional)    | Cleaner architecture (Singleton, Strategy, etc.)   |

---

## 🏗️ Subsystems Breakdown

1. **Parking Lot Structure**
   - Floors, Slots, Entry/Exit gates
2. **User System**
   - Admin vs Vehicle Owner
3. **Vehicle Types**
   - Car, Bike, Truck, each needing different spot sizes
4. **Ticket System**
   - Tracks entry time, vehicle ID, slot, and billing
5. **Billing Logic**
   - Based on duration and type
6. **Availability Tracker**
   - Real-time count of free/occupied slots
7. **Optional Sensors**
   - Auto-entry, license plate detection

---

## 📘 Real-Life Use Case Example

> "A car enters at 10 AM and exits at 1 PM"

- System assigns an available spot
- Ticket is generated (time, ID, slot)
- Car parks
- At 1 PM, car exits
- System calculates 3 hours x ₹20 = ₹60
- Frees the slot

---

## 🛠️ Tools & Learning Resources

- **Class Diagram Tool**: [Excalidraw](https://excalidraw.com)
- **Beginner Books**:
  - *Grokking the Object-Oriented Design Interview*
  - *Grokking Modern System Design*
- **GitHub Goldmine**:
  - [System Design Primer](https://github.com/donnemartin/system-design-primer)
- **Practice**:
  - Leetcode: System Design section
  - YouTube: “System Design Parking Lot”

---

## 🧠 Where Else is This Used?

- Smart parking apps
- Mall or airport parking systems
- Hotel room/seat booking
- Resource allocation in data centers

---

## 🧭 Suggested Plan (For You)

1. ✅ Start with solid OOP foundations (Java is great)
2. ✅ Practice class diagrams: `ParkingLot`, `Vehicle`, `Ticket`, etc.
3. ✅ Learn relationships: has-a, is-a
4. ✅ Move to database tables: `tickets`, `vehicles`, `slots`
5. ✅ Design API: `park()`, `leave()`, `getAvailableSpots()`
6. ✅ Implement a basic CLI Java project (I can guide you)
7. ✅ Learn REST principles and simulate APIs

---

Would you like me to:
- 📦 Provide a **basic Java class design** of the system?
- 📘 Share a **learning roadmap** or course to begin?

Let me know how you’d like to move forward 🚀
