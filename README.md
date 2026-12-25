# 🧩 Memory Match Pro (C# Challenge)

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Platform](https://img.shields.io/badge/.NET-Framework-purple.svg)
![Language](https://img.shields.io/badge/Language-C%23-green.svg)
![UI](https://img.shields.io/badge/UI-WinForms-orange.svg)

**Memory Match Pro** is a high-performance desktop logic game developed with **C#**. This project serves as a practical implementation of core software engineering principles, emphasizing **Event-Driven Programming**, **State Management**, and **User Experience (UX)**.

---

## 🌟 Key Technical Features

* **Dynamic Grid Generation:** The 16 cards are shuffled with `Random` at every start, so the pairs lie in new places each time.
* **Game State:** Keeps the first and the second card, compares them, and counts the pairs. The game ends after 8 pairs. An open card cannot be chosen again.
* **Timers Without Blocking:** Two `Timer` controls show all cards for 3 seconds at the start and close two different cards after 1 second. The window stays responsive meanwhile.
* **Icons Without Image Files:** The pictures on the cards are characters of the Webdings font, so the game loads no images.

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