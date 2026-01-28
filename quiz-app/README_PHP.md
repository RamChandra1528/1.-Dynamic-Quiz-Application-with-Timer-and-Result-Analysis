# Quiz Application - PHP Backend Setup

## Overview
The quiz application now uses PHP backend for dynamic question loading and result submission.

## Requirements
- PHP 7.4 or higher
- Web server (Apache, Nginx, or PHP built-in server)

## File Structure
```
quiz-app/
├── api/
│   ├── questions.php    # Fetches questions based on category/difficulty
│   └── submit.php       # Handles quiz result submission
├── logs/
│   └── quiz_results.json # Stores all quiz results (auto-created)
├── index.html
├── script.js            # Updated to use PHP API
├── style.css
└── logo.jpg
```

## Setup Instructions

### Option 1: Using PHP Built-in Server (Recommended for Development)

1. Open PowerShell in the quiz-app directory
2. Start the PHP server:
   ```powershell
   php -S localhost:8000
   ```
3. Open browser and navigate to: `http://localhost:8000`

### Option 2: Using XAMPP/WAMP

1. Copy the `quiz-app` folder to your XAMPP `htdocs` directory
2. Start Apache server
3. Navigate to: `http://localhost/quiz-app`

### Option 3: Using IIS (Windows)

1. Enable IIS and PHP in Windows Features
2. Configure PHP in IIS
3. Point IIS site to the quiz-app folder

## API Endpoints

### GET /api/questions.php
Fetches questions filtered by category and difficulty.

**Parameters:**
- `category` (string): math, science, or general
- `difficulty` (string): easy, medium, or hard

**Example:**
```
GET /api/questions.php?category=math&difficulty=easy
```

**Response:**
```json
{
  "success": true,
  "count": 3,
  "questions": [...]
}
```

### POST /api/submit.php
Submits quiz results and returns performance analysis.

**Request Body:**
```json
{
  "category": "math",
  "difficulty": "easy",
  "totalQuestions": 3,
  "correctAnswers": 2,
  "incorrectAnswers": 1,
  "totalTime": 45,
  "timePerQuestion": [15, 15, 15]
}
```

**Response:**
```json
{
  "success": true,
  "submission": {
    "timestamp": "2026-01-28 12:00:00",
    "category": "math",
    "difficulty": "easy",
    "score": 66.67,
    ...
  },
  "performance": {
    "grade": "Good",
    "passed": true
  }
}
```

## Features

### Backend (PHP)
- ✅ Dynamic question filtering by category and difficulty
- ✅ RESTful API endpoints
- ✅ Result submission and storage
- ✅ Performance grading (Excellent, Good, Fair, Needs Improvement)
- ✅ Pass/Fail status (50% threshold)
- ✅ JSON file logging of all quiz attempts
- ✅ CORS headers for cross-origin requests

### Frontend (JavaScript)
- ✅ Async/await API calls
- ✅ Error handling and fallback display
- ✅ Dynamic question loading from backend
- ✅ Result submission with performance feedback
- ✅ All original features maintained (timer, charts, navigation)

## Quiz Result Logs
All quiz attempts are saved to `logs/quiz_results.json` with:
- Timestamp
- Category and difficulty
- Score and performance metrics
- Time analysis

## Troubleshooting

### "Failed to load questions"
- Ensure PHP server is running
- Check PHP error logs
- Verify file permissions on api folder

### CORS Errors
- Use PHP built-in server or configure CORS on your web server
- Headers are already set in PHP files

### Results not saving
- Check write permissions on logs folder
- Verify PHP has permission to create directories

## Adding New Questions
Edit `api/questions.php` and add new question objects to the `$questions` array:

```php
[
    'id' => 10,
    'category' => 'science',
    'difficulty' => 'medium',
    'text' => 'Your question here?',
    'options' => ['Option 1', 'Option 2', 'Option 3', 'Option 4'],
    'correctIndex' => 0,
]
```

## Future Enhancements
- MySQL/PostgreSQL database integration
- User authentication
- Quiz history dashboard
- Question management admin panel
- Real-time leaderboard
