
# SYM Bonus X Parts Hub 🏍️

An online motorcycle parts shopping application designed for SYM Bonus X motorcycle essentials. This project demonstrates the integration of a browser-based shopping interface, a Node.js API, and a compiled GnuCOBOL checkout program.

## Project Overview

SYM Bonus X Parts Hub allows customers to browse motorcycle parts, view prices and available stock, add products to a shopping basket, and place an order.

The application uses Node.js to handle API requests and GnuCOBOL to perform the actual checkout calculations and inventory validation.

## Project Objectives

- Develop an online shopping interface for motorcycle parts.
- Display product information, prices, and available quantities.
- Allow customers to select products and quantities.
- Calculate order totals using a GnuCOBOL program.
- Validate order quantities against available inventory.
- Update product stock after a successful checkout.
- Demonstrate communication between a browser UI, Node.js API, and COBOL backend.

## Product Catalog

The application includes the following sample motorcycle parts:

| Product | Price | Starting Stock |
|---|---:|---:|
| Engine Oil | ₱350.00 | 15 |
| Spark Plug | ₱180.00 | 20 |
| Brake Shoe | ₱250.00 | 12 |
| Drive Chain | ₱650.00 | 10 |
| Side Mirror | ₱300.00 | 15 |
| LED Headlight | ₱450.00 | 20 |
| Air Filter | ₱220.00 | 12 |
| Brake Cable | ₱120.00 | 15 |

*Note: Product prices and inventory quantities are sample values for this academic project. They are not official manufacturer pricing or a verified list of compatible OEM parts.*

## Main Features

### 1. Product Catalog
- Displays motorcycle parts with product images.
- Shows product names, prices, and available stock.
- Provides an Add to Basket function.

### 2. Shopping Basket
- Displays selected products.
- Allows customers to increase or decrease quantities.
- Calculates an estimated order total.
- Prevents selecting quantities beyond available stock.

### 3. COBOL-Powered Checkout
- Sends order information from the browser to the Node.js API.
- Passes product quantities, prices, and stock information to the COBOL program.
- Validates order quantities.
- Rejects negative quantities and orders that exceed available stock.
- Calculates the final order total.
- Returns updated stock and checkout results to the API.

### 4. Inventory Management
- Updates stock after a successful order.
- Provides a Reset Inventory function to restore starting quantities.

### 5. Order Receipt
- Displays the purchased products and quantities.
- Shows individual item totals and the final order amount.

## System Architecture

The application follows this communication flow:

```text
+----------------------+
|      BROWSER UI      |
|   HTML, CSS, JS      |
+----------+-----------+
           |
           | HTTP API Request
           v
+----------------------+
|      NODE.JS API     |
|   server.js          |
+----------+-----------+
           |
           | Checkout Data
           v
+----------------------+
|    GNUCOBOL BACKEND  |
|     backend/shop.cbl|
+----------+-----------+
           |
           | Calculated Result
           v
+----------------------+
|      NODE.JS API     |
| Updates Inventory    |
+----------+-----------+
           |
           | JSON Response
           v
+----------------------+
|      BROWSER UI      |
| Displays Receipt     |
+----------------------+
```

### Technology Roles

| Technology | Responsibility |
|---|---|
| HTML | Structures the shopping interface |
| CSS | Provides layout and visual design |
| JavaScript | Handles product display and basket interactions |
| Node.js | Runs the API and manages server requests |
| GnuCOBOL | Performs checkout calculations and stock validation |

## Project Structure

```text
sym-bonus-x-parts-hub/
│
├── backend/
│   ├── shop.cbl
│   └── shop
│
├── images/
│   ├── sym-bonus-x-hero.png
│   ├── engine-oil.png
│   ├── spark-plug.png
│   ├── brake-shoe.png
│   ├── drive-chain.png
│   ├── side-mirror.png
│   ├── led-headlight.png
│   ├── air-filter.png
│   └── brake-cable.png
│
├── scripts/
│   └── build-cobol.sh
│
├── index.html
├── styles.css
├── app.js
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

## Requirements

Make sure the development environment has:

- Node.js
- npm
- GnuCOBOL compiler (`cobc`)
- Git

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/roj-24/sym-bonus-x-parts-hub.git
cd sym-bonus-x-parts-hub
```

### 2. Install dependencies

```bash
npm install
```

### 3. Compile the COBOL program

```bash
bash scripts/build-cobol.sh
```

### 4. Start the application

```bash
npm start
```

Open the forwarded application port in your browser:

```text
http://localhost:4173
```

When using GitHub Codespaces, open the forwarded port 4173 from the Ports panel.

## Testing the Application

The following tests can be performed:

| Test | Expected Result |
|---|---|
| Open the shop | Product catalog is displayed |
| Add a product to basket | Basket quantity increases |
| Increase or decrease quantity | Basket and estimated total update |
| Place a valid order | COBOL processes the checkout |
| Order exceeds available stock | Checkout is rejected |
| Submit a negative quantity through the API | Checkout is rejected |
| Complete a successful order | Inventory decreases |
| Reset inventory | Starting stock is restored |

### COBOL Health Check

The compiled COBOL program can be checked using:

```bash
./backend/shop --health
```

Expected output:

```text
COBOL_READY
```

## Academic Project Information

**Project Name:** SYM Bonus X Parts Hub

**Project Type:** Online Shopping Web Application

**Backend Integration:** Node.js and GnuCOBOL

**Primary Demonstration:** Browser UI → Node.js API → Compiled GnuCOBOL Checkout

**GitHub Repository:**  
https://github.com/roj-24/sym-bonus-x-parts-hub

## Learning Resources

**Microsoft Learn Badge:**  
Add your completed Microsoft Learn badge or profile link here.

## Disclaimer

This application is an academic demonstration project. It does not process real payments or represent an official SYM online store. Product prices, quantities, and images are provided for demonstration purposes.

---

**SYM Bonus X Parts Hub**  
*Built for motorcycle riders. Powered by technology.*