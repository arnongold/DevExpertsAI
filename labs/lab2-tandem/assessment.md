<div dir="rtl">

# טבלת הדירוג: הערכת הזדמנויות AI, תמיכת "טנדם"

*גרסה 2: אחרי ביקורת (פרומפט 7) וצמצום (פרומפט 8). גרסה 1 נשמרה ב-`steps/06-assessment-v1.md`.*

**נוסחת ה-ROI:** נפח חודשי × זמן שנחסך לפעולה × עלות שעה × 12, פחות עלות פיתוח ותחזוקה שנתית.

**עלות שעת עבודה ועלות פיתוח לא קיימות בחומר**, ולכן ה-ROI מוצג בשעות, והתוצאה בשקלים היא "אין נתונים". שאלה פתוחה 1 ב-`steps/07-critique.md`.

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">הזדמנות (בהיקף מצומצם)</th><th style="text-align:right">צוות או תהליך</th><th style="text-align:right">ערך עסקי (1–5)</th><th style="text-align:right">מורכבות (1–5)</th><th style="text-align:right">ROI גס</th><th style="text-align:right">תעדוף</th></tr></thead>
<tbody>
<tr><td style="text-align:right"><strong>A. סיווג וניתוב מוצעים + תיוג "חוזרת"</strong>: רק לערוצים שנכנסים למערכת לבד (אימייל, צ'אט, טופס: 65/100). 3 קטגוריות שמיכל מקבעת מראש, ועוד סל "לא בטוח". ה-AI מציע, מיכל מאשרת, ושום דבר לא נשלח ללקוח</td><td style="text-align:right">תמיכה, צעד 2 (מיון)</td><td style="text-align:right"><strong>4</strong>. מחליף את רוב 45 הדקות ביום [עדות, לא נמדד], מבטל את התלות במיכל בחופשות (4 סיווגים שגויים, 16/8), ומייצר את תיוג החזרות שיעל ביקשה (34/100 [נתונים])</td><td style="text-align:right"><strong>2</strong>. אחרי הצמצום: טקסונומיה סגורה שנקבעה מראש, טקסט כתוב בלבד, אדם מאשר. בלי הצמצום: 3</td><td style="text-align:right">45 ← 20 דק' ביום × 46 שבועות <em>(inferred)</em> = <strong>כ-130 ש' בשנה</strong>. אופטימי: 45 ← 10 דק' × 52 = <strong>כ-190 ש' בשנה</strong>. × עלות שעה [<strong>אין נתונים</strong>] − פיתוח ותחזוקה [<strong>אין נתונים</strong>] → <strong>אין נתונים</strong></td><td style="text-align:right"><strong>1</strong></td></tr>
<tr><td style="text-align:right"><strong>C. דוח שבועי אוטומטי</strong>: אותה טבלת ציר ואותם שני גרפים, מהמערכת. ה-AI מנסח טיוטת סיכום ומיכל עורכת</td><td style="text-align:right">תמיכה וניהול, צעד 8</td><td style="text-align:right"><strong>3</strong>. 2–2.5 ש' בשבוע [עדות], והדוח לא יצא בשבוע החופשה. נפח נמוך: פעם בשבוע</td><td style="text-align:right"><strong>1</strong>. ייצוא ופיבוט קבועים. רק הסיכום הוא טקסט</td><td style="text-align:right">52 × (1.5–2.5 ש', בניכוי חצי שעה עריכה) = <strong>78–130 ש' בשנה</strong> × עלות שעה [<strong>אין נתונים</strong>] − פיתוח [<strong>אין נתונים</strong>] → <strong>אין נתונים</strong></td><td style="text-align:right"><strong>2</strong></td></tr>
<tr><td style="text-align:right"><strong>B. מענה "תקלה ידועה"</strong>: התאמת פנייה ל-15 התקלות החוזרות (30 פניות [נתונים]) וטיוטת עדכון סטטוס מתוך מאגר שמיכל כותבת. הנציג מאשר</td><td style="text-align:right">תמיכה, צעד 4</td><td style="text-align:right"><strong>3</strong>. כ-10 פניות בחודש [נתונים: 30 ב-3 חודשים]. נועה כותבת מחדש "הפעם החמישית" [עדות]. התיקון האמיתי הוא תיקון הבאג (הורדתי מ-4)</td><td style="text-align:right"><strong>3</strong>. דורש קודם לבנות מאגר תשובות מאושר (המסמך הקיים "חצי ממנו כבר לא נכון") ולתחזק אותו</td><td style="text-align:right">כ-10 בחודש × זמן כתיבת תשובה [<strong>אין נתונים</strong>] × 12 × עלות שעה [<strong>אין נתונים</strong>] → <strong>אין נתונים</strong></td><td style="text-align:right"><strong>3</strong></td></tr>
<tr><td style="text-align:right"><strong>D. בדיקת שלמות בקליטה</strong>: שדות חובה בטופס (בלי AI). לאימייל ולצ'אט ה-AI מסמן מה חסר ומנסח בקשה, והנציג שולח בלחיצה</td><td style="text-align:right">תמיכה, צעד 3</td><td style="text-align:right"><strong>3</strong>. חוסך המתנה של 1–2 ימים [עדות], אבל "חצי מהפניות" לא נמדד, ואין ב-CSV עמודה שמראה חוסר</td><td style="text-align:right"><strong>2</strong>. רשימת בדיקה קבועה: צילום, מזהה חשבון, גרסה</td><td style="text-align:right">החיסכון הוא בזמן המתנה של הלקוח, לא בשעות עבודה. נפח הפניות החסרות [<strong>אין נתונים</strong>] → <strong>אין נתונים</strong></td><td style="text-align:right"><strong>4</strong></td></tr>
<tr><td style="text-align:right"><strong>E. סיכום העברה לדניאל</strong>: שלוש נקודות "מה כבר נוסה" מתוך היסטוריית הפנייה. הנציג מאשר</td><td style="text-align:right">תמיכה טכנית, צעד 6</td><td style="text-align:right"><strong>2</strong>. 30 דק' בהעברה, 3 מקרים [עדות]. אין נפח</td><td style="text-align:right"><strong>1</strong>. סיכום טקסט קצר. אולי מספיק שדה חובה בלי AI</td><td style="text-align:right">0.5 ש' × העברות בחודש [<strong>אין נתונים</strong>] → <strong>אין נתונים</strong></td><td style="text-align:right"><strong>5</strong></td></tr>
<tr><td style="text-align:right"><strong>F. קליטת וואטסאפ וטלפון</strong>: חשבון וואטסאפ עסקי מחובר למערכת, ותמלול וסיכום שיחה</td><td style="text-align:right">תמיכה, צעד 1</td><td style="text-align:right"><strong>3</strong>. 35/100 פניות [נתונים], ופרטים אובדים [עדות, 12/8]</td><td style="text-align:right"><strong>4</strong>. שינוי ערוץ, תמלול וזיהוי לקוח. <strong>קודם תיקון תהליך</strong>: המספר העסקי על טלפון פרטי</td><td style="text-align:right">זמן הקלדה לפנייה [<strong>אין נתונים</strong>] → <strong>אין נתונים</strong></td><td style="text-align:right"><strong>6</strong>: אחרי תיקון התהליך</td></tr>
<tr><td style="text-align:right"><strong>H. צ'טבוט שעונה ללקוח ישירות</strong></td><td style="text-align:right">תמיכה, צעדים 2–4</td><td style="text-align:right"><strong>2</strong>. בלי מאגר אמין הוא יגדיל את התשובות החלקיות, שהן כבר עכשיו מקור לפניות חוזרות [עדות] (הורדתי מ-3)</td><td style="text-align:right"><strong>5</strong>. אין בסיס ידע, אין אדם לפני הלקוח, וזה מגע ישיר עם לקוחות שכבר מתלוננים ליעל</td><td style="text-align:right"><strong>אין נתונים</strong></td><td style="text-align:right"><strong>לא לבצע</strong></td></tr>
</tbody></table>

**G (מעקב אחר העברות לכספים, Jira ומוצר)** לא דורגה. הקלט הנדרש, חותמות זמן וסטטוס, לא קיים ב-CSV (שש עמודות בלבד). זו בעיית תהליך ובעלות, ומטופלת כשאלה פתוחה.

**מה הביקורת שינתה בפועל:**

- B: ערך 4 ← 3.
- A: מורכבות 2 ← 3 בלי הצמצום, ו-2 עם הצמצום.
- ה-ROI של A: מספר בודד (190) ← טווח (130–190).
- ה-ROI של C: 104–130 ← 78–130, אחרי ניכוי זמן העריכה.
- H: ערך 3 ← 2.
- F ירדה לתעדוף 6, בתנאי שהתהליך יתוקן קודם.

</div>
