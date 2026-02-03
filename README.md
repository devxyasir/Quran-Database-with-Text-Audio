 
# 📖 Quran Database (Text & Audio) – SQL

A structured **SQL database of the Holy Quran** containing complete **Arabic text** and **audio editions**, designed for easy integration into **web, mobile, and API-based Islamic applications**.

This database is suitable for Quran apps, research tools, learning platforms, and recitation-based systems.

---

## ✨ Features

- Complete Quran **Arabic text (Ayahs & Surahs)**
- Support for **multiple editions**
  - Text editions (Arabic, translations)
  - Audio editions (recitations)
- Organized by:
  - Surah
  - Ayah
  - Juz
  - Hizb
  - Page number
- Clean **relational SQL schema**
- UTF-8 compatible for Arabic text

---

## 🗂️ What This Database Includes

### 1️⃣ Ayahs Table
Stores the **core Quranic verses** with full structural metadata.

**Key Fields:**
- Ayah text (Arabic)
- Ayah number (global & within Surah)
- Page number
- Surah reference
- Juz & Hizb reference
- Sajda indicator

```sql
ayahs
````

---

### 2️⃣ Surahs Table

Contains metadata for all **114 Surahs**.

**Includes:**

* Arabic name
* English name
* English translation
* Type (Meccan / Medinan)

```sql
surahs
```

---

### 3️⃣ Editions Table

Defines different Quran editions such as:

* Arabic text
* Translations
* Audio recitations

**Includes:**

* Language
* Format (text / audio)
* Reciter or translator info

```sql
editions
```

---

### 4️⃣ Ayah Edition Table

Links **Ayahs** with their **text or audio editions**.

* Stores translated text or audio file reference
* Differentiates between text & audio using `is_audio`

```sql
ayah_edition
```

---

### 5️⃣ Juz & Hizb Tables

Used for Quranic structural division.

```sql
juzs
hizbs
```

---

## 🧠 Use Cases

* 📱 Quran mobile apps
* 🌐 Islamic websites
* 🔊 Audio recitation platforms
* 📊 Research & NLP projects
* 🤖 AI / ML Quran analysis tools

---

## 🚀 How to Use

1. Import the SQL file into your database:

   ```bash
   mysql -u username -p database_name < quran.sql
   ```
2. Connect it to your backend (Laravel, Django, Node, etc.)
3. Query ayahs, translations, or audio editions as needed

---

## ⚠️ Notes

* Audio data is stored as **edition references / paths**, not binary files.
* Ensure your database supports **utf8mb4** for Arabic text.
* This project is intended for **educational and Islamic use**.

---

## 👤 Author

**Muhammad Yasir**
AI & Automation Engineer

📧 Email: **[jamyasir0534@gmail.com](mailto:jamyasir0534@gmail.com)**

🌐 Social Links:

* GitHub: [https://github.com/your-username](https://github.com/your-username)
* LinkedIn: [https://linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)
* Twitter/X: [https://x.com/your-handle](https://x.com/your-handle)

*(Replace links with your actual profiles)*

---

## 📜 License

This project is shared for **educational and religious purposes**.
Please use respectfully and avoid misuse of Quranic content.

---

> “Indeed, this Qur’an guides to that which is most upright.” — *Qur’an 17:9*

```
 
