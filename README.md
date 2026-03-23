# 🍜 Yangpyeong Haejang Guk - Delivery Management System

A complete motorcycle delivery tracking app with admin dashboard and driver portal.

## ✨ Features

### Admin Panel
- **Dashboard** — Today's sales, total revenue, active orders, grand total
- **Deliveries** — Create, track, search, filter all orders
- **Earnings** — Daily/weekly breakdown with 7-day chart, Excel export
- **Drivers** — Add/remove drivers, view per-driver stats
- **Admin Panel** — Full control:
  - 👥 **Users** — View/edit/add/delete all users, change passwords & roles
  - 📋 **Transactions** — Edit any order (customer, fees, status, driver)
  - 📜 **Activity Logs** — Full audit trail of every action
  - ⚙️ **Settings** — Restaurant name, default fees, sound toggle, factory reset

### Driver Portal
- View assigned deliveries only
- Status flow: **Pending → Picked Up → En Route → Delivered**
- Take proof-of-delivery photos with camera
- View personal earnings

### Other Features
- 🔔 Sound effects for order creation, pickup, en route, and delivery
- 🎉 Confetti celebration animation on delivery completion
- 📋 Auto order numbers: `ORD-MM-YYYY-001` (resets monthly)
- 📥 Excel/CSV export with summary & driver breakdown
- 🔄 Reset & Archive (exports CSV then clears data)
- 📷 Proof-of-delivery camera capture
- 📱 Mobile-optimized UI

## 🔐 Default Accounts

| Role   | Username | Password   |
|--------|----------|------------|
| Admin  | admin    | admin123   |
| Driver | driver   | driver123  |

> ⚠️ Change passwords after first login via Admin Panel → Users

---

## 🚀 Deploy to Netlify

### Method 1: Drag & Drop (Easiest!)

#### Step 1: Install Node.js
- Go to **https://nodejs.org**
- Download the **LTS** version
- Install it (just click Next through the installer)

#### Step 2: Build the project
- Extract this zip file to a folder on your computer
- Open **Terminal** (Mac) or **Command Prompt** (Windows)
- Navigate to the folder:

```bash
cd path/to/yangpyeong-delivery
```

- Install dependencies:

```bash
npm install
```

- Build the project:

```bash
npm run build
```

This creates a `build` folder.

#### Step 3: Deploy to Netlify
1. Go to **https://app.netlify.com/drop**
2. **Drag the `build` folder** from your computer into the browser
3. Wait 30 seconds — your site is live! 🎉
4. Netlify gives you a URL like `random-name.netlify.app`

#### Step 4: (Optional) Custom domain
1. In Netlify dashboard → **Domain settings**
2. Click **Add custom domain**
3. Follow the DNS instructions
4. Free HTTPS is automatic!

---

### Method 2: GitHub + Auto-Deploy

1. Push this project to a GitHub repository
2. Go to **https://app.netlify.com**
3. Click **"Add new site"** → **"Import an existing project"**
4. Connect GitHub → select your repo
5. Build settings are auto-detected from `netlify.toml`
6. Click **Deploy site**
7. Every push to GitHub will auto-deploy!

---

### Method 3: Netlify CLI

```bash
npm install -g netlify-cli
npm install
npm run build
netlify deploy --prod --dir=build
```

---

## 📱 Mobile Access

Share the Netlify URL with your drivers. They can:
- Open it in their phone browser
- Add to home screen for app-like experience
- Use the camera for proof-of-delivery photos

## ⚠️ Important Notes

- Data is stored in the browser's **localStorage**
- Each device/browser has its **own separate data**
- Admin and drivers on different phones will NOT share data
- Use **Excel Export** regularly to back up your data
- Use **Reset & Archive** at month end to export and start fresh
- Upload exported CSV files to Google Drive for safekeeping

## 🔄 Monthly Workflow

1. End of month: Go to **Dashboard** → click **🔄 Reset & Archive**
2. A CSV file downloads automatically
3. Upload the CSV to **Google Drive** for records
4. App data is cleared — fresh start for the new month!
