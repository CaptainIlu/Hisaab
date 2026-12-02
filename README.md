# Hisaab 🏠

> A mobile-first Progressive Web App (PWA) designed for flatmates to track shared monthly expenses, automate static monthly bills (Society, Electricity, Maid, Cook, Gas, WiFi), batch groceries twice a month (1-15 & 16-End), and seamlessly track & sync expenses into Splitwise.

---

## ✨ Features Built for Your Workflow

### 1. 📅 Monthly Tracking & Deep Analysis
- **Month Stepper**: Easily navigate between months (`‹ Nov 2026 ›`) with instant recalculation.
- **Monthly Net Settlement Balance**: Instantly see who paid what and who owes whom (e.g., *"Flatmate owes you ₹4,200"* or *"You owe Flatmate ₹1,500"*).
- **Interactive Visual Breakdown**:
  - SVG category donut chart with center total.
  - Ranked category spend list with proportional progress bars.
  - Payment contribution ratio visualizer (Your share vs Flatmate's share).
  - Daily average spend metric.

### 2. ⚡ Monthly Flat Bills Tracking (Statement Due-Date Engine)
- Recurring apartment bills (Society Dues, Electricity, Maid, Cook, Gas, WiFi) are tracked by their scheduled statement dates (e.g. WiFi on the 10th, Electricity on the 18th).
- As each bill becomes due, Hisaab flags it in the **"Monthly Flat Bills · Needs Update"** section (e.g., *"Statement date 18-11-2026 · not updated after 8 days"*).
- Tapping **"Add Bill Details"** opens an inline confirmation modal to quickly enter the exact amount (crucial for fluctuating bills like Electricity) or skip that bill for the month.
- **Fully Configurable in Settings**: Add, edit, remove, or change default amounts, day of month (1-31), and payers for recurring bills anytime.

### 3. 🔄 Splitwise Sync Tracker & Direct API Integration
- **Direct Splitwise API Sync (No Copy-Paste Needed)**:
  - Connect your Splitwise account with your Personal API Key in Settings.
  - Choose your flat group and map you & your flatmate.
  - Push individual flat bills or collective grocery batches directly into Splitwise with a single tap of **`[⚡ Sync to Splitwise]`** or **`[⚡ Sync All (API)]`**!
  - Built-in proxy in `server.py` ensures seamless zero-CORS sync over local Wi-Fi, with custom proxy support for web deployments.
- **Bi-Monthly Collective Grocery Batches (1-15th & 16th-End)**:
  - Record daily groceries (Blinkit, Zepto, Milk, Supermarket) individually as they happen.
  - In the **Splitwise** tab, they automatically roll up into two neat collective cycles:
    - **Cycle 1 (1st – 15th)**: Total spend, who paid what (e.g. Shivam ₹2,350, Sanket ₹1,100), and a single **`[⚡ Sync to Splitwise]`** button!
    - **Cycle 2 (16th – End of month)**: Same collective breakdown & 1-tap batch sync.
  - **`[Copy for Splitwise]` per batch**: Instantly copies the collective total, payer breakdown, and individual receipt details formatted for Splitwise (100% reliable zero-setup fallback).
  - **Master "Copy Summary"**: Formats the entire month's pending expenses with groceries rolled up collectively into Cycle 1 & Cycle 2, and non-grocery flat bills listed individually.
- **Instant Status Badge on Every Expense**: Toggle between `○ Splitwise` (pending) and `✓ In Splitwise` (synced) with a single tap.
- **Interactive Checklist**: As you enter expenses on your phone's Splitwise app, tap checkboxes to mark them synced.
- **"Mark All Added"**: 1-tap batch completion once your monthly sync is finished.

### 4. 🔍 Instant Search & Category Filters
- **Real-time Search Bar**: Type to filter expenses instantly by title, category, notes, amount, or payer.
- **Horizontal Category Pills**: Tap any category pill (with live month counts) to focus exclusively on Groceries, Electricity, Society, Maid, etc.

### 5. 📱 100% Mobile-First PWA (Phone Native Feel)
- Designed following clean design principles: touch targets (44px+), no clunky UI or neon glow.
- **Refined Nordic Paper Aesthetic**: Warm linen background (`#f6f4ee`), clean typography, crisp touch targets (44px+), and dark pine teal accent with warm amber highlights.
- Tactile bottom sheets for expense creation and editing.
- Bottom navigation with dynamic badge indicators.
- iPhone safe-area padding (`env(safe-area-inset-bottom)`) for edge-to-edge screens.
- Offline-ready with Service Worker (`sw.js`) and Web App Manifest (`manifest.json`).
- Full local persistence (`localStorage`) + JSON Data Backup Export & Import.

---

## 🌐 Deploy to GitHub Pages (Free Hosting & Mobile Install)

Hisaab is 100% static, uses relative paths, and comes pre-configured with `.nojekyll`, `404.html`, and an automated GitHub Actions deployment workflow.

### 1. Create a Repository on GitHub
1. Go to [github.com/new](https://github.com/new).
2. Name your repository (e.g. `hisaab` or `Splitwise`).
3. Choose **Public** (or Private if you have GitHub Pro/Enterprise).
4. Do **not** check "Initialize with README", then click **Create repository**.

### 2. Push Your Local Code
Run these commands from this directory in your terminal:

```bash
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/<YOUR_REPO_NAME>.git
git branch -M main
git push -u origin main
```

### 3. Turn on GitHub Pages (Takes 10 Seconds)
1. Go to your GitHub repository on github.com.
2. Click **Settings** ➔ **Pages** (in the left sidebar).
3. Under **Build and deployment** ➔ **Source**:
   - Choose **GitHub Actions** (recommended — uses the included automated workflow), **OR**
   - Choose **Deploy from a branch** ➔ select `main` branch ➔ folder `/ (root)` ➔ click **Save**.
4. In about 30 seconds, your PWA will be live at:
   ```
   https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPO_NAME>/
   ```
5. Open that link on your phone in Safari or Chrome, tap **"Add to Home Screen"**, and you have your app running anywhere, anytime!

---

## 🚀 Local Usage on Wi-Fi (Alternative)

### Step 1: Start the Local Server
From this project directory in your terminal, run:

```bash
python3 server.py
```

The terminal will display your machine's local Wi-Fi address, for example:
```
📱 ON YOUR PHONE (Same Wi-Fi network):
   👉 Open: http://192.168.1.15:8080

💻 ON THIS MAC:
   👉 Open: http://localhost:8080
```

### Step 2: Open & Install on Your Phone
Make sure your phone is connected to the same Wi-Fi network as your Mac.

#### 🍏 On iPhone / iOS (Safari):
1. Open Safari and go to the URL shown in your terminal (e.g., `http://192.168.1.15:8080`).
2. Tap the **Share** button (the square with an arrow pointing up at the bottom).
3. Scroll down and tap **"Add to Home Screen"**.
4. Hisaab will now appear on your home screen with its custom app icon and launch full-screen like a native iOS app!

#### 🤖 On Android (Chrome):
1. Open Google Chrome and navigate to the local URL.
2. Tap the three dots menu (**⋮**) in the top right corner.
3. Tap **"Install app"** or **"Add to Home screen"**.

---

## ⚙️ Configuration & Customization

Under the **Settings** tab in the app:
- **Flatmate Names**: Change names (e.g., "Shivam" & "Rahul"). All buttons, split calculations, and copy exports will update to use the configured names.
- **Currency**: Switch between `₹`, `$`, `€`, `£`, etc.
- **Static Monthly Templates**: Customize your monthly recurring templates, change their estimated amounts, or add new ones (e.g., Water Cans, Netflix, Newspaper, Cleaner, etc.).
- **Merchants & Default Categories**: Configure your go-to merchants (e.g., Blinkit, Zepto, DMart, Bisleri, Urban Company) with default categories for 1-tap quick-picks and automatic categorization when logging expenses.
- **Auto JSON File Sync (GitHub Gist & Local Disk/Server)**:
  - **GitHub Gist Sync**: Connect a GitHub token (`gist` scope) to automatically push every entry to a private `hisaab_data.json` Gist and keep your iPhone PWA & Chrome in sync.
  - **Local JSON Auto-Save**: On Desktop Chrome/Edge, link a `.json` file directly on disk (via File System Access API), or run `server.py` to auto-write `hisaab_data.json` locally.
- **Data Backup**: Export a JSON file of your expenses anytime, or restore from a previous backup.
