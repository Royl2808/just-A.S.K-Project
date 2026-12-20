# A.S.K — פלטפורמת קהילה חכמה לסטודנטים 🎓

מערכת קהילה לסטודנטים הכוללת פורום שאלות ותשובות עם תיוג אוטומטי מבוסס NLP,
לוח משרות מהתעשייה, שיתוף חומרי לימוד, מכירת ציוד יד שנייה, הודעות פרטיות,
פאנל ניהול — וסוכן AI מבוסס RAG שעונה על שאלות מתוך תקנוני המכללה.

## ארכיטקטורה

| רכיב | טכנולוגיה | פורט |
|---|---|---|
| Frontend | React (Vite) | 5173 |
| Backend API | FastAPI (Python) | 8000 |
| מסד נתונים | MongoDB | 27017 |
| אוטומציה ו-AI | n8n (תיוג אוטומטי + סוכן RAG) | 5678 |
| מודל שפה ו-Embeddings | Google Gemini API | — |

זרימה עיקרית: React ↔ FastAPI ↔ MongoDB, כאשר FastAPI פונה ל-n8n עבור
תיוג אוטומטי של שאלות חדשות ועבור שאילתות לסוכן ה-AI. סוכן ה-RAG שולף
תשובות ממאגר וקטורי שמוזן מקבצי PDF של תקנוני המכללה.

## דרישות מוקדמות

יש להתקין מראש:

1. **Python 3.10+** — https://www.python.org/downloads
2. **Node.js 18+ (כולל npm)** — https://nodejs.org
3. **MongoDB Community Server** (רץ מקומית על פורט 27017) — https://www.mongodb.com/try/download/community
4. **n8n** — `npm install -g n8n` (או הרצה ב-Docker)
5. **מפתח Google Gemini API** (חינמי) — https://aistudio.google.com/apikey

## התקנה

### 1) Backend (FastAPI)

מתוך תיקיית השורש של הפרויקט:

```bash
pip install -r requirements.txt
```

**משתני סביבה (מומלץ):** העתיקו את `.env.example` לקובץ בשם `.env` באותה
תיקייה ומלאו ערכים (מפתח JWT, טוקן n8n פנימי, מפתח Gemini). הפרויקט ירוץ
גם ללא `.env` עם ערכי ברירת מחדל לפיתוח.

### 2) Frontend (React)

```bash
cd frontend
npm install
```

הערה: תיקיית `node_modules` אינה כלולה בהגשה בכוונה — הפקודה
`npm install` יוצרת אותה מחדש מתוך `package.json`.

### 3) n8n — ייבוא ה-Workflows

1. הריצו `n8n` ופתחו את הממשק בכתובת http://localhost:5678
2. ייבאו את קבצי ה-workflow המצורפים (Workflows → Import from File):
   - `PDF RAG Chatbot with Gemini.json` — סוכן ה-RAG + קליטת מסמכים
   - workflow התיוג האוטומטי (auto-tag)
3. הגדירו Credentials:
   - **Google Gemini (PaLM) API** — הדביקו את מפתח ה-API שלכם.
     המפתח נדרש בשלושה צמתים (Chat Model + שני צמתי Embeddings).
   - **MongoDB** — חיבור ל-`mongodb://localhost:27017`, מסד `ask_database`.
4. ב-workflow של התיוג האוטומטי: ודאו שה-Header ‏`x-n8n-token` שנשלח
   חזרה ל-API זהה לערך `N8N_SECRET_TOKEN` שבקובץ ה-`.env`.
5. **הפעילו כל workflow** — מתג Active למעלה מימין חייב להיות דלוק,
   וצומת ה-Webhook של העלאת הקבצים חייב להיות Enabled (לא אפור).

## הרצה — סדר הפעלה

בארבעה טרמינלים נפרדים, לפי הסדר:

```bash
# 1. מסד הנתונים (אם אינו רץ כשירות)
mongod

# 2. אוטומציה
n8n

# 3. Backend (מתיקיית השורש)
python main.py
# השרת עולה על http://127.0.0.1:8000

# 4. Frontend
cd frontend
npm run dev
# האתר עולה על http://localhost:5173
```

⚠️ **חשוב:** ה-Frontend חייב לרוץ על פורט **5173** בדיוק (הגדרת ה-CORS
בשרת מתירה רק אותו). אם Vite מדווח שעלה על פורט אחר — סגרו מופעים
כפולים והריצו מחדש.

## אתחול נתוני דוגמה (Seed)

לאחר שהשרת רץ, הריצו פעם אחת:

```bash
python seed.py
```

הסקריפט יוצר 8 משתמשי דוגמה (סיסמה לכולם: `password123`), שאלות פורום
עם תגובות, ופוסט משרה מהתעשייה. משתמש לדוגמה להתחברות:
`dana@student.afeka.ac.il`.

### יצירת משתמש מנהל (Admin)

מטעמי אבטחה לא ניתן להירשם כ-Admin דרך הממשק (מניעת Mass Assignment).
מינוי מנהל מתבצע ידנית במסד הנתונים:

1. הירשמו באתר עם משתמש רגיל (למשל `admin@afeka.ac.il`).
2. בטרמינל:
   ```javascript
   mongosh
   use ask_database
   db.users.updateOne({email: "admin@afeka.ac.il"}, {$set: {role: "Admin"}})
   ```
3. התנתקו והתחברו מחדש באתר (כדי לקבל טוקן עם ההרשאה החדשה).

## טעינת תקנונים לסוכן ה-AI

1. התחברו כמנהל → טאב **"מאגר ידע"** → העלו קובץ PDF של תקנון.
2. הקובץ נשלח לשרת (בדיקת הרשאת Admin), מועבר ל-n8n, מפורק לקטעים,
   עובר קידוד וקטורי (Gemini Embeddings) ונשמר במאגר הווקטורי.
3. כל משתמש יכול כעת לשאול את **"סוכן A.S.K"** שאלות על התקנון.

⚠️ **הערה חשובה:** המאגר הווקטורי בגרסה זו הוא In-Memory (בזיכרון של
תהליך n8n) — בחירה מודעת לסביבת פיתוח והדגמה. **בכל הפעלה מחדש של n8n
יש להעלות את קבצי ה-PDF מחדש.** בסביבת ייצור המאגר יוחלף ב-Vector
Database ייעודי (למשל Qdrant או MongoDB Atlas Vector Search).

## אבטחה — מה ממומש ומגבלות ידועות

**ממומש:**
- אימות מבוסס JWT (תוקף 120 דק') על כל נקודות הקצה הרגישות; זהות הכותב
  נגזרת מהטוקן בצד השרת (מניעת התחזות ו-IDOR).
- סיסמאות מוצפנות ב-bcrypt; סיסמאות מוחרגות מכל תשובת API.
- חסימת הרשמה עם תפקיד Admin (מניעת Mass Assignment); מינוי מנהל ידני בלבד.
- Whitelist לסיומות קבצים בהעלאות; סניטציה של קלט בחיפושים (מניעת ReDoS).
- CORS מוגבל לכתובת ה-Frontend בלבד; טוקן פנימי בין n8n ל-API.

- העלאת מסמכים למאגר הידע של הסוכן מנותבת דרך השרת בלבד
  (`POST /api/knowledge/upload`): אכיפת הרשאת Admin לפי הטוקן בצד השרת,
  והעברה ל-n8n בצירוף הטוקן הפנימי - מניעת הזרקת מסמכים ללא הרשאה
  (data poisoning).

**מגבלות ידועות (מתוכננות לגרסת המשך):**
- ה-webhooks של n8n עצמם אינם אוכפים אימות בצד n8n (הצומת מקבל כל
  בקשה); ההגנה בפועל היא שההעלאה מהמערכת עוברת דרך FastAPI עם בדיקת
  הרשאה. בגרסת ייצור יתווסף Header Auth גם בצד n8n (נתמך מובנה בצומת
  ה-Webhook) לאימות הטוקן הפנימי, וה-webhook לא ייחשף מחוץ לרשת הפנימית.
- מאגר וקטורי In-Memory (ראו סעיף קודם).

## מבנה הפרויקט

```
├── main.py              # שרת FastAPI - כל נקודות הקצה
├── seed.py              # סקריפט אתחול נתוני דוגמה
├── requirements.txt     # תלויות Python
├── .env.example         # תבנית משתני סביבה
├── frontend/
│   ├── package.json
│   └── src/
│       ├── pages/       # Login, Register, Forum, Home
│       ├── components/  # FeedTab, InboxTab, AdminPanel, AiAgentTab...
│       └── utils/       # קבועים משותפים
└── n8n workflows (JSON) # לייבוא ל-n8n
```

## הערות להגשה

בהתאם להנחיות, קובץ ה-ZIP המוגש **אינו כולל** תוצרי build והתקנה:
`node_modules`, `dist`, `__pycache__`, `.idea`, וכן `uploads` (תוכן
משתמשים) ו-`.env` (סודות). כולם מוחרגים ב-`.gitignore`. להקמה מלאה
מהקוד יש לעקוב אחר סעיפי ההתקנה וההרצה לעיל.

