# 🎡 Phone Number Raffle Website

A complete raffle/lottery website for collecting phone numbers and randomly selecting a winner.

## 🎯 Features

### 👤 User Page (index.html)
- **Phone Entry Form** - Users enter their phone number and optional name
- **Countdown Timer** - Shows remaining time for entries
- **One Entry Per Device** - Prevents duplicate entries using browser storage
- **Local Storage** - Phone numbers stored securely in browser (no server needed)
- **Auto-Lockout** - Even if user closes and reopens the page, they can't enter again

### ⚙️ Admin Panel (admin.html)
- **Password Protected** - Admin access with PIN (default: `admin123`)
- **Timer Control** - Set hours and minutes for entry period
- **Entry Count** - Real-time display of number of entries
- **Animated Wheel Spinner** - Beautiful spinning wheel to select random winner
- **Winner Display** - Shows selected winner's phone number and name
- **Entries List** - View all submitted entries with timestamps

## 🚀 How to Use

### 1. **User Entry Page**
   - Open `index.html` in your browser
   - Enter phone number and name
   - Click "Submit Entry"
   - You'll see a confirmation message
   - Try refreshing or closing the page - you won't be able to enter again!

### 2. **Admin Setup**
   - Open `admin.html`
   - Enter admin password: `admin123`
   - Set timer duration (hours + minutes)
   - Click "Start Timer"

### 3. **Running the Raffle**
   - Your users can now submit entries
   - Watch the timer count down
   - Admin panel shows live entry count
   - When ready, click "🎲 SPIN THE WHEEL"
   - The wheel spins and randomly selects a winner
   - Winner appears in a popup

## 📱 Technical Details

### Data Storage
- All data stored in **browser localStorage**
- Automatically syncs across tabs/windows
- Persists until you manually clear it

### localStorage Structure
```javascript
{
  "raffle_data": {
    "timerEndTime": 1234567890000,  // Timestamp when entries close
    "entries": [
      {
        "phone": "+1 (555) 123-4567",
        "name": "John Doe",
        "timestamp": "5/2/2026, 3:45:30 PM",
        "id": 1234567890
      }
    ]
  },
  "has_submitted_entry": "true"  // Prevents re-entry from same device
}
```

### Important Settings

**Admin Password** (admin.html, line ~395):
```javascript
const ADMIN_PASSWORD = "admin123";
```
Change this to your desired password!

## 🔧 Customization

### Change Admin Password
Edit `admin.html` and find this line:
```javascript
const ADMIN_PASSWORD = "admin123";
```
Replace `"admin123"` with your desired password.

### Colors & Styling
- Primary color: `#667eea` (purple)
- Accent colors: Change in CSS sections at top of each HTML file

### Wheel Colors
Edit the `colors` array in `admin.html` spin wheel function:
```javascript
const colors = [
    '#FF6B6B', '#4ECDC4', '#45B7D1', ...
];
```

## ⚡ Quick Start

1. Save both files (`index.html` and `admin.html`) in same folder
2. Open `index.html` in browser
3. Submit a test entry
4. Open `admin.html` → Enter password `admin123`
5. Set timer and start
6. Add more test entries
7. Click "SPIN THE WHEEL" to select winner!

## 💾 Clearing Data

To start fresh:
1. Open browser DevTools (F12)
2. Go to Application → Local Storage
3. Find your website domain
4. Delete `raffle_data` and `has_submitted_entry` entries

## 🌐 Deployment

This is a **completely client-side** application:
- ✅ No server needed
- ✅ No database needed
- ✅ No special hosting required
- ✅ Works on any web host (GitHub Pages, Netlify, etc.)

## 🔒 Security Notes

- Password is visible in HTML source (fine for internal admin use)
- For public deployments, consider adding backend authentication
- LocalStorage is per-domain, so multiple websites won't interfere

## 📝 Features Included

✅ Phone number entry form
✅ Local data storage with no server
✅ Timer countdown (hours & minutes)
✅ Auto-lockout after timer expires
✅ Prevent duplicate entries per device
✅ Admin panel with password
✅ Animated spinning wheel
✅ Random winner selection
✅ Real-time entry count
✅ Full entries history
✅ Mobile responsive design
✅ Beautiful UI with gradients

## 🎨 Browser Compatibility

Works on all modern browsers:
- Chrome/Edge ✅
- Firefox ✅
- Safari ✅
- Mobile browsers ✅

Enjoy your raffle! 🎉
