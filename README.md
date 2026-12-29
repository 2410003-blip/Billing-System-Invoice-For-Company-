**BHUMI POLYMERS — Billing & Invoice Management System**

**About the Project**
I developed this Billing and Invoice Management System for Bhumi Polymers to make the company's day-to-day billing work easier to manage. The system provides a single place to prepare GST invoices, maintain customer details, save invoice records, and review previous transactions.

I designed the invoice layout with reference to the company's existing invoice format. The application runs locally on a computer and stores its records in a SQLite database.

**Features**
1. GST Invoice Creation: Prepare invoices with customer details, invoice date, invoice number, payment terms, PO number, enquiry date, vehicle number, and item details.
2. Dynamic Invoice Items: Add item rows and enter description, HSN code, rate, quantity, and taxable amount.
3.GST Calculation: Calculate CGST and SGST for local transactions, or IGST for inter-state transactions.
4.Automatic Totals: Calculate subtotal, applicable GST, round-off, and grand total.
5.Customer Management: Add, view, edit, and delete customer records, including GSTIN, address, phone number, state, and state code.
6.Saved Customer Details: Select an existing customer while preparing an invoice and reuse the saved details.
7.Invoice Ledger: View saved invoices, review invoice totals, refresh the list, and delete invoice records.
8.Excel Export: Export the invoice ledger and invoice line items to an Excel workbook.
9Print / Save as PDF: Print an invoice or save it as a PDF using the browser's print dialog.
10. Save Review: Check required and recommended invoice fields before saving.

**Technology Stack**
Technology	Use
React	Frontend user interface
JavaScript	Application logic
CSS	Interface styling and print layout
Node.js	Backend runtime
Express.js	Backend API
SQLite (sql.js)	Local relational data storage
JavaScript and XML generation	Excel workbook export

**Project Structure**
Billing-System-Local/
├── backend/
│   ├── data/                 # Local SQLite database is created here
│   ├── schema.sql            # Database table definitions
│   ├── server.js             # Express API and database operations
│   └── package.json
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Invoice.js
│   │   │   ├── Customers.js
│   │   │   └── Ledger.js
│   │   ├── App.js
│   │   └── config.js
│   └── package.json
├── INSTALL-DEPENDENCIES.bat
├── RUN-LOCAL.bat
├── PRINT-GUIDE.txt
└── README.md

**Requirements**
- Windows PC (for the included .bat scripts)
- Node.js LTS and npm
- A web browser
Internet access is needed to install the npm dependencies for the first time.

**Run the Project Locally**
1. Download or extract this repository.
2. Open the Billing-System-Local folder in VS Code.
3. Open a terminal in that folder.
4. Start the backend in the first terminal:
   cd backend
   npm install
   npm start
   The backend starts at http://localhost:5000.
5. Open a second terminal and start the frontend:
   cd frontend
   npm install
   npm start
6. Open http://localhost:3000 in your browser.
You can also use the included INSTALL-DEPENDENCIES.bat and RUN-LOCAL.bat files on Windows.

**Database and Data Storage**
The application uses SQLite through sql.js. When the backend starts, it creates or opens the database at:
backend/data/billing.sqlite
Customer information, invoice details, and invoice line items are stored in this database file on the computer running the backend. Back up this file regularly. Do not upload the database file to a public GitHub repository because it may contain company or customer information.

**Exporting and Printing**
- To create a PDF, open an invoice, select Print / Save PDF, and choose Save as PDF in the browser's print destination.
- To export records, open Invoice Ledger and select Export Excel. The workbook includes an invoice ledger sheet and an invoice items sheet.

**Current Deployment Setup and Limitation**
This version is configured for local use on one computer. The SQLite database is stored on the computer running the backend. It is not currently configured as a shared, cloud-hosted, multi-user system. Hosting it for company-wide access would require a persistent server-side database/storage setup and appropriate access controls, backups, and deployment configuration.

**Project Purpose**
I built this system to reduce manual invoice preparation and make customer information and billing records easier to maintain. It brings invoice generation, GST calculations, customer management, and invoice record review together in one application.
