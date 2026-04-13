<!-- 🔰 Banner -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00B4DB,100:0083B0&height=200&section=header&text=PHP%20Session%20Guide%20(Bangla)&fontSize=35&fontColor=ffffff"/>
</p>

---

# 📜 PHP Session Rules (Bangla Guide)

<p align="center">
  <img src="https://img.shields.io/badge/PHP-Session-blue?style=for-the-badge&logo=php">
  <img src="https://img.shields.io/badge/Beginner-Friendly-green?style=for-the-badge">
  <img src="https://img.shields.io/badge/Language-Bangla-red?style=for-the-badge">
</p>

---

## 📌 About This Project

এই repository-তে PHP Session ব্যবহার করার **সব গুরুত্বপূর্ণ rules ও best practices** সহজ বাংলায় explain করা হয়েছে।
Beginner থেকে intermediate level developer দের জন্য perfect 🔥

---

## 🧠 What You Will Learn

* ✅ PHP Session কী
* ✅ Secure login system rules
* ✅ Session security (Hijacking, Fixation)
* ✅ Timeout system
* ✅ Best practices for real projects

---

## 🔰 Session Rules

### 1️⃣ Always start session first

```php
<?php
session_start();
```

---

### 2️⃣ Regenerate session ID after login

```php
session_regenerate_id(true);
```

---

### 3️⃣ Check before use

```php
if(isset($_SESSION['user'])) {
    echo $_SESSION['user'];
}
```

---

### 4️⃣ Don't store sensitive data

❌ Password, Card info
✔ User ID, Username

---

### 5️⃣ Destroy session on logout

```php
session_unset();
session_destroy();
```

---

### 6️⃣ Session timeout

```php
if(time() - $_SESSION['last_activity'] > 300){
    session_destroy();
}
```

---

### 7️⃣ Secure cookie

```php
session_set_cookie_params([
    'httponly' => true,
    'secure' => true,
    'samesite' => 'Strict'
]);
```

---

## 🔥 Quick Tips

✔ Use `session_start()` at top
✔ Always validate session
✔ Use HTTPS in production
✔ Regenerate session ID

---





## 🌟 Support

If you like this project:

⭐ Star this repo
🍴 Fork it
📢 Share with friends

---

## 👨‍💻 Author

**Hasibul Polok**

---


