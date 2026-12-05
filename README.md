# SDA Lab 06: Cohesion Refactoring

## (a) Student Information

**Name:** Shizaa  
**Roll Number:** YOUR-ROLL-NUMBER

## (b) Task 1: Cohesion Diagnosis & Grouping

### 1.1 Current Cohesion Level
`HostelSuperSystem` has **Coincidental Cohesion**, the lowest level in the range of cohesion.

### 1.2 Justification
The eight operations, such as cooking breakfast, repairing Wi-Fi routers and calculating the warden's salary, have no meaningful relationship and are together only because they belong to the same hostel. A change in one area, such as the mess menu, forces the whole class to be modified and re-tested, which can break unrelated features like billing or room allocation. It is like asking one campus employee to be the cook, electrician, accountant and room allotment officer, so that when this person is busy with one job, all the others suffer. The class is therefore difficult to understand, test, reuse and maintain.

### 1.3 High-Cohesion Grouping

| New Class | Attributes | Operations | Cohesion Type |
|---|---|---|---|
| **StudentServices** | `studentName`, `studentRollNo`, `roomNumber` | `assignRoomToStudent()`, `issueGymMembershipCard()` | Informational |
| **MessManagement** | `breakfastMenu`, `vegetableStockKg` | `cookDailyBreakfast()`, `orderVegetablesFromMarket()` | Informational |
| **FinanceAndBilling** | `electricityUnitsUsed`, `feeAmountPaid`, `wardenMonthlyPay` | `generateElectricityBill()`, `calculateWardenSalary()`, `printStudentFeeReceipt()` | Informational |
| **FacilityMaintenance** | `wifiRouterStatus` | `repairBrokenWiFiRouter()` | Functional |

## (c) UML Diagrams

### Before Refactoring (Class Diagram)
![Before Class Diagram](before_class_diagram.png)

### After Refactoring (Class Diagram)
![After Class Diagram](after_class_diagram.png)

### Sequential Cohesion (Activity Diagram)
![Activity Diagram](activity_diagram.png)

## (d) Reflection

High cohesion gives each class one clear responsibility, so a developer knows exactly where to make a change. For example, a new breakfast menu only requires changes in `MessManagement`, without touching billing, room allocation or Wi-Fi maintenance. This reduces the risk of new bugs, limits re-testing and makes the system easier to understand, reuse and extend.
