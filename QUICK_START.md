# Quick Start Guide - PHP Quiz Application

## ⚠️ PHP Not Detected
PHP is not currently installed on your system. Here are your options:

## Option 1: Install PHP (Recommended)

### Download PHP for Windows
1. Go to: https://windows.php.net/download/
2. Download "VS16 x64 Non Thread Safe" ZIP
3. Extract to `C:\php`
4. Add `C:\php` to your System PATH environment variable

### Quick Test
```powershell
php -v
```

### Run the Application
```powershell
cd C:\Users\OS\Desktop\1.-Dynamic-Quiz-Application-with-Timer-and-Result-Analysis\quiz-app
php -S localhost:8000
```

Then open: **http://localhost:8000**

---

## Option 2: Install XAMPP (Easiest - All-in-One)

### Download & Install
1. Download from: https://www.apachefriends.org/
2. Install XAMPP
3. Copy `quiz-app` folder to `C:\xampp\htdocs\`
4. Start Apache from XAMPP Control Panel
5. Open: **http://localhost/quiz-app**

---

## Option 3: Use the Standalone Version (No PHP Required)

The application can still run without PHP backend using the original JavaScript version.

### Create Standalone Version:
I can create a version that works without PHP but uses the original local JavaScript question bank.

---

## What Changed with PHP?

### ✅ New Features with PHP Backend:
- **Dynamic question loading** from server
- **Result submission** and storage
- **Performance grading** (Excellent, Good, Fair, Needs Improvement)
- **Pass/Fail status** (50% threshold)
- **Quiz history logging** in `logs/quiz_results.json`
- **RESTful API** for questions and submissions

### 📁 New Files Created:
- `api/questions.php` - Question API endpoint
- `api/submit.php` - Result submission endpoint
- `README_PHP.md` - Detailed PHP documentation
- `script.js` - Updated to use PHP backend

---

## Testing Checklist

Once PHP is running:

1. ✅ Select category and difficulty
2. ✅ Click "Start Quiz"
3. ✅ Answer questions (timer should work)
4. ✅ Submit quiz
5. ✅ View results with performance grade
6. ✅ Check `logs/quiz_results.json` for saved results

---

## Need Help?

### Check PHP Version
```powershell
php -v
```

### Test PHP Installation
```powershell
php -r "echo 'PHP is working!';"
```

### View Quiz Logs
```powershell
Get-Content quiz-app\logs\quiz_results.json
```

---

## Alternative: Revert to JavaScript-Only Version

If you prefer not to use PHP, I can restore the application to work entirely with JavaScript (no backend required).
