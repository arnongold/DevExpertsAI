<div dir="rtl">

# הערכת הזדמנויות AI: תהליך הטיפול בפניות לקוחות ב"טנדם"

## תקציר (חמש שורות)

1. **השאלה של יעל ("כמה מהפניות הן אותה שאלה חוזרת?"):** 34 מתוך 100 הפניות האחרונות זהות מילה במילה לפנייה אחרת, ב-17 זוגות [נתונים]. 30 מהן הן דיווחי תקלה.
2. **ההזדמנות המובילה (תעדוף 1): סיווג וניתוב מוצעים + תיוג "חוזרת".** ערך 4, מורכבות 2. מחליפה את רוב 45 דקות המיון היומיות של מיכל [עדות], ומיכל מאשרת כל הקצאה.
3. **KPI:** דקות מיון ביום, מ-45 ל-≤ 10. שיעור פניות מתויגות "חוזרת" או "חדשה", מ-0% ל-100% (בסיס בפועל: 34%).
4. **ROI:** כ-130–190 שעות בשנה מוחזרות לראשת הצוות. **בשקלים: אין נתונים.** אין עלות שעה ואין עלות פיתוח.
5. **לפני שמבקשים תקן חמישי, צריך לאמת את הנפח:** ב-CSV יש כ-33 פניות בחודש, בעדויות 120, 200 ו-250. ייתכן שהייצוא חלקי.

## רקע: על מי ועל מה נעשה המיפוי

- **החברה:** טנדם, חברת SaaS ישראלית עם כ-40 עובדים וכ-180 לקוחות עסקיים, שמוכרת פלטפורמה לניהול פניות לקוחות.
- **הצוות:** צוות התמיכה. מיכל לוי (ראשת צוות ובעלת התהליך), עומר בן-דוד ונועה שרעבי (נציגים), דניאל אזולאי (תמיכה טכנית).
- **המחלקות שהתהליך נוגע בהן:** Customer Success (יעל כהן, VP, מזמינת ההערכה), כספים (שירה אדרי), מוצר (רון מלכה), פיתוח (איתי גרוס).
- **מקורות הנתונים:**
  - `customers.csv`: 100 שורות, 20/05/2026–17/08/2026, עמודות id, customer_name, date, channel, message ו-category [נתונים].
  - `process-notes.md`: ציטוטי מיכל, נוהל SOP-CS-004 (פברואר 2024, לא נסקר מאז), מסירות משמרת מ-12/8 עד 17/8, ושרשור מיילים בין יעל למיכל מ-4/8 ו-5/8 [עדות].

**עדות מול נתונים:**

- **הסתירות בנפח:** 120 (נוהל), 200 (מיכל, "בשיא"), 250 ומעלה (מיכל, 4/8), מול כ-33 בחודש ב-CSV.
- **הסתירות בקטגוריות:** 4 בנוהל, 3 בפועל.
- **בערוצים:** הנוהל אומר שוואטסאפ וטלפון "מועברים מיד", ובפועל מקלידים אותם ידנית: 35/100.
- פירוט מלא: `steps/02-evidence.md`.

## מפת התהליך (כפי שהוא קורה בפועל)

מקור כל שורה: `process-notes.md` (עדות) ו-`customers.csv` (נתונים). זו מפה בלבד, בלי הצעות פתרון.

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">#</th><th style="text-align:right">טריגר</th><th style="text-align:right">צעד</th><th style="text-align:right">שחקן</th><th style="text-align:right">העברה או המתנה</th><th style="text-align:right">תוצר</th></tr></thead>
<tbody>
<tr><td style="text-align:right">1</td><td style="text-align:right">לקוח פונה באחד מחמישה ערוצים</td><td style="text-align:right">קליטה: אימייל, צ'אט וטופס נכנסים למערכת לבד. וואטסאפ וטלפון מוקלדים ידנית: המספר העסקי יושב על הטלפון הפרטי של מיכל, ובשיחת טלפון מקלידים תוך כדי ומשלימים מהזיכרון</td><td style="text-align:right"><strong>מיכל לוי</strong> (וואטסאפ וטלפון), <strong>נועה שרעבי</strong> ונציגים (טלפון)</td><td style="text-align:right">המתנה עד שיש זמן להקליד. פרטים אובדים: "אחת מהן אני כבר לא זוכרת את הפרטים" (נועה, 12/8). הנוהל אומר "מועברים מיד"</td><td style="text-align:right">שורה בטבלה. בערוצים הידניים היא לעיתים חלקית. 35 מתוך 100 בערוצים הידניים</td></tr>
<tr><td style="text-align:right">2</td><td style="text-align:right">8:15 בבוקר</td><td style="text-align:right">מיון וחלוקה: קוראת פנייה-פנייה, מסווגת לשלוש קטגוריות (לא לארבע של הנוהל) ומחלקת לעומר, לנועה או לדניאל</td><td style="text-align:right"><strong>מיכל לוי</strong>. בחופשה: <strong>עומר בן-דוד</strong> או <strong>נועה שרעבי</strong></td><td style="text-align:right">45 דקות ביום רגיל, 90 ביום ראשון. פנייה שנכנסת אחרי הריצה מחכה למחרת <em>(inferred)</em>. בחופשה: 4 פניות סווגו לא נכון</td><td style="text-align:right">פנייה מסווגת עם בעלים</td></tr>
<tr><td style="text-align:right">3</td><td style="text-align:right">פנייה בלי צילום מסך, מזהה חשבון או גרסה ("חצי מהפניות")</td><td style="text-align:right">בקשת השלמה: מייל "אפשר בבקשה צילום מסך"</td><td style="text-align:right"><strong>מיכל לוי</strong></td><td style="text-align:right">המתנה של יום-יומיים ללקוח. "לפעמים הם לא חוזרים בכלל ואנחנו סוגרים"</td><td style="text-align:right">פנייה שלמה, או פנייה שנסגרה בלי מענה</td></tr>
<tr><td style="text-align:right">4</td><td style="text-align:right">נציג לוקח פנייה</td><td style="text-align:right">חיפוש תשובה קודמת וכתיבת מענה: גוגל-דוק מ-2024 ("חצי ממנו כבר לא נכון"), אחר כך ג'ימייל בתיבה הישנה, אחר כך קבוצת הוואטסאפ. כותבים כמעט כל תשובה מחדש, 3–4 תבניות "כלליות מדי"</td><td style="text-align:right"><strong>עומר בן-דוד</strong>, <strong>נועה שרעבי</strong>, <strong>מיכל לוי</strong></td><td style="text-align:right">המתנה לתשובה בקבוצת הוואטסאפ. עבודה חוזרת: תשובה חלקית גורמת ללקוח לחזור תוך יום-יומיים</td><td style="text-align:right">תשובה ללקוח</td></tr>
<tr><td style="text-align:right">5</td><td style="text-align:right">פנייה בנושא מחיר או חשבונית</td><td style="text-align:right">העברה לכספים</td><td style="text-align:right"><strong>שירה אדרי</strong></td><td style="text-align:right">"בדרך כלל יומיים-שלושה, לפני סוף רבעון... שבוע". אין לתמיכה נראות. מקרה מתועד: 4 ימים (יעל, 4/8)</td><td style="text-align:right">תשובת כספים. לקוחות עוקפים את התמיכה ופונים ליעל</td></tr>
<tr><td style="text-align:right">6</td><td style="text-align:right">תקלה מורכבת</td><td style="text-align:right">העברה לתמיכה טכנית. אם זה באג: כרטיס ב-Jira ומשם לפיתוח</td><td style="text-align:right"><strong>דניאל אזולאי</strong>, ואחריו <strong>איתי גרוס</strong></td><td style="text-align:right">ההעברה לדניאל לא כוללת "מה כבר ניסיתם", ולכן חצי שעה מתבזבזת (3 פעמים לאחרונה). אחרי Jira: "אני כבר לא יודעת מה קורה עם זה"</td><td style="text-align:right">כרטיס Jira. אין לולאה חזרה ללקוח</td></tr>
<tr><td style="text-align:right">7</td><td style="text-align:right">בקשת פיצ'ר</td><td style="text-align:right">העברה למוצר</td><td style="text-align:right"><strong>מיכל לוי</strong>, ואחריה <strong>רון מלכה</strong></td><td style="text-align:right">"אף אחד לא עונה. הן פשוט נערמות". ב-CSV יש 32 בקשות פיצ'ר מתוך 100</td><td style="text-align:right"><strong>לא ידוע.</strong> אין תוצר מתועד</td></tr>
<tr><td style="text-align:right">8</td><td style="text-align:right">כל יום ראשון</td><td style="text-align:right">דוח שבועי: ייצוא CSV, אקסל, טבלת ציר, שני גרפים, סיכום</td><td style="text-align:right"><strong>מיכל לוי</strong>, והמקבלת <strong>יעל כהן</strong></td><td style="text-align:right">שעתיים עד שעתיים וחצי. בחופשה הדוח לא יצא: "אף אחד אחר לא יודע לבנות אותו"</td><td style="text-align:right">דוח שבועי ליעל</td></tr>
</tbody></table>

**3 דברים שחסרים לי כדי שהמפה תהיה מדויקת:**

1. **חותמות זמן וסטטוס לכל פנייה** (שעת כניסה, שעת שיבוץ, שעת תגובה ראשונה וסגירה). ב-CSV יש רק תאריך, ולכן אי אפשר למדוד את זמני ההמתנה בצעדים 2–6 או לבדוק את ה-SLA של 4 שעות.
2. **האם הייצוא מלא.** מה ה-CSV כולל ומה הוא משמיט: 33 בחודש בנתונים מול 250 בעדות, ו-5 פניות בסופ"ש מול 23.
3. **מה קורה אחרי ההעברה** לשירה, לאיתי (Jira) ולרון. מי סוגר את הלולאה מול הלקוח, ובאיזה כלי. כרגע צעדים 5–7 מסתיימים ב"לא ידוע".

## רשימת ההזדמנויות

ההזדמנויות נגזרו מחמשת סימני הבזבוז (VSM), ואחר כך סוננו מול חמישה תנאים. פירוט: `steps/04-vsm.md`, `steps/05-filter.md`.

ההזדמנויות מצעד 2א, יחד עם שתיים שעלו מהמפה (מעקב אחר העברות וצ'טבוט ללקוח), נבחנות מול התנאים: (1) חזרתיות, (2) נפח, (3) מבוסס כללים, (4) סוג הקלט, (5) אישור אנושי.

<table dir="rtl" style="text-align:right">
<thead><tr><th style="text-align:right">#</th><th style="text-align:right">הזדמנות</th><th style="text-align:right">1. חזרתיות</th><th style="text-align:right">2. נפח בחודש</th><th style="text-align:right">3. מבוסס כללים</th><th style="text-align:right">4. סוג הקלט</th><th style="text-align:right">5. אישור אנושי</th><th style="text-align:right">דירוג</th><th style="text-align:right">נימוק</th></tr></thead>
<tbody>
<tr><td style="text-align:right">A</td><td style="text-align:right">סיווג וניתוב: ה-AI מציע ואדם מאשר, כולל תיוג "חוזרת"</td><td style="text-align:right">✓ כל פנייה, כל בוקר</td><td style="text-align:right">✓ 100% מהפניות: כ-33 בחודש בנתונים, 250 בעדות</td><td style="text-align:right">✓ 3 קטגוריות ובעלים ידועים</td><td style="text-align:right">✓ טקסט קצר ומובנה</td><td style="text-align:right">✓ מיכל מאשרת רשימה</td><td style="text-align:right"><strong>מתאימה</strong></td><td style="text-align:right">עונה על כל התנאים, ותיוג החזרות גם מייצר את המדידה שחסרה ליעל</td></tr>
<tr><td style="text-align:right">B</td><td style="text-align:right">טיוטת תשובה ממאגר מאושר</td><td style="text-align:right">✓ 34/100 זהות</td><td style="text-align:right">✓ כ-11 בחודש לפי נתונים (34% מ-33), כ-85 לפי עדות</td><td style="text-align:right">✗ חלקית. מאגר התשובות הקיים "חצי ממנו כבר לא נכון"</td><td style="text-align:right">✓ טקסט</td><td style="text-align:right">✓ הנציג מאשר כל טיוטה</td><td style="text-align:right"><strong>מתאימה בהסתייגות</strong></td><td style="text-align:right"><strong>נכשלת בתנאי 3:</strong> אין בסיס ידע אמין. צריך קודם לתקן את מאגר התשובות (מלכודת 3)</td></tr>
<tr><td style="text-align:right">C</td><td style="text-align:right">הפקה אוטומטית של הדוח השבועי</td><td style="text-align:right">✓ כל שבוע, אותו מבנה</td><td style="text-align:right">✗ פעם בשבוע בלבד</td><td style="text-align:right">✓ כולו חישוב</td><td style="text-align:right">✓ טבלה, CSV</td><td style="text-align:right">✓ מיכל מאשרת לפני שליחה ליעל</td><td style="text-align:right"><strong>מתאימה בהסתייגות</strong></td><td style="text-align:right"><strong>נכשלת בתנאי 2:</strong> נפח נמוך. החיסכון אמיתי (2–2.5 שעות בשבוע), אבל זו כמעט אוטומציה קלאסית ולא AI</td></tr>
<tr><td style="text-align:right">D</td><td style="text-align:right">בדיקת שלמות בקליטה ובקשת פרטים חסרים</td><td style="text-align:right">✓ "חצי מהפניות"</td><td style="text-align:right">✓ אם "חצי" נכון: כ-17–125 בחודש</td><td style="text-align:right">✓ רשימה קבועה: צילום, מזהה, גרסה</td><td style="text-align:right">✓ טקסט</td><td style="text-align:right">✗ חלקית: הודעה אוטומטית ללקוח בלי אישור</td><td style="text-align:right"><strong>מתאימה בהסתייגות</strong></td><td style="text-align:right"><strong>נכשלת בתנאי 5</strong> אם נשלח אוטומטית, ו<strong>"חצי" היא עדות בלבד</strong>: ב-CSV אין עמודה שמראה מה חסר</td></tr>
<tr><td style="text-align:right">E</td><td style="text-align:right">סיכום העברה לדניאל ("מה כבר נוסה")</td><td style="text-align:right">✓ בכל העברה</td><td style="text-align:right">✗ לא ידוע. 3 מקרים מתועדים</td><td style="text-align:right">✓</td><td style="text-align:right">✓ טקסט של היסטוריית הפנייה</td><td style="text-align:right">✓ הנציג מאשר את הסיכום</td><td style="text-align:right"><strong>מתאימה בהסתייגות</strong></td><td style="text-align:right"><strong>נכשלת בתנאי 2:</strong> אין נתון על נפח ההעברות. אולי מספיקה כאן הוראת תהליך (שדה חובה)</td></tr>
<tr><td style="text-align:right">F</td><td style="text-align:right">סיכום שיחת טלפון או וואטסאפ אוטומטי למערכת</td><td style="text-align:right">✓</td><td style="text-align:right">✓ 35/100</td><td style="text-align:right">✗ דורש תמלול וזיהוי לקוח</td><td style="text-align:right">✗ קול ושיחה</td><td style="text-align:right">✓ הנציג מאשר</td><td style="text-align:right"><strong>מתאימה בהסתייגות</strong></td><td style="text-align:right"><strong>נכשלת בתנאים 3–4.</strong> בנוסף, השורש הוא תהליכי: המספר העסקי על טלפון פרטי. קודם חיבור וואטסאפ עסקי</td></tr>
<tr><td style="text-align:right">G</td><td style="text-align:right">מעקב אחר פניות שהועברו (כספים, Jira, מוצר)</td><td style="text-align:right">✓</td><td style="text-align:right">✓ 23 חיוב ו-32 פיצ'ר מתוך 100</td><td style="text-align:right">✓</td><td style="text-align:right">✗ <strong>הקלט לא קיים</strong></td><td style="text-align:right">—</td><td style="text-align:right"><strong>לא מתאימה</strong></td><td style="text-align:right"><strong>נכשלת בתנאי 4:</strong> מעקב דורש חותמות זמן וסטטוס, וב-CSV יש שש עמודות בלבד. זו בעיית תהליך ובעלות, לא AI</td></tr>
<tr><td style="text-align:right">H</td><td style="text-align:right">צ'טבוט שעונה ללקוח ישירות</td><td style="text-align:right">✓</td><td style="text-align:right">✓</td><td style="text-align:right">✗ ללא בסיס ידע אמין</td><td style="text-align:right">✓</td><td style="text-align:right">✗ <strong>אין אדם לפני הלקוח</strong></td><td style="text-align:right"><strong>לא מתאימה</strong></td><td style="text-align:right"><strong>נכשלת בתנאים 3 ו-5:</strong> אוטומציה של תהליך שבור, ובלי אדם בלולאה</td></tr>
</tbody></table>

**ההזדמנות הכי מבטיחה: A, סיווג וניתוב מוצעים עם תיוג חזרות.** היא היחידה שעוברת את כל חמשת התנאים בלי הסתייגות. היא נוגעת בכל פנייה, וזמן העבודה שהיא מחליפה מתועד (45 דקות ביום ו-90 ביום ראשון). היא גם עונה ישירות על השאלה של יעל: מרגע שהיא פועלת, כל פנייה מתויגת כ"חוזרת" או "חדשה".

**הערה (מלכודת):** G נשמעת טוב, "מעקב אחר פניות שהועברו", אבל הקלט שלה לא קיים. אני מסמן אותה כ"לא מתאימה" ולא מנקד אותה לפי תחושה.

## טבלת הדירוג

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

מקור הציונים: `assessment.md` (גרסה 2).

## מטריצת השפעה מול מורכבות

**כלל המיקום: ציון 3 נחשב "גבוה" בשני הצירים.**

- **השפעה גבוהה = 3–5.** ערך 3 בטבלה נשען על שעות עבודה או על המתנות מתועדות, ולכן אינו שולי.
- **מורכבות גבוהה = 3–5.** זו הבחירה השמרנית: מה שדורש בניית מאגר או שינוי ערוץ לא נחשב "פשוט".
- **התוצאה:** הזדמנות עם מורכבות 3, כמו B, נופלת להימורים גדולים ולא לניצחונות מהירים.

<table dir="rtl" style="text-align:right">
<thead>
<tr><th style="text-align:right">רביע</th><th style="text-align:right">הגדרה</th><th style="text-align:right">הזדמנויות (ערך, מורכבות)</th><th style="text-align:right">פעולה מפורשת</th></tr>
</thead>
<tbody>
<tr><td style="text-align:right"><strong>ניצחונות מהירים (Quick Wins)</strong></td><td style="text-align:right">השפעה 3–5, מורכבות 1–2</td><td style="text-align:right">A. סיווג וניתוב + תיוג חזרות (4, 2)<br>C. דוח שבועי אוטומטי (3, 1)<br>D. בדיקת שלמות בקליטה (3, 2)</td><td style="text-align:right"><strong>מתחילים.</strong> A הוא הפיילוט המוביל. C נבנה במקביל כי הוא כמעט ללא סיכון. D מתחיל בשדות חובה בטופס, בלי AI</td></tr>
<tr><td style="text-align:right"><strong>הימורים גדולים (Big Bets)</strong></td><td style="text-align:right">השפעה 3–5, מורכבות 3–5</td><td style="text-align:right">B. מענה "תקלה ידועה" (3, 3)<br>F. קליטת וואטסאפ וטלפון (3, 4)</td><td style="text-align:right"><strong>מתכננים כפיילוט, לא עכשיו.</strong> B מתחיל אחרי ש-A ייצר חודש של תיוגי חזרות, שמהם נגזרת רשימת התקלות הידועות. F מתחיל אחרי תיקון התהליך: מספר עסקי שמחובר למערכת</td></tr>
<tr><td style="text-align:right"><strong>ממלאים זמן (Fill-ins)</strong></td><td style="text-align:right">השפעה 1–2, מורכבות 1–2</td><td style="text-align:right">E. סיכום העברה לדניאל (2, 1)</td><td style="text-align:right"><strong>אולי מאוחר יותר.</strong> קודם שדה חובה "מה כבר נוסה" בלי AI. AI רק אם השדה לא יתמלא</td></tr>
<tr><td style="text-align:right"><strong>מוותרים (Avoid)</strong></td><td style="text-align:right">השפעה 1–2, מורכבות 3–5</td><td style="text-align:right">H. צ'טבוט שעונה ללקוח ישירות (2, 5)</td><td style="text-align:right"><strong>מוותרים במודע ומתעדים למה:</strong> אין בסיס ידע אמין, אין אדם לפני הלקוח, ותשובות חלקיות כבר עכשיו מייצרות חזרות</td></tr>
</tbody>
</table>

מחוץ למטריצה: **G (מעקב אחר העברות)** לא דורגה, כי הקלט שלה לא קיים. היא נשארת שאלת תהליך פתוחה מול שירה, איתי ורון.

## זרימת העבודה הנבחרת — A. סיווג וניתוב מוצעים + תיוג "חוזרת"

<table dir="rtl" style="text-align:right">
<thead>
<tr><th colspan="2" style="text-align:right">לפני</th><th colspan="3" style="text-align:right">אחרי</th></tr>
<tr><th style="text-align:right">שלב</th><th style="text-align:right">מי מבצע</th><th style="text-align:right">שלב</th><th style="text-align:right">מה ה-AI עושה</th><th style="text-align:right">מי האדם המאשר</th></tr>
</thead>
<tbody>
<tr><td style="text-align:right">פנייה נכנסת (אימייל, צ'אט, טופס) ומחכה למיון של 8:15 למחרת</td><td style="text-align:right">— (זמן מת)</td><td style="text-align:right">סיווג והצעת נציג, מיד עם הכניסה</td><td style="text-align:right">מסווג לאחת מ-3 הקטגוריות שמיכל קבעה, מציע נציג, מתייג "חוזרת" או "חדשה" (עם קישור לפנייה הדומה) ומחזיר רמת ביטחון</td><td style="text-align:right"><strong>מיכל לוי</strong>: מאשרת את הסיווג ברשימה מרוכזת</td></tr>
<tr><td style="text-align:right">קריאה וסיווג ידני של כל פנייה</td><td style="text-align:right">מיכל לוי: 45 דק' ביום, 90 ביום ראשון</td><td style="text-align:right">הקצאה בביטחון גבוה</td><td style="text-align:right">מקצה לנציג לפי ההצעה</td><td style="text-align:right"><strong>מיכל לוי</strong>: מאשרת בלחיצה, בדיעבד, פעמיים ביום (9:00 ו-13:00)</td></tr>
<tr><td style="text-align:right">הקצאה לנציג (עומר, נועה או דניאל)</td><td style="text-align:right">מיכל לוי</td><td style="text-align:right">פנייה בביטחון נמוך או בסל "לא בטוח"</td><td style="text-align:right">מסמן ולא מקצה</td><td style="text-align:right"><strong>מיכל לוי</strong>: מסווגת ידנית, והתיקון נשמר כדוגמה לשיפור</td></tr>
<tr><td style="text-align:right">הנציג מחפש אם כבר ענינו (גוגל-דוק, ג'ימייל, קבוצת וואטסאפ)</td><td style="text-align:right">עומר בן-דוד, נועה שרעבי</td><td style="text-align:right">פנייה מתויגת "חוזרת"</td><td style="text-align:right">מצרף קישור לפנייה הקודמת ולתשובה שנשלחה אז. לא כותב תשובה</td><td style="text-align:right"><strong>הנציג המטפל (עומר בן-דוד או נועה שרעבי)</strong>: מחליט אם התשובה הקודמת רלוונטית</td></tr>
<tr><td style="text-align:right">סיווג שגוי מתגלה רק כשהנציג פותח את הפנייה</td><td style="text-align:right">עומר או נועה, שמחזירים למיכל</td><td style="text-align:right">ה-AI טעה: הנציג מחזיר פנייה שסווגה לא נכון</td><td style="text-align:right">רושם את הטעות ומציג סיכום טעויות שבועי (כמה, באיזו קטגוריה)</td><td style="text-align:right"><strong>מיכל לוי</strong>: מעדכנת את ההגדרות. 3 טעויות באותה קטגוריה בשבוע עוצרות את ההקצאה האוטומטית לקטגוריה הזו</td></tr>
<tr><td style="text-align:right">פנייה מוואטסאפ או מטלפון</td><td style="text-align:right">מיכל לוי, הקלדה ידנית</td><td style="text-align:right">פנייה מוואטסאפ או מטלפון: מחוץ להיקף הפיילוט</td><td style="text-align:right">לא פועל. ממתין להזדמנות F</td><td style="text-align:right"><strong>מיכל לוי</strong>: ממשיכה ידנית כמו היום</td></tr>
<tr><td style="text-align:right"><strong>מיכל בחופש</strong>: עומר ממיין, 4 פניות מסווגות שגוי, הדוח לא יוצא</td><td style="text-align:right">עומר בן-דוד, ואחר כך מיכל מתקנת</td><td style="text-align:right"><strong>מיכל בחופש</strong>: ה-AI ממשיך לסווג באותו אופן</td><td style="text-align:right">ממשיך לסווג ולהציע. שום דבר לא תלוי בשיקול הדעת של המאשר</td><td style="text-align:right"><strong>עומר בן-דוד</strong>: מחליף קבוע שהוגדר מראש ומאשר באותו מסך. <strong>נועה שרעבי</strong>: מחליפה שנייה</td></tr>
</tbody>
</table>

**בדיקת תלות באדם יחיד:** אחרי השינוי, המיון כבר לא תלוי באדם אחד. יש מחליף ראשון ומחליפה שנייה בשם, והחוקים כתובים ולא נמצאים בראש של מיכל.

**נשארו שתי תלויות באדם יחיד** (מחוץ להיקף ההזדמנות):

- המספר העסקי על הטלפון הפרטי של מיכל. נפתר רק ב-F.
- הגדרת הטקסונומיה בידי מיכל בלבד. מומלץ שיעל כהן תאשר אותה.

## שני מדדי KPI להזדמנות המובילה

<table dir="rtl" style="text-align:right">
<thead>
<tr><th style="text-align:right">מדד</th><th style="text-align:right">בסיס היום</th><th style="text-align:right">מקור הבסיס</th><th style="text-align:right">יעד</th></tr>
</thead>
<tbody>
<tr><td style="text-align:right">דקות מיון ידני של ראשת הצוות ביום</td><td style="text-align:right">45 ביום רגיל, 90 ביום ראשון</td><td style="text-align:right"><strong>עדות</strong> (מיכל, בתדריך ובמייל 4/8). לא נמדד. מומלץ לאמת בשבועיים של מדידה לפני ההשקה</td><td style="text-align:right">≤ 10 ביום רגיל, ≤ 20 ביום ראשון</td></tr>
<tr><td style="text-align:right">שיעור הפניות שמתויגות "חוזרת" או "חדשה"</td><td style="text-align:right">0%. שיעור החזרות בפועל במדגם: 34%</td><td style="text-align:right">0%: <strong>עדות</strong> (מיכל, 5/8: "אנחנו לא מתייגים חזרות"). 34%: <strong>נתונים</strong> (`customers.csv`, 34 מתוך 100 ב-17 זוגות)</td><td style="text-align:right">100% מפניות האימייל, הצ'אט והטופס מתויגות. בבדיקה ידנית של 50 פניות בחודש, התיוג תואם ב-≥ 90%</td></tr>
</tbody>
</table>

**מדד שלא נכנס:** זמן מכניסה ועד שיבוץ לנציג. הוא חשוב, אבל ל-CSV אין שעות ואין סטטוס, ולכן אין לו בסיס. מומלץ לאסוף חותמות זמן בתקופת המדידה ולהוסיף אותו כמדד שלישי.

## שאלות פתוחות לבעלת התהליך

1. מה עלות שעת עבודה מלאה של נציג ושל ראשת צוות, ומה תקציב הפיתוח? בלי שני הנתונים האלה ה-ROI נשאר בשעות.
2. האם ייצוא ה-CSV מלא? מה הנפח החודשי האמיתי לפי ספירה במערכת? (33 בנתונים מול 250 בעדות. 5 פניות בסופ"ש 14–15/8 מול 23 שדווחו.)
3. שלוש קטגוריות או ארבע? האם "שאלת הדרכה" חוזרת לשימוש, ומי מאשר את הטקסונומיה?
4. מה קורה לפנייה אחרי שהיא עוברת לשירה, לאיתי (Jira) או לרון? מי סוגר את הלולאה מול הלקוח?
5. האם אפשר לאסוף חותמות זמן (כניסה, שיבוץ, תגובה ראשונה, סגירה) בשבועיים של מדידת בסיס לפני הפיילוט?

</div>
