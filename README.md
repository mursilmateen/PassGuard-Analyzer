# 🔐 Password Strength Tester

This project is a **Password Strength Tester** built with pure **HTML, CSS, and JavaScript**.  
It checks the strength of a password in real-time and shows both a progress bar and a checklist of requirements.

---

## ⚡ How It Works
- User types a password into the input field.  
- JavaScript checks the password against **5 requirements**:
  1. At least **8 characters long**  
  2. Contains at least **1 lowercase letter**  
  3. Contains at least **1 uppercase letter**  
  4. Contains at least **1 number**  
  5. Contains at least **1 special character**  

- For each requirement that is satisfied:
  - The corresponding checklist item turns **green with ✔**.  
  - Strength score increases.  

- Password strength is calculated out of 5 and displayed:
  - **Weak** → Red bar (0–39%)  
  - **Medium** → Orange bar (40–79%)  
  - **Strong** → Green bar (80–100%)  

- A **Show Password** checkbox lets users toggle between hidden (●●●●) and visible text.  

---

## 🖼️ UI/UX
- Soft gradient background (`teal → pink`).  
- Centered white container with rounded corners and drop shadow.  
- Password input with show/hide option.  
- Strength bar with smooth animation.  
- Checklist below the bar that updates live.  

---

## 📂 Project Structure
Everything is inside one file for simplicity. No external libraries are used.

---
