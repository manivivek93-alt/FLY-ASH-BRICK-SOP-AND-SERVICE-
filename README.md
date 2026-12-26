# SK BRICKS ERP — Full Setup

A mobile-friendly, single-page HTML/CSS/JavaScript ERP for SK BRICKS.

## Modules
- Dashboard and business overview
- Billing with customer, material, rate, GST, payment and dispatch details
- Daily brick production for 6-inch and 8-inch fly ash bricks
- Stock and materials: opening, inward, outward, damage and closing stock
- M-Sand, P-Sand, White P-Sand, 40mm, 30mm and 20mm aggregate catalogue
- Customer accounts and outstanding balances
- Collections: cash, UPI and bank
- Vehicle dispatch register: vehicle number/type, driver, phone, licence and destination
- Purchases and suppliers
- Expenses: labour, fuel, transport and other costs
- Daily, weekly/monthly-style date-filtered reports and daily closing
- JSON backup and restore
- Optional Firebase Authentication + Firestore cloud sync

## Run on a phone or computer
1. Download `index.html`.
2. Open it in Chrome or another modern browser.
3. Enter your actual opening stock, customer and business details before using billing.
4. Export JSON backups regularly. Local data is saved in that browser on that device.

## Publish on GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Open the website URL displayed in the Pages section.

## Enable cloud sync (multiple devices)
Cloud sync is optional and requires your own Firebase project:
1. Create a Firebase project at https://console.firebase.google.com/.
2. Add a Web App and copy its web config (API key, Auth domain, Project ID and App ID).
3. In Firebase Authentication, enable **Email/Password**.
4. In Cloud Firestore, create a database.
5. Publish the membership-controlled Firestore rules shown inside **Masters & Backup → Cloud Sync setup** in the ERP.
6. Create the authorized user accounts in Firebase Authentication.
7. Each authorized user must sign in once. In Firestore, create `companies/YOUR_COMPANY_ID/members/USER_UID` for each authorized user. Set a field such as `role: "admin"`.
8. In ERP → Masters & Backup, enter the Firebase web config, company ID, email and password, then choose **Sign in & sync**.
9. Use the exact same company ID on all devices. Each device/user needs an authorized membership document.

Do not use public read/write Firestore rules. Do not put Firebase service-account private keys in browser code. The web config is intended for client apps; database access must be protected by Authentication and Firestore rules.

## Important operating notes
- The app is local-first. Cloud sync is not connected until you configure Firebase.
- Enter real opening stock. New catalogue items start at zero stock.
- Use one bill-and-dispatch transaction for each customer delivery. The bill workflow reduces stock and captures the vehicle/driver details. Do not separately deduct the same delivery again through a manual stock-out adjustment.
- Default units are Nos for bricks and Load for sand/aggregates; change material units to match your actual business practice.
- This is an operational management tool, not statutory accounting, tax filing, e-invoicing or a guarantee of GST compliance. Confirm tax settings and invoice requirements with your accountant.
