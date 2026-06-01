# 🎓 ExamSeat Pro

**Smart Exam Seating System** for Patrician College of Arts and Science  
Anti-copy algorithm · QR Access · Role-based login · Fully offline single HTML file

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔑 Role-based login | Admin, Faculty, Student — each sees only what they need |
| 🧠 Anti-copy seating | 12-group interleave: no two students from same dept+year sit side by side |
| 🔒 Lock & Persist | Admin locks seating → saved to localStorage → Faculty & Student see exact same seats |
| 🔍 Find My Seat | Search by register number — shows room, seat, row, column + QR |
| 📋 Faculty View | Printable room-wise seating table with year colour coding |
| ✅ Attendance | Mark absent students, live attendance stats, room-wise tracking |
| 📊 Analytics | Year/dept distribution charts, room occupancy, attendance pie chart |
| ⚙️ Room Config | Per-room custom capacity, custom column count |
| 📱 QR Codes | Every seat has a unique QR with full student + exam details |
| 🖨️ Print Ready | Print-optimised CSS for room seating sheets |

---

## 🚀 How to Use

1. **Download** `ExamSeat_Pro_v4.html`
2. **Open** it in any browser (Chrome/Edge/Firefox) — no server needed
3. **Login as Admin** → Generate Seating → Lock Seating
4. Faculty logs in → views Room Seating page
5. Students log in with their Register Number → see their room & seat instantly

---

## 🔐 Demo Credentials

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Faculty | `faculty1` | `pass123` |
| Student | *(any register number from generated list)* | — |

---

## 🏛️ Seating Algorithm

Students are placed using a **12-group round-robin interleave**:

```
CS-1st → DS-2nd → AI-3rd → BCA-1st → CS-2nd → DS-3rd →
AI-1st → BCA-2nd → CS-3rd → DS-1st → AI-2nd → BCA-3rd
```

This ensures:
- Every row has **mixed years** (1st, 2nd, 3rd)
- Adjacent seats are always **different departments**
- **Different exam papers** sit next to each other — minimising copying

Arrear students are distributed in 4 sub-groups spread across the pool.

---

## 💾 Data Persistence

- Seating is stored in **`localStorage`** when the admin clicks 🔒 Lock Seating
- Faculty and students always see the **exact same room/seat** the admin assigned
- Unlocking clears the stored seating so admin can regenerate fresh

> ⚠️ localStorage is per-browser/per-device. For a shared deployment, consider a backend (see Future Ideas below).

---

## 📁 File Structure

```
ExamSeat_Pro_v4.html   ← entire app: HTML + CSS + JS in one file
README.md
```

No build step. No npm. No server. Just open and run.

---

## 🛠️ Future Ideas

- [ ] Backend API (Node/Python) for real multi-device persistence
- [ ] Upload real student CSV instead of generated data
- [ ] Export seating as PDF / Excel
- [ ] SMS/WhatsApp notification to students with their seat
- [ ] Multiple exam sessions management
- [ ] Dark mode

---

## 🏫 College

**Patrician College of Arts and Science**  
Departments: Bsc CS · Bsc CS with DS · Bsc AI · BCA  
Students per department per year: 50 (600 total)

---

## 📄 License

MIT — free to use, modify, and share.
