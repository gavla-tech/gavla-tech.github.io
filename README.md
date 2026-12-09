# tochen.gavla.org.il

דף הבית של הפרויקטים של עמותת יחד לכל הדרך.

## איך זה עובד

- ה-repo הזה (`gavla-tech.github.io`) מתפרסם בכתובת https://tochen.gavla.org.il (מוגדר בקובץ `CNAME`).
- כל repo אחר בארגון שמופעל בו GitHub Pages מתפרסם אוטומטית בכתובת `https://tochen.gavla.org.il/<שם-ה-repo>/`.

## הוספת פרויקט חדש

1. יוצרים repo חדש בארגון. שם ה-repo הוא הנתיב בכתובת (באנגלית, אותיות קטנות).
2. ב-Settings ← Pages: Deploy from a branch ← `main` ← `/ (root)`.
3. מוסיפים שורה ל-`projects.json` כדי שהפרויקט יופיע בדף הבית:

```json
[
  { "slug": "survey", "title": "מערכת סקרים", "description": "תיאור קצר" }
]
```
