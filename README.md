# 🧩 Memory Match Pro (C# Challenge)

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/.NET-Framework-purple.svg)
![Language](https://img.shields.io/badge/Language-C%23-green.svg)
![UI](https://img.shields.io/badge/UI-WinForms-orange.svg)

**Memory Match Pro** is a high-performance desktop logic game developed with **C#**. This project serves as a practical implementation of core software engineering principles, emphasizing **Event-Driven Programming**, **State Management**, and **User Experience (UX)**.

---

## 🌟 Key Technical Features

* **Dynamic Grid Generation:** Implements a randomized algorithm to ensure a unique grid layout for every session, maximizing replayability.
* **State Machine Logic:** Robustly manages game states (Matching, Mismatching, and Score tracking) to ensure seamless UI transitions.
* **Asynchronous UX:** Utilizes `Timer` controls and asynchronous delays to handle card visibility and interaction flow without blocking the main UI thread.
* **Efficient Asset Management:** Leverages `ImageList` and memory-mapped resource handling for a low memory footprint.

## 🛠 Tech Stack & Tools

* **Core Language:** C# (.NET Framework)
* **GUI Framework:** Windows Forms (WinForms)
* **Development IDE:** Visual Studio 2022
* **Architecture:** Event-Driven Architecture

## 📸 Screenshots

![Game Preview](Screenshots/memory-match-preview.jpg)

## 🚀 Installation & Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/Mainalashram/Memory-Match-Pro.git
    ```
2.  **Open in Visual Studio:**
    * Open the `.sln` file.
    * Restore any missing NuGet packages if prompted.
3.  **Build & Run:**
    * Press `F5` or click the **Start** button in Visual Studio.

## 📁 Project Structure
```text
├── Form1.cs            # Game logic: shuffling, matching and timers
├── Form1.Designer.cs   # The window with its 16 cards
├── Program.cs          # Starts the application
├── Properties/         # Assembly information, resources and settings
├── Screenshots/        # Preview image for this page
├── Hafıza Oyunu.sln    # Solution file for Visual Studio
└── README.md           # Project documentation
```

---

## 👨‍💻 Developed By
**Main Alashram** *Computer Engineer & Full-stack Developer* [GitHub Profile](https://github.com/Mainalashram)

---
> **Development Year:** 2023 