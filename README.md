# 🇵🇰 Qadri Apparel - Retail POS & Clothing Management System

A tailored, high-performance Retail Management and Point of Sale (POS) application designed for clothing boutiques and fashion apparel brands.

![Apparel POS](assets/luxury_suit_1785292687934.jpg)

---

## ✨ Features

- **🔐 Single Protected Admin Panel**:
  - Secure login with Admin Username (`admin`) & Password (`123` - customizable).
  
- **🇵🇰 PKR (Rs) Currency & Custom Brand Profile**:
  - Currency set to PKR (`PKR ` / `Rs.`).
  - Customizable Store Brand Name, Slogan, Boutique Address, and Contact details.

- **🏷️ Automated Barcode Tag Generator & Custom Batch Printer**:
  - Automatic Code128 barcode generation for every new garment.
  - Custom tag selection studio: Choose exact products and print **N copies** of hanger price tags.

- **⚡ Express POS Terminal (3 Ways to Add Items)**:
  - Instant barcode scanner entry.
  - Manual search-as-you-type product name or code.
  - Fallback manual dropdown product selector.
  - Custom unlisted item entry for stitching/alterations.

- **🖨️ 80mm Thermal Receipt Printer**:
  - Instant printing on 80mm POS Thermal Receipt Printers.
  - Payment method options: **💵 Cash**, **💳 Card**, and **📱 Online Transfer**.

- **📊 Live Daily Sales Tracker & Z-Report Register Closure**:
  - Live **Today's Sales Counter** on screen.
  - **End Shift / Close Day (Z-Report)** system to archive daily reports and reset for a new day.

---

## 🚀 Quick Setup & Usage

1. **Option A (Direct File)**:
   - Double-click `index.html` to open in any web browser.

2. **Option B (Local Server)**:
   - Run `powershell -ExecutionPolicy Bypass -File server.ps1`
   - Open `http://localhost:8080/`

3. **Login Details**:
   - **Username**: `admin`
   - **Password**: `123`

---

## 🛠️ Project Structure

```
Management/
├── index.html       # Single Page Application Entry
├── css/
│   └── styles.css   # Dark Luxury & Thermal Print CSS
├── js/
│   └── app.js       # Bundled Application Engine
├── assets/          # Product Showcase Images
├── server.ps1       # Local Web Server Script
├── README.md        # Documentation
└── .gitignore       # Git Exclusions
```
