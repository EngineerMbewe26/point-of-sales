# point-of-sales
[README.md](https://github.com/user-attachments/files/29753389/README.md)

# Classical Construction, Hardware & Auto Spares — POS & Business Management System

A complete, easy-to-use Point of Sale and business management system built for
**Classical Construction, Hardware & Auto Spares**, customized for hardware
stores operating in Zambia. Runs entirely on your own computer using
XAMPP or WAMP — no internet connection required for daily sales.

---

## ✅ What's included

- **Sell / POS screen** — fast checkout with product search, categories, barcode scanning, cart, and receipt printing
- **Multiple payment methods** — Cash, Airtel Money, MTN Mobile Money, Zamtel Money, Bank Transfer, Card (with reference number & phone tracking for mobile money)
- **VAT** — enable/disable and adjust the percentage anytime from Settings; VAT-inclusive and VAT-exclusive figures shown on receipts and reports
- **Inventory management** — products, categories, units (Bags, Litres, Meters, Rolls, etc.), stock levels, low-stock alerts, stock adjustments
- **Barcode scanning & label printing** — scan items at checkout with any USB barcode scanner, or print your own barcode labels for stock that doesn't have one
- **Customers & Credit Sales** — approve credit sales, track balances, record part-payments, see who owes what
- **Automated receipt delivery** — email and/or WhatsApp a copy of the receipt to customers automatically right after checkout, no extra clicks needed
- **SMS payment reminders** — send credit customers an SMS nudge (individually or in bulk) when their balance is outstanding, via the Africa's Talking gateway
- **Invoices** — for contractors and companies, with due dates, part-payments, and printable invoices
- **Reports** — daily/monthly sales, profit & loss, VAT, mobile money collections, cash flow, credit customers, stock valuation, best sellers
- **Staff accounts** — Admin, Manager, and Cashier/Worker roles, each seeing only what they need
- **Backup & Export** — one-click database backup/restore, CSV export for Excel, PDF export via browser print
- **Your logo** everywhere — login screen, dashboard, receipts, and invoices

---

## 🖥️ Requirements

- **XAMPP** (Windows/Mac/Linux) or **WAMP** (Windows) — free download from apachefriends.org or wampserver.com
- A web browser (Chrome, Edge, Firefox)

No coding knowledge is required to run it — just follow the steps below.

---

## 🚀 Setup Instructions (XAMPP)

1. **Install XAMPP** if you haven't already, and open the XAMPP Control Panel.
2. Click **Start** next to **Apache** and **MySQL**.
3. Copy the entire `classical_pos` folder into your XAMPP `htdocs` folder:
   - Windows: `C:\xampp\htdocs\classical_pos`
   - Mac: `/Applications/XAMPP/htdocs/classical_pos`
4. Open your browser and go to: **http://localhost/phpmyadmin**
5. Click **New** (left sidebar) to create a database, or simply click the
   **Import** tab, choose **`sql/schema.sql`** from the `classical_pos` folder,
   and click **Go**. This automatically creates the `classical_pos` database
   with all tables and two starter accounts.
6. Open your browser and go to: **http://localhost/classical_pos**
7. Log in with:
   - **Admin:** username `admin` / password `admin123`
   - **Cashier:** username `cashier` / password `cashier123`
8. **Change these default passwords immediately** from *Staff Accounts* (admin only).

### WAMP users
Same steps as above — copy the folder into `www` instead of `htdocs`, and use
`http://localhost/classical_pos` once WAMP's icon is green.

### If you see a "Database connection failed" message
Open `config/db.php` and check that `DB_USER` and `DB_PASS` match your MySQL
login (XAMPP/WAMP defaults are user `root` with a blank password, which is
already set for you).

### Already had the system installed before this update?
You don't need to reinstall from scratch. In phpMyAdmin, open your existing
`classical_pos` database, click the **SQL** tab, and run whichever migration
files you haven't applied yet (running one that's already applied is
harmless — it will just show a few "column already exists" notices you can
ignore):
- `sql/migration_barcode_sms.sql` — barcode scanning + SMS payment reminders
- `sql/migration_email_whatsapp.sql` — automated email & WhatsApp receipts

Then just replace the PHP files with the new ones. Fresh installs only ever
need `sql/schema.sql`, which already includes everything.

---

## 👤 User Roles

| Role | Can do |
|---|---|
| **Admin** | Everything: settings, staff accounts, backups, reports, all sales |
| **Manager** | Inventory, reports, customers, invoices, credit, sales — no settings/staff/backups |
| **Cashier / Worker** | Sell products, view dashboard, view customers, sales history |

Create more staff logins under **Staff Accounts** (admin only).

---

## 💰 Setting up VAT, Currency & Store Details

Go to **Business Settings** (admin only) to set:
- Store name, address, phone, email
- TPIN and VAT number (for your receipts)
- Currency symbol (defaults to `K` for Zambian Kwacha)
- Enable/disable VAT and set the percentage
- Upload your logo
- Customize the receipt footer message

---

## 📷 Barcode Scanning

Any regular USB barcode scanner works out of the box — it types the barcode
like a keyboard and presses Enter, no special drivers needed. No USB scanner
on hand? Use the **camera button** (📷) next to the scan box instead — it
uses a phone or laptop's own camera to read the barcode, no extra app needed
(needs internet the first time it loads, then works fine).

- **At checkout:** click into the green "Scan barcode" box on the *Sell / POS*
  screen and scan the item — it's added to the cart automatically. Or tap the
  camera icon and point the camera at the barcode.
- **New products:** when adding a product, click into the *Barcode* field and
  scan the item's existing barcode (USB scanner or camera button), or leave
  it blank and the system will generate one automatically.
- **Printing your own labels:** go to *Products & Stock* → *Print Barcode
  Labels*, tick the products you want, set a quantity per product, click
  *Generate Labels*, then *Print*. Works well with standard 40mm × 25mm label
  sheets.

## 📱 Using the System on a Phone

The whole system works in a phone's web browser too, with a layout that
adapts to the smaller screen — a tap-out menu instead of a full sidebar, and
the checkout screen stacks nicely instead of squeezing sideways.

**Requirements:**
- The phone must be on the **same WiFi network** as the computer running
  XAMPP/WAMP (a phone on mobile data alone can't reach it).
- On the computer, find its local network IP address (Windows: `ipconfig`,
  Mac: `ifconfig` or System Settings → Network) — something like
  `192.168.1.20`.
- On the phone's browser, go to `http://192.168.1.20/classical_pos` (using
  the real IP address instead).
- If it doesn't load, check your computer's firewall isn't blocking incoming
  connections on port 80, and that Apache in XAMPP is set to listen on all
  network interfaces (this is the default).

A phone doesn't have a USB barcode scanner, so use the **camera button** (📷)
on the POS screen instead — this makes a spare phone a handy second checkout
point during busy periods.

## 📲 SMS Payment Reminders

Sends a text message to credit customers reminding them what they owe, using
[Africa's Talking](https://africastalking.com) — a pay-as-you-go SMS gateway
widely used across Zambia. **This feature needs an internet connection at the
moment a reminder is sent**; everything else in the system keeps working
offline as normal.

**Setup:**
1. Create a free account at africastalking.com and note your **username** and
   **API key** (and buy some SMS credit).
2. Go to **Business Settings** (admin only) → tick **Enable SMS payment
   reminders** → enter your username and API key → adjust the message
   template if you like → **Save Settings**.

**Sending reminders:**
- Go to **Credit Sales** → click the 💬 button next to any customer to send
  them a reminder immediately, or click **Send Reminders to All Overdue/Open
  Balances** to message everyone who currently owes money in one go.
- Every attempt (sent or failed) is logged at the bottom of the Credit Sales
  page so you can see what went out and when.

---

## 📧 Automated Receipt Delivery (Email & WhatsApp)

Automatically emails and/or WhatsApps a copy of the receipt to a customer
right after checkout — no extra clicks needed at the till. It works whenever
a customer's email or phone is on file (or entered for a walk-in sale at
checkout) and the relevant channel below is switched on. **Both need an
internet connection at the moment a sale completes**; everything else keeps
working offline as normal, and a failed send never blocks or cancels the sale.

### Email setup (SMTP)
Works with Gmail, Outlook, Zoho, or your own business email/hosting.
1. Go to **Business Settings** (admin only) → tick **Enable email receipts**.
2. For Gmail: host `smtp.gmail.com`, port `587`, encryption `TLS`, and use an
   [App Password](https://myaccount.google.com/apppasswords) as the SMTP
   password (not your normal Gmail password — Google blocks that for apps).
3. Enter the **From Email** and **From Name** customers will see, then
   **Save Settings**.

### WhatsApp setup (Meta Business Cloud API)
This is a real business messaging API from Meta, with a small per-message
cost outside the free tier, and requires a one-time setup:
1. Create a Meta Business Account and a WhatsApp Business Account at
   [business.facebook.com](https://business.facebook.com), then set up the
   [WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/cloud-api)
   to get your **Phone Number ID** and an **access token**.
2. In Meta Business Manager, create and submit a **message template** for
   approval (usually approved within minutes to a few hours) with exactly
   4 body placeholders, for example:
   > Hello {{1}}, thank you for shopping at {{4}}! Your receipt {{2}} for a
   > total of {{3}} has been processed. We appreciate your business!
3. Once approved, go to **Business Settings** → tick **Enable WhatsApp
   receipts** → enter the Phone Number ID, access token, template name, and
   language code → **Save Settings**.

### Customer contact details
- For registered customers, add their **email** under **Customers** — their
  phone number (already required for credit sales) doubles as their WhatsApp
  number automatically.
- For walk-in sales, two optional fields appear on the POS screen — **Email**
  and **Phone (for WhatsApp)** — fill either in if the customer wants a copy.
- Selecting a registered customer at checkout hides these fields and shows a
  note confirming their saved details will be used instead.

### Checking delivery status
Open any receipt (**Sales History** → click a receipt) to see a **Receipt
Delivery** panel showing what was sent, to which email/number, and whether
it succeeded — with a **Resend** button if you need to try again.

---

## 🧾 Daily Use — Quick Guide

**Making a sale:** Go to *Sell / POS* → click products to add to cart → choose
customer (or leave as walk-in) → choose payment method → for mobile money,
enter the phone number and transaction reference → click *Complete Sale* →
the receipt appears automatically and can be printed.

**Selling on credit:** In the cart, switch *Sale Type* to *Credit Sale (pay
later)*. You must pick a registered customer (add one first under
*Customers* if needed). The amount owed is tracked automatically under
*Credit Sales*.

**Recording a credit or invoice payment:** Go to *Credit Sales* or *Invoices*,
find the customer, click *Record Payment*, and enter the amount and method.

**Restocking:** Go to *Products & Stock* → find the item → menu (⋮) →
*Adjust Stock* → choose *Stock In* and enter the quantity delivered.

**Backing up your data:** Go to *Backup & Export* → *Download Full Backup*.
Save this file somewhere safe (USB drive, cloud storage, email to yourself)
regularly, ideally every day or week.

---

## 📁 Folder Structure

```
classical_pos/
├── config/db.php          Database connection settings
├── sql/schema.sql         Full database structure + starter accounts
├── includes/              Shared header, sidebar, footer, helper functions
├── assets/                Logo, CSS
├── login.php, dashboard.php, pos.php, ...   Application pages
```

---

## 🔒 Security Notes

- Change the default admin and cashier passwords immediately after setup.
- This system is designed to run on a local computer/network. If you ever
  expose it to the internet, use HTTPS and a strong MySQL password.
- Regularly download backups — see *Backup & Export*.

---

**Classical Construction, Hardware & Auto Spares — Your building partner!!**
