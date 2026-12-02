<div dir="rtl">

# פרומפט 2 — הספירה והעדויות

בסיס: `customers.csv` (נתונים) מול `process-notes.md` (עדות). שלב ספירה בלבד: אין כאן ניתוח ואין הצעות פתרון.

**על המדגם:** 100 שורות, 20/05/2026–17/08/2026 (90 יום), 30 לקוחות שונים. ערוצים: Chat 24, Web form 21, Email 20, Phone 20, WhatsApp 15. קטגוריות: Support/ticket 45, Feature request 32, Pricing issue 23.

## 1. נפח חודשי

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">מקור</th><th style="text-align:right">ערך</th><th style="text-align:right">מעמד</th><th style="text-align:right">מה נאמר</th></tr></thead>
<tbody>
<tr><td style="text-align:right">SOP-CS-004 (פברואר 2024)</td><td style="text-align:right">120 בחודש</td><td style="text-align:right">עדות</td><td style="text-align:right">"הנוהל מתוכנן לנפח של כ-120 פניות בחודש"</td></tr>
<tr><td style="text-align:right">מיכל, בתדריך</td><td style="text-align:right">200 בחודש</td><td style="text-align:right">עדות</td><td style="text-align:right">"בשיא הגענו לבערך 200 פניות בחודש"</td></tr>
<tr><td style="text-align:right">מיכל, מייל 4/8</td><td style="text-align:right">מעל 250 בחודש</td><td style="text-align:right">עדות</td><td style="text-align:right">"אני לא מודדת את זה, אבל בחודש האחרון זה היה מעל 250"</td></tr>
<tr><td style="text-align:right">יעל, מייל 5/8</td><td style="text-align:right">250</td><td style="text-align:right">עדות</td><td style="text-align:right">חוזרת על המספר של מיכל ("אם אנחנו ב-250")</td></tr>
<tr><td style="text-align:right"><code>customers.csv</code></td><td style="text-align:right">100 ב-90 יום, כלומר כ-33 בחודש</td><td style="text-align:right">נתונים</td><td style="text-align:right">מאי (20–31): 15 · יוני: 41 · יולי: 26 · אוגוסט (1–17): 18</td></tr>
</tbody></table>

- הפער: 250 מול 33 הוא פי 7.5 בערך. גם החודש הגבוה ביותר במדגם (יוני, 41) נמוך פי 3 מהנוהל.
- **בדיקה נקודתית מול המסירות:** מיכל כותבת ב-16/8 ש-"23 פניות נכנסו בסופ"ש". ב-CSV יש 5 פניות בסופ"ש 14–15/8: 3 בשישי ו-2 בשבת. נועה כותבת ב-12/8 על "3 פניות טלפון היום", וב-CSV אין אף פנייה מ-12/8 בערוץ Phone. נועה מדווחת שענתה "לפחות הפעם החמישית... החודש" על התראות מייל, וב-CSV אין אף פנייה על התראות מייל באוגוסט.
- מכאן שאחד משני הדברים לא נכון: או שהייצוא אינו כולל את כל הפניות, או שהמספרים שבעדויות מנופחים. אין לי דרך להכריע. השאלה פתוחה.
- ייצוא "100 הפניות האחרונות" מוזכר במייל מ-5/8, אבל הקובץ מגיע עד 17/8. ככל הנראה זה ייצוא מאוחר יותר *(inferred)*.

## 2. חזרות

- ספרתי הודעות שהתוכן שלהן זהה אחרי הסרת פתיח ("שלום", "היי", "בוקר טוב") וסיומת ("אשמח לעדכון", "תודה רבה", "מחכה לתשובה", "זה דחוף בשבילנו").
- **התוצאה: 34 מתוך 100 פניות, ב-17 זוגות. אף זוג אינו של אותו לקוח.**
- 15 זוגות (30 פניות) הם Support/ticket, כלומר 30 מתוך 45 התקלות (67%). 2 זוגות (4 פניות) הם Feature request. אין חזרות ב-Pricing issue.
- **מה זה אומר על עדויות:** מיכל אומרת ש"לקוחות חוזרים על אותה פנייה כשהתשובה הראשונה הייתה חלקית". במדגם אין אף לקוח שחוזר על אותו טקסט. מה שנראה בנתונים הוא *לקוחות שונים ששואלים את אותה שאלה*, לא אותו לקוח שחוזר. אם פתיחה מחדש של פנייה (כמו מקרה האימות הדו-שלבי של נועה) לא נרשמת כשורה חדשה, היא לא תופיע בייצוא *(inferred)*.
- מעבר לזהות מילולית יש גם אשכולות נושא בניסוח שונה, למשל סנכרון (19, 33, 47, 70, 83), מייל והתראות (2, 8, 40, 46, 60, 76), התחברות (7, 41, 82), אפליקציית מובייל (11, 37, 95, 96) וייבוא (1, 27, 69, 91). לא ספרתי אותם במספר 34 כי זו כבר פרשנות *(inferred)*.

<details><summary>17 הזוגות (id)</summary>

2+8 · 3+86 · 4+17 · 5+71 · 16+20 · 19+70 · 24+66 · 26+88 · 30+48 · 32+78 · 33+47 · 37+96 · 40+60 · 41+82 · 46+76 · 53+87 · 69+91

</details>

## 3. ערוצים ידניים: וואטסאפ וטלפון

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">מקור</th><th style="text-align:right">ערך</th><th style="text-align:right">מעמד</th></tr></thead>
<tbody>
<tr><td style="text-align:right">מיכל</td><td style="text-align:right">"הרבה, אולי שליש? אולי יותר. לא בדקנו את זה מול הנתונים"</td><td style="text-align:right">עדות</td></tr>
<tr><td style="text-align:right">SOP-CS-004</td><td style="text-align:right">"וואטסאפ וטלפון מועברים למערכת מיד"</td><td style="text-align:right">עדות (נוהל)</td></tr>
<tr><td style="text-align:right"><code>customers.csv</code></td><td style="text-align:right">35 מתוך 100: Phone 20, WhatsApp 15</td><td style="text-align:right">נתונים</td></tr>
</tbody></table>

- כאן הנתונים מאשרים את התחושה של מיכל: 35% הם "אולי שליש".
- אבל הנוהל ("מועברים מיד") סותר את מה שקורה בשטח (הקלדה ידנית מהטלפון הפרטי, השלמה מהזיכרון).

## סתירה נוספת שעלתה תוך כדי ספירה: קטגוריות

- **הנוהל:** ארבע קטגוריות (תקלה טכנית, חיוב ותמחור, בקשת פיצ'ר, שאלת הדרכה).
- **ה-CSV:** שלוש בלבד (Support/ticket, Pricing issue, Feature request).
- **מיכל** מתארת שלוש ("תקלה, מחיר, או בקשת פיצ'ר").
- **נועה** מתלבטת בין 'תקלה' לבין 'לא יודע להשתמש', כלומר בדיוק הקטגוריה הרביעית שלא קיימת בפועל.

</div>
