# 🏥 Hospital Management System

A Java-based desktop application built with **Java Swing** that helps manage hospital patients and medicines through an intuitive GUI interface.

---

## 📌 Features

- **Patient Management** — Add and view patient records including name, age, gender, and disease
- **Medicine Management** — Add medicines with stock quantity linked to specific diseases
- **Final Report Generator** — Auto-generates a patient-wise report showing each patient's details along with their relevant medicines
- **Input Validation** — Handles invalid inputs (e.g., negative age or stock) with user-friendly error messages
- **Tabbed Interface** — Clean 3-tab layout: Patients | Medicines | Final Report

---

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Java | Core programming language |
| Java Swing | GUI framework |
| AWT | Layout and event handling |
| ArrayList | In-memory data storage |

---

## 📂 Project Structure

```
Hospital-Management-System/
│
└── Hospital-Managements-System.java   # Main application file
```

---

## 🚀 How to Run

### Prerequisites
- Java JDK 8 or above installed
- Any Java IDE (IntelliJ IDEA, Eclipse, VS Code) or terminal

### Steps

**Using Terminal:**
```bash
# Clone the repository
git clone https://github.com/Rishuraj0610/Hospital-Management-System.git

# Navigate to project folder
cd Hospital-Management-System

# Compile the Java file
javac Hospital-Managements-System.java

# Run the application
java MedicineManagementApp
```

**Using IntelliJ IDEA:**
1. Open the project folder in IntelliJ
2. Right-click `Hospital-Managements-System.java`
3. Click **Run 'MedicineManagementApp.main()'**

---

## 🖥️ Application Tabs

### 1. Patients Tab
- Enter patient **Name**, **Age**, **Disease**, and **Gender**
- Click **Add Patient** to save
- All added patients are displayed in real time

### 2. Medicines Tab
- Enter **Disease**, **Medicine Name**, and **Quantity**
- Click **Add Medicine** to save
- Medicines are stored and linked to diseases

### 3. Final Report Tab
- Generates a complete report for each patient
- Automatically matches medicines to patients based on disease
- Click **Refresh Report** to update

---

## 📸 Screenshots

> *(Add screenshots of your application here)*

---

## 🙋‍♂️ Author

**Rishu Raj**
- GitHub: [@Rishuraj0610](https://github.com/Rishuraj0610)
- LinkedIn: *(Add your LinkedIn URL here)*

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
