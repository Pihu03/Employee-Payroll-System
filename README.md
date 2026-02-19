# Employee Payroll System (Java)

## 📌 Project Overview
Employee Payroll System is a Java-based console application that manages salary calculation for different types of employees using Object-Oriented Programming (OOP) concepts.

The system supports:
- Full-time employees with fixed monthly salary
- Part-time employees paid based on hours worked

This project demonstrates abstraction, inheritance, polymorphism, and collection handling in Java.

---

## 🛠️ Technologies Used
- Java (JDK 8 or above)
- IntelliJ IDEA / Eclipse
- Git & GitHub

---

## 🧠 OOP Concepts Used
- *Abstraction* (abstract Employee class)
- *Inheritance* (FullTimeEmployee, PartTimeEmployee)
- *Polymorphism* (calculateSalary() method overriding)
- *Encapsulation* (private fields with getters)
- *Collections* (ArrayList)

---

## 📂 Class Structure

### 1️⃣ Employee (Abstract Class)
- Fields: name, id
- Abstract method: calculateSalary()
- Overridden toString() method to display employee details

### 2️⃣ FullTimeEmployee
- Extends Employee
- Uses fixed monthly salary

### 3️⃣ PartTimeEmployee
- Extends Employee
- Salary calculated using:
  
  hoursWorked × hourlyRate
  

### 4️⃣ PayrollSystem
- Stores employee records using ArrayList
- Add employee
- Remove employee by ID
- Display all employees

### 5️⃣ Main Class
- Creates employee objects
- Adds employees to payroll system
- Displays and removes employee records

---

## ✨ Key Features
- Add full-time and part-time employees
- Automatic salary calculation
- Remove employee by ID
- Display employee payroll details
- Clean and modular OOP design

---

## 🧩 Sample Code

java
abstract class Employee {
    private String name;
    private int id;

    public Employee(String name, int id) {
        this.name = name;
        this.id = id;
    }

    public abstract double calculateSalary();

    @Override
    public String toString() {
        return "Employee [name=" + name + ", id=" + id +
               ", salary=" + calculateSalary() + "]";
    }
}


---

## 🚀 How to Run the Project
1. Clone the repository:
   
   git clone https://github.com/your-username/Employee-Payroll-System.git
   
2. Open the project in IntelliJ IDEA or Eclipse  
3. Run the Main.java file  

---

## 📌 Sample Output

Initial Employee Details :
Employee [name=Rahul, id=1, salary=70000.0]
Employee [name=Alexender, id=2, salary=4000.0]

Remove Employees
Remaining Employee Details:
Employee [name=Rahul, id=1, salary=70000.0]


---

## 📚 Learning Outcome
- Practical understanding of Java OOP concepts
- Experience with abstract classes and method overriding
- Hands-on use of collections in Java
- Improved project structuring and documentation skills

---

## 👤 Author
Rupal Thkare  
Java Developer | Fresher
