# THM-Snapped-Phish-ing-Line
תיעוד חקירת קמפיין פישינג מלא בחדר Snapped Phish-ing Line (TryHackMe – SOC Level 1): מניתוח מיילים חשודים, דרך הפניה ועמוד התחברות מזויף, ועד לחשיפת ערכת הפישינג, ניתוח לוגים ו-VirusTotal.

<img width="1791" height="475" alt="image" src="https://github.com/user-attachments/assets/27bbce7c-6482-447b-a506-78735ad743ce" />


הפעלתי את המכונה הווירטואלית של החדר **Snapped Phish-ing Line** ב-TryHackMe (מנקודת המבט של צוות ה-IT בחברת **SwiftSpend Financial**), פתחתי את התיקייה `phish-emails` מהדסקטופ וסקרתי את ההודעות המדווחות ב-**Thunderbird Mail** זו לצד זו.

במהלך המיון והחקירה עשיתי את הצעדים הבאים:

* בדקתי את כותרי הודעת `Quote for Services Rendered` כדי לאתר את שם הנמען המלא (לפני `<>`) ואת כתובת השולח האמיתית (בתוך `<>`, תוך הקפדה על רישיות), ואימתתי בהודעות נוספות שמדובר באותו שולח
*
  
![הודעת Quote for Services Rendered ב-Thunderbird](./images/01-quote-email.png)
<img width="1847" height="692" alt="image" src="https://github.com/user-attachments/assets/8e8e938a-3545-415a-82aa-f07a78c1b693" />

* פתחתי את ההודעה שיועדה ל-**Zoe Duncan** (`Direct Credit Advice`), שמרתי את קובץ ה-HTML המצורף מתוך ה-VM, ופתחתי אותו ב-**Firefox** כדי לעקוב אחרי ההפניה לעמוד ההתחברות המזויף, לזהות את דומיין השורש של התוקף ואת החברה המתחזה.
* ניגשתי לנתיב `/data/` באותו דומיין ב-Firefox כדי לבדוק אם ערכת הפישינג נשארה חשופה ב-Directory Listing (משם המשכתי בהמשך לחישוב Hash, בדיקת VirusTotal, קריאת הלוגים/קוד המקור ופענוח הדגל ב-CLI).


### 4. התיקייה החשופה `/data`
תוקפים פורסים לעיתים ערכות פישינג ברשלנות ומשאירים את קבצי העבודה שלהם פתוחים לגישה ציבורית. בשורת הכתובת ב-Firefox, השאר את דומיין התוקף והחלף את הנתיב ל-`/data/`:

```text
http://[REDIRECT_DOMAIN]/data/
