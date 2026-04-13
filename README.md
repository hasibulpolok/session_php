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

<!-- 🔰 Banner -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00B4DB,100:0083B0&height=200&section=header&text=PHP%20Session%20Mastery%20(Bangla)&fontSize=35&fontColor=ffffff"/>
</p>

---

# 📜 PHP Session Master Guide (Bangla)

<p align="center">
  <img src="https://img.shields.io/badge/PHP-Session-blue?style=for-the-badge&logo=php">
  <img src="https://img.shields.io/badge/Complete-Guide-success?style=for-the-badge">
  <img src="https://img.shields.io/badge/Language-Bangla-red?style=for-the-badge">
</p>

---

## 📌 About

এই repository-তে PHP Session এর **সব function + rules + real examples** বাংলায় দেওয়া আছে।
Beginner ➝ Advanced level পর্যন্ত cover করা হয়েছে 🚀

---

# 🧠 What is Session?

Session হলো server-side storage যেখানে user data temporarily রাখা হয়।

```php id="m8fdjq"
$_SESSION['user'] = "admin";
```

---

# 🔑 All PHP Session Functions

## 🔰 session_start()

```php id="dzg3bn"
session_start();
```

👉 Session শুরু করে

---

## 📥 $_SESSION

```php id="m3p2u7"
$_SESSION['name'] = "Rahim";
echo $_SESSION['name'];
```

👉 Data store & access

---

## ❌ session_destroy()

```php id="d9x9tx"
session_destroy();
```

👉 সব session delete

---

## 🧹 session_unset()

```php id="j4qk7r"
session_unset();
```

👉 সব session variable clear

---

## 🆔 session_id()

```php id="9c85fl"
echo session_id();
```

👉 Unique session ID

---

## 🔄 session_regenerate_id()

```php id="d0ffnm"
session_regenerate_id(true);
```

👉 New session ID (security)

---

## ⚙️ session_status()

```php id="t1r7w5"
session_status();
```

👉 Session state check

---

## 🏷️ session_name()

```php id="d1u8yk"
session_name("my_session");
```

👉 Session name change

---

## 🍪 session_set_cookie_params()

```php id="7h2s1q"
session_set_cookie_params([
  'httponly' => true,
  'secure' => true
]);
```

👉 Cookie secure

---

## 📊 session_get_cookie_params()

```php id="7hws8h"
print_r(session_get_cookie_params());
```

👉 Cookie info

---

## 📦 session_encode() / decode()

```php id="mgn3bh"
$data = session_encode();
session_decode($data);
```

---

## 🧊 session_write_close()

```php id="q4z5z9"
session_write_close();
```

👉 Save & close session

---

## 🛡️ session_cache_limiter()

```php id="ujm6sb"
session_cache_limiter('nocache');
```

---

# 📜 Session Rules (Best Practices)

## ✔ Always start session first

```php id="9a4gq4"
session_start();
```

---

## ✔ Regenerate ID after login

```php id="o4g4xv"
session_regenerate_id(true);
```

---

## ✔ Check before use

```php id="fd7e0p"
if(isset($_SESSION['user'])){}
```

---

## ✔ Destroy on logout

```php id="zv0e3m"
session_unset();
session_destroy();
```

---

## ✔ Timeout system

```php id="c3dtxp"
if(time() - $_SESSION['last_activity'] > 300){
    session_destroy();
}
```

---

## ✔ Secure cookies

```php id="8e9p4f"
session_set_cookie_params([
 'httponly'=>true,
 'secure'=>true,
 'samesite'=>'Strict'
]);
```

---

# 🧪 Full Example

```php id="l6t7o0"
<?php
session_start();

if(!isset($_SESSION['user'])){
    $_SESSION['user'] = "admin";
}

echo $_SESSION['user'];

session_regenerate_id(true);
?>
```

---








## 👨‍💻 Author

**Hasibul Polok**

---


