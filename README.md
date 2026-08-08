# 🤖 AI Invoice Processing Agent

An AI-powered invoice automation workflow built with n8n. This project automatically processes invoice PDFs, extracts invoice information using Google Gemini, detects duplicate invoices, stores invoice data in Google Sheets, uploads original PDFs to Google Drive, sends invoice summaries through Gmail, and maintains a monthly expense dashboard.

## 🚀 Features

- 📄 Upload invoice PDFs through Webhook
- 🤖 Extract invoice information using Google Gemini
- 🧾 Automatically identify invoice details
- 🚨 Detect duplicate invoice numbers
- 📊 Store invoice data in Google Sheets
- ☁️ Upload original invoice PDFs to Google Drive
- 📧 Send invoice summaries through Gmail
- 📈 Maintain a monthly expense dashboard
- ⚡ Fully automated using n8n

## 🔄 Workflow

Invoice PDF
↓
Webhook
↓
Extract from File
↓
AI Agent
↓
Google Gemini
↓
Code in JavaScript
↓
Check Existing Invoice
↓
Duplicate?
├── Yes → Duplicate Response
└── No
    ↓
Upload Invoice PDF
    ↓
Google Drive
    ↓
Google Sheets
    ↓
Send Invoice Summary
    ↓
Monthly Dashboard

## 🧠 Invoice Data Extracted

The AI Agent extracts:

- Invoice Number
- Vendor Name
- Invoice Date
- Due Date
- Currency
- Subtotal
- Tax Amount
- Total Amount
- Payment Terms
- Invoice Status
- Processed Date

Example:

{
  "invoice_number": "INV-2026-001",
  "vendor_name": "ABC Technologies Pvt. Ltd.",
  "invoice_date": "04-Aug-2026",
  "due_date": "18-Aug-2026",
  "currency": "INR",
  "subtotal": 40000,
  "tax_amount": 7200,
  "total_amount": 47200,
  "payment_terms": "Net 14 Days",
  "invoice_status": "Unpaid"
}

## 🚨 Duplicate Invoice Detection

Before saving an invoice, the workflow checks the invoice number against the existing Google Sheets database.

If the invoice already exists:

Invoice Number
↓
Check Existing Invoice
↓
Duplicate Found
↓
Duplicate Response

If the invoice is new:

Invoice Number
↓
Check Existing Invoice
↓
New Invoice
↓
Continue Processing

This prevents duplicate invoice records from being created.

## 📊 Invoice Database

Invoice information is stored in Google Sheets.

The database contains:

| Field | Description |
|---|---|
| Invoice Number | Unique invoice identifier |
| Vendor Name | Invoice vendor |
| Invoice Date | Invoice date |
| Due Date | Payment due date |
| Currency | Invoice currency |
| Subtotal | Amount before tax |
| Tax Amount | Tax amount |
| Total Amount | Final invoice amount |
| Payment Terms | Payment conditions |
| Invoice Status | Paid or Unpaid |
| Processed Date | Processing timestamp |

## 📈 Monthly Dashboard

The project also includes a Google Sheets monthly dashboard.

The dashboard tracks:

- Month
- Invoice Count
- Total Expense

Example:

| Month | Invoice Count | Total Expense |
|---|---:|---:|
| August 2026 | 2 | ₹47,200 |

The dashboard can be expanded to provide vendor-wise expenses, monthly spending trends, and other financial reports.

## ☁️ Google Drive

The original invoice PDF is uploaded to Google Drive after successful processing.

This allows the original document to be stored and accessed later.

## 📧 Gmail Notification

After processing a new invoice, Gmail sends an automated invoice summary.

The email can include:

- Invoice Number
- Vendor Name
- Invoice Date
- Due Date
- Currency
- Subtotal
- Tax Amount
- Total Amount
- Payment Terms
- Invoice Status

## 🛠️ Technologies Used

- n8n
- Google Gemini
- Google Sheets
- Google Drive
- Gmail
- JavaScript
- Webhooks

## 📋 Requirements

Before running the workflow, configure:

- n8n
- Google Gemini API credentials
- Google Sheets credentials
- Google Drive credentials
- Gmail credentials

## ⚙️ Installation

### 1. Clone the Repository

git clone https://github.com/your-username/ai-invoice-processing-agent.git

### 2. Open n8n

Import the workflow:

AI Invoice Processing Agent.json

### 3. Configure Credentials

Connect:

- Google Gemini
- Google Sheets
- Google Drive
- Gmail

### 4. Configure Google Sheets

Create an Invoice Database sheet with:

Invoice Number
Vendor Name
Invoice Date
Due Date
Currency
Subtotal
Tax Amount
Total Amount
Payment Terms
Invoice Status
Processed Date

Create a Monthly Dashboard sheet with:

Month
Invoice Count
Total Expense

### 5. Configure Google Drive

Select the folder where invoice PDFs should be stored.

### 6. Configure Gmail

Select the Gmail account that will send invoice summaries.

### 7. Activate the Workflow

Save and activate the n8n workflow.

## 🧪 Testing

### Test 1 — New Invoice

Upload a new invoice.

Example:

INV-2026-002

Expected result:

Webhook
↓
Extract PDF
↓
AI Agent
↓
Duplicate Check
↓
Google Drive
↓
Google Sheets
↓
Gmail
↓
Dashboard

### Test 2 — Duplicate Invoice

Upload an invoice that already exists.

Example:

INV-2026-001

Expected result:

Webhook
↓
Extract PDF
↓
AI Agent
↓
Duplicate Check
↓
Duplicate Response

The duplicate invoice should not be added again.

## 💼 Real-World Use Case

This workflow can be used by:

- Small businesses
- Startups
- Finance teams
- Accounting departments
- Freelancers
- Procurement teams

Instead of manually reading invoices and entering information into spreadsheets, the automation processes the invoice automatically.

## 🔮 Future Improvements

- 📑 Support multiple invoice formats
- 💱 Support multiple currencies
- 🚨 Detect overdue invoices
- 📧 Send automatic payment reminders
- 📊 Create advanced financial reports
- 🗄️ Store invoice data in PostgreSQL
- 🔎 Search invoices using AI
- 📈 Create advanced dashboards
- 🔐 Add webhook authentication
- 🧠 Add invoice validation
- 🏢 Support multiple companies and vendors

## 📁 Repository Structure

AI-Invoice-Processing-Agent/
│
├── AI Invoice Processing Agent.json
├── README.md
└── LICENSE

## 🤝 Contributing

Pull requests and improvements are welcome.

If you find a bug or have an idea for improving the workflow, feel free to open an issue or submit a pull request.

## ⭐ Support

If you found this project useful, consider giving the repository a ⭐ on GitHub.

## 📄 License

This project is licensed under the MIT License.
