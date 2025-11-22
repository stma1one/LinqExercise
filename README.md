-----

# 🚀 From Extension Methods to LINQ

פרויקט זה מבוסס על המדריך "מ-Extension Methods ועד LINQ" ומדגים כיצד לשדרג את קוד ה-C\# מכתיבה אימפרטיבית (לולאות ומחלקות עזר) לכתיבה דקלרטיבית, קריאה ויעילה יותר באמצעות **Extension Methods** ו-**LINQ**.

הקוד בפרויקט כולל מימושים למתודות הרחבה מותאמות אישית, וכן דוגמאות לשימוש באופרטורים המרכזיים של LINQ לניהול וניתוח נתונים.

## 📌 תוכן העניינים

  - [מהן מתודות הרחבה?](https://www.google.com/search?q=%23-%D7%9E%D7%94%D7%9F-%D7%9E%D7%AA%D7%95%D7%93%D7%95%D7%AA-%D7%94%D7%A8%D7%97%D7%91%D7%94-extension-methods)
  - [יצירת מתודת הרחבה גנרית (`MaxBy`)](https://www.google.com/search?q=%23-%D7%99%D7%A6%D7%99%D7%A8%D7%AA-%D7%9E%D7%AA%D7%95%D7%93%D7%AA-%D7%94%D7%A8%D7%97%D7%91%D7%94-%D7%92%D7%A0%D7%A8%D7%99%D7%AA-maxby)
  - [LINQ: שאילתות וניהול נתונים](https://www.google.com/search?q=%23-linq-%D7%A9%D7%90%D7%99%D7%9C%D7%AA%D7%95%D7%AA-%D7%95%D7%A0%D7%99%D7%94%D7%95%D7%9C-%D7%A0%D7%AA%D7%95%D7%A0%D7%99%D7%9D)
  - [דוגמאות קוד](https://www.google.com/search?q=%23-%D7%93%D7%95%D7%92%D7%9E%D7%90%D7%95%D7%AA-%D7%A7%D7%95%D7%93)

-----

## 🛠 מהן מתודות הרחבה (Extension Methods)?

הבעיה הנפוצה: אנו רוצים להוסיף פונקציונליות לטיפוס קיים (כמו `string`, `List<T>` או מחלקה סגורה מספרייה חיצונית), אך אין לנו גישה לקוד המקור שלו.
במקום ליצור מחלקות `Utils` או `Helpers` מסורבלות, C\# מאפשרת לנו "להדביק" מתודות חדשות לטיפוסים קיימים.

### [cite\_start]האנטומיה של Extension Method [cite: 133]

1.  חייבת להיות מוגדרת בתוך **מחלקה סטטית** (`public static class`).
2.  המתודה עצמה חייבת להיות **סטטית**.
3.  השימוש במילה השמורה **`this`** לפני הפרמטר הראשון מציין את הטיפוס אותו אנו מרחיבים.

<!-- end list -->

```csharp
public static class MyExtensions
{
    // הרחבה לכל טיפוס המממש IEnumerable
    public static void YudAlef(this IEnumerable list)
    {
        Console.WriteLine("Yud Alef 10 Metro West is the best Megama ever!");
    }
}

// שימוש:
List<int> numbers = new List<int> { 1, 2, 3 };
numbers.YudAlef(); // הקריאה מתבצעת ישירות על האובייקט!
```

-----

## 💡 יצירת מתודת הרחבה גנרית (`MaxBy`)

אחת הדוגמאות החזקות בפרויקט היא המתודה `MaxBy`. [cite\_start]בעוד ש-`Max` הרגיל מחזיר רק את הערך המספרי, `MaxBy` מאפשרת לנו לקבל את **האובייקט עצמו** בעל הערך המקסימלי (למשל, הסטודנט עם הציון הגבוה ביותר)[cite: 133].

```csharp
public static class MyExtensions
{
    public static int MaxBy<T>(this IEnumerable<T> source, Func<T, int> selector)
    {
        int max = int.MinValue;
        foreach (T item in source)
        {
            // הפעלת הלוגיקה (selector) על כל איבר
            max = Math.Max(max, selector(item));
        }
        return max;
    }
}
```

**שימוש:**

```csharp
int maxGrade = students.MaxBy(s => s.Grade);
```

-----

## 📊 LINQ: שאילתות וניהול נתונים

[cite\_start]LINQ (Language Integrated Query) הוא למעשה אוסף עצום של מתודות הרחבה המאפשר כתיבת שאילתות חכמות על אוספים[cite: 133].

### נתוני הדוגמה (Student Class)

[cite\_start]הפרויקט עושה שימוש במחלקת `Student` לביצוע הדגמות[cite: 133]:

```csharp
public class Student
{
    public string Name { get; set; }
    public int Age { get; set; }
    public int Grade { get; set; }     // שים לב: במדריך המקורי נכתב לעתים כ-grade
    public string ClassName { get; set; }
}
```

### [cite\_start]אופרטורים מרכזיים בדוגמה [cite: 133]

#### 1\. סינון (Where)

מציאת כל הסטודנטים עם ציון מעל 90:

```csharp
var topStudents = students
    .Where(s => s.Grade > 90 && s.Grade <= 100)
    .ToArray();
```

#### 2\. הטלה / טרנספורמציה (Select)

יצירת רשימה חדשה המכילה רק את שם הסטודנט והכיתה (שימוש בטיפוס אנונימי):

```csharp
var studentDetails = students
    .Select(s => new { FullName = s.Name, s.ClassName })
    .ToList();
```

#### 3\. מיון (OrderBy / ThenBy)

מיון לפי ציון, ובמקרה של שוויון - מיון משני לפי גיל:

```csharp
var sortedStudents = students
    .OrderByDescending(s => s.Grade)
    .ThenBy(s => s.Age);
```

-----

## 📝 Syntax: Method vs. Query

[cite\_start]הפרויקט מדגים את שתי הדרכים לכתיבת שאילתות ב-C\#[cite: 133]:

**Method Syntax (מומלץ):**

```csharp
var mathStudents = students.Where(s => s.ClassName == "Math").ToList();
```

**Query Syntax (דמוי SQL):**

```csharp
var mathStudents = (from s in students
                    where s.ClassName == "Math"
                    select s).ToList();
```

-----

*נוצר בהשראת המדריך "C\# Superpowers" מאת טל סימון.*
