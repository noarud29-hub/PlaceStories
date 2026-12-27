# PlaceStories

סיפורים ומידע על גבי מפה, שנפתחים כשמגיעים למקום.

- `index.html` האפליקציה כולה
- `map/`, `photos/`, `vendor/`, `lang/` קבצים שהאפליקציה טוענת. חייבים להישאר לצד index.html
- `lang/he.js` כל הטקסטים בעברית, אפשר לערוך שם ניסוח
- `_headers` הגדרות אבטחה ל-Cloudflare Pages

## כתובות
- `/` האפליקציה למטיילים
- `/?guide` סטודיו למדריכים, נתוני דוגמה
- `/?proto` אבטיפוס המדריכים במסגרת טלפון, עם רשימת הסצנות

## Cloudflare Pages
Framework preset: None. Build command: ריק. Build output directory: `/`.
GPS עובד רק בכתובת https.
