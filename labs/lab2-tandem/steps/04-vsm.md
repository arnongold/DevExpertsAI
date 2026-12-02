<div dir="rtl">

# פרומפט 4 — ניתוח VSM (מיפוי זרם ערך)

## 1. זמן עבודה מול זמן המתנה, לכל צעד

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">#</th><th style="text-align:right">צעד</th><th style="text-align:right">זמן עבודה</th><th style="text-align:right">זמן המתנה</th><th style="text-align:right">ערך או בזבוז</th><th style="text-align:right">מקור</th></tr></thead>
<tbody>
<tr><td style="text-align:right">1</td><td style="text-align:right">קליטה בערוצים ידניים</td><td style="text-align:right">אין נתונים</td><td style="text-align:right">אין נתונים ("משלימה אחר כך מהזיכרון")</td><td style="text-align:right"><strong>בזבוז</strong>: העתקה ידנית בין כלים</td><td style="text-align:right">עדות + נתונים (35/100)</td></tr>
<tr><td style="text-align:right">2</td><td style="text-align:right">מיון וחלוקה</td><td style="text-align:right">45 דקות ביום, 90 ביום ראשון (לכל הפניות יחד, לא לפנייה)</td><td style="text-align:right">עד ריצת המיון הבאה, כלומר עד יום <em>(inferred)</em>. אין חותמות זמן</td><td style="text-align:right"><strong>הכרחי עסקית, לא מוסיף ערך ללקוח</strong></td><td style="text-align:right">עדות</td></tr>
<tr><td style="text-align:right">3</td><td style="text-align:right">בקשת השלמת פרטים</td><td style="text-align:right">אין נתונים</td><td style="text-align:right">1–2 ימים, ולפעמים הלקוח לא חוזר כלל</td><td style="text-align:right"><strong>בזבוז</strong>: המתנה</td><td style="text-align:right">עדות</td></tr>
<tr><td style="text-align:right">4</td><td style="text-align:right">חיפוש תשובה וכתיבה</td><td style="text-align:right">אין נתונים</td><td style="text-align:right">המתנה לתשובה בקבוצת וואטסאפ: אין נתונים</td><td style="text-align:right">כתיבת המענה מוסיפה ערך. <strong>החיפוש והכתיבה מחדש הם בזבוז</strong></td><td style="text-align:right">עדות + נתונים (34/100)</td></tr>
<tr><td style="text-align:right">5</td><td style="text-align:right">העברה לכספים</td><td style="text-align:right">אין נתונים</td><td style="text-align:right">2–3 ימים, עד שבוע לפני סוף רבעון. מקרה מתועד של 4 ימים</td><td style="text-align:right"><strong>בזבוז</strong>: המתנה</td><td style="text-align:right">עדות</td></tr>
<tr><td style="text-align:right">6</td><td style="text-align:right">העברה לדניאל ול-Jira</td><td style="text-align:right">30 דקות של עבודה כפולה בכל העברה (3 מקרים לאחרונה)</td><td style="text-align:right">אחרי Jira: לא ידוע</td><td style="text-align:right"><strong>בזבוז</strong>: עבודה חוזרת</td><td style="text-align:right">עדות</td></tr>
<tr><td style="text-align:right">7</td><td style="text-align:right">העברה לרון (פיצ'ר)</td><td style="text-align:right">אין נתונים</td><td style="text-align:right">ללא סוף ("נערמות")</td><td style="text-align:right"><strong>בזבוז</strong>: המתנה בלי תוצר</td><td style="text-align:right">עדות + נתונים (32/100)</td></tr>
<tr><td style="text-align:right">8</td><td style="text-align:right">דוח שבועי</td><td style="text-align:right">2–2.5 שעות בשבוע</td><td style="text-align:right">—</td><td style="text-align:right"><strong>לא מוסיף ערך ללקוח.</strong> הידע נעול אצל אדם אחד</td><td style="text-align:right">עדות</td></tr>
</tbody></table>

## 2. שני מספרים לתהליך כולו

- **זמן מחזור** (מטריגר ועד תוצר): **אין נתונים.** החישוב דורש לכל פנייה שעת כניסה ושעת סגירה, וב-CSV יש רק תאריך, בלי שעה ובלי סטטוס או סגירה. מה שכן ידוע מהעדויות: במסלול הכספים זמן המחזור הוא **לפחות 2–3 ימים** (שעה עד העברה, ועוד 2–3 ימים אצל שירה). במסלול שדורש השלמת פרטים מתווספים **1–2 ימים** לפני שהטיפול מתחיל.
- **זמן שמוסיף ערך:** **אין נתונים.** אין מדידה של זמן הטיפול בפנייה בודדת. הזמנים היחידים שנמדדו (45 דקות מיון, שעתיים דוח, חצי שעה עבודה כפולה) הם כולם זמנים שאינם מוסיפים ערך ללקוח.
- **הפער** בין זמן המחזור לזמן שמוסיף ערך, שהוא המדד לפוטנציאל האוטומציה: **לא ניתן לחשב.** חסרים שני נתונים: (א) חותמות זמן של כניסה, שיבוץ, תגובה ראשונה וסגירה, (ב) זמן טיפול לפנייה. אפשר לאסוף את שניהם במדידת בסיס של שבועיים.
- הערת עקביות: 45 דקות מיון ביום מתאימות ל-250 פניות בחודש (כ-12 ביום, כ-4 דקות לפנייה). הן לא מתאימות ל-33 בחודש שב-CSV (כ-1.5 ביום). זה עוד סימן שהייצוא לא מלא, או שהעדות לא מדויקת *(inferred)*.

## 3–4. חמשת סימני הבזבוז והזדמנות לכל אחד

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">סימן בזבוז</th><th style="text-align:right">איפה ראיתי אותו</th><th style="text-align:right">בסיס</th><th style="text-align:right">הזדמנות AI במשפט אחד</th></tr></thead>
<tbody>
<tr><td style="text-align:right"><strong>המתנות ארוכות</strong></td><td style="text-align:right">שירה: 2–3 ימים, עד שבוע. בקשת השלמה: 1–2 ימים</td><td style="text-align:right">עדות</td><td style="text-align:right">בדיקת שלמות אוטומטית בקליטה, שמבקשת מהלקוח מיד את מה שחסר (צילום, מזהה חשבון, גרסה) לפני שהפנייה מגיעה למיון. <strong>ההמתנה אצל כספים היא בעיית תהליך ולא בעיית AI</strong></td></tr>
<tr><td style="text-align:right"><strong>אותו מידע מוזן שוב ושוב</strong></td><td style="text-align:right">34 מתוך 100 פניות הן אותה שאלה מילה במילה. נועה: "הפעם החמישית... כתבתי מחדש"</td><td style="text-align:right"><strong>נתונים</strong> + עדות</td><td style="text-align:right">טיוטת תשובה אוטומטית מתוך מאגר תשובות מאושר, לפי פניות דומות שכבר נענו, והנציג מאשר לפני שליחה</td></tr>
<tr><td style="text-align:right"><strong>העתקה ידנית בין כלים</strong></td><td style="text-align:right">35 מתוך 100 מוקלדות ידנית מוואטסאפ וטלפון. הדוח השבועי: CSV, אקסל, גרפים</td><td style="text-align:right"><strong>נתונים</strong> + עדות</td><td style="text-align:right">הפקה אוטומטית של הדוח השבועי מהמערכת, וסיכום שיחה או וואטסאפ אוטומטי ישירות לשורה במערכת</td></tr>
<tr><td style="text-align:right"><strong>עבודה חוזרת בגלל שגיאה קודמת</strong></td><td style="text-align:right">4 סיווגים שגויים בחופשה. דניאל מתחיל מאפס (30 דקות כפול 3). תשובה חלקית מחזירה את הלקוח</td><td style="text-align:right">עדות</td><td style="text-align:right">סיכום העברה אוטומטי ("מה כבר נוסה") שמצטרף לכל פנייה שעוברת לדניאל</td></tr>
<tr><td style="text-align:right"><strong>ידע שנעול אצל אדם אחד</strong></td><td style="text-align:right">המיון (מיכל, ובחופשה יש שגיאות). הדוח ("אף אחד אחר לא יודע"). המספר העסקי על הטלפון הפרטי של מיכל</td><td style="text-align:right">עדות</td><td style="text-align:right">סיווג וניתוב אוטומטיים של כל פנייה עם הצעת בעלים, שמיכל או מחליפה מאשרות, כולל תיוג "חוזרת"</td></tr>
</tbody></table>

**איפה הבסיס מוצק ואיפה יש רק עדות:**

- **מוצק (נתונים):** החזרות (34/100) והערוצים הידניים (35/100).
- **עדות בלבד, בלי מספר שנמדד:** כל זמני ההמתנה, זמן המיון, זמן הדוח, שיעור הסיווג השגוי והטענה ש"חצי מהפניות" חסרות פרטים.

</div>
