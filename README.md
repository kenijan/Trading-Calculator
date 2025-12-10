# Profit Calculator (TCL)

## 📌 Project Title

**Profit Calculator - TCL**

## 📘 Project Description

The **Profit Calculator - TCL** is a clean, responsive, and mobile‑friendly web application designed to help traders quickly calculate **profit/loss**, **ROI**, and **leverage‑based trading results** with precision. The calculator supports both **Long** and **Short** positions and includes an optional **position size override** for advanced users.

This tool is built with pure **HTML, CSS, and JavaScript**, making it fast and lightweight. It includes additional features like:

* Dark/Light theme toggle
* WhatsApp sharing
* Fee calculation (per side)
* Gross PnL, Net PnL, ROI calculation
* Notional, Quantity, and Price Delta breakdown
* Automatic rounding control
* Clean UI for mobile and desktop

The project also includes well‑structured meta tags for **SEO**, **Open Graph**, and **Twitter Cards**, making it fully optimized for social media previews.

---

## 🚀 Features

* Long & Short position calculation
* Leverage‑based notional computation
* Optional position size override
* Gross PnL, Fees, Net PnL, ROI output
* Auto rounding (adjustable decimals)
* Dark/Light theme with local storage memory
* WhatsApp share button with formatted report
* Fully responsive layout
* SEO optimized

---

## 🛠️ Technologies Used

* **HTML5**
* **CSS3 (Responsive, Dark Mode)**
* **JavaScript (Vanilla JS)**

---

## 📂 File Structure

```
project-folder/
│── index.html
│── images/
│    ├── favicon.ico
│    ├── favicon.png
│    ├── favicon.svg
│    └── og-image.png
```

---

## 📄 How It Works

1. User enters **Entry Price**, **Exit Price**, **Leverage**, and **Cost/Margin**.
2. The app automatically calculates:

   * Notional (Cost × Leverage or Override)
   * Quantity
   * Price Difference
   * Gross PnL
   * Fees (two‑sided)
   * Net PnL
   * ROI %
3. A formatted WhatsApp message can be generated.
4. Theme preference is saved using `localStorage`.

---

## 📱 Share on WhatsApp Example

The generated WhatsApp message includes:

* Entry & Exit
* Leverage
* Cost
* Profit/Loss
* ROI

Example:

```
»»——————————⍟——————————««
Entry Price : 100 $
Exit Price  : 120 $
Leverage    : 10x
Cost        : 10 $
▲ Profit    : 20.00 USDT
▴ ROI       : 200.00％
Enjoy your trading!
»»——————————⍟——————————««
```

---

## 🧮 Formula Summary

* **Notional** = Cost × Leverage *(or override)*
* **Quantity (Qty)** = Notional ÷ Entry
* **Price Change** = Exit − Entry *(Long)* or Entry − Exit *(Short)*
* **Gross PnL** = Qty × Price Change
* **Fees** ≈ Notional × FeeRate × 2
* **Net PnL** = Gross PnL − Fees
* **ROI %** = (Net PnL ÷ Cost) × 100

---

## 📜 License

This project is free to use, modify, and deploy.

---

## 👤 Author

**Developed by Kenijan (TCL)**
