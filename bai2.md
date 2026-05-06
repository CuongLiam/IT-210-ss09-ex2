# 🍪 BÀI 2 – COOKIE: LỖI TRUY CẬP LẦN ĐẦU (400 BAD REQUEST)

---

# 📌 PHẦN 1 – PHÂN TÍCH LOGIC

## 🧩 Mô tả vấn đề

Hệ thống muốn:

* Nếu có cookie `guest_name` → hiển thị:
  👉 "Chào mừng [Tên] trở lại!"
* Nếu chưa có cookie → hiển thị:
  👉 "Chào khách lạ"

---

## ❌ Hiện tượng lỗi

Khách truy cập lần đầu:

* ❌ Không có cookie `guest_name`
* ❌ Hệ thống không chạy vào code
* ❌ Trả về **400 Bad Request**

---

## 🔍 Code hiện tại

```java id="cgn3lv"
@GetMapping("/home")
public String homePage(@CookieValue("guest_name") String guestName, Model model) {

    if (guestName == null) {
        model.addAttribute("msg", "Chào khách lạ!");
    } else {
        model.addAttribute("msg", "Chào mừng " + guestName + " trở lại!");
    }

    return "home-page";
}
```

---

## 💥 Nguyên nhân cốt lõi

### ⚠️ Mặc định của `@CookieValue`

```java id="2jhn0o"
@CookieValue("guest_name")
```

👉 Mặc định:

* `required = true`

---

## 🔥 Điều gì xảy ra khi không có cookie?

1. Client gửi request KHÔNG có `guest_name`
2. Spring cố inject vào parameter
3. Không tìm thấy cookie
4. 👉 Ném exception:

```
MissingRequestCookieException
```

5. 👉 Trả về **400 Bad Request**

---

## ❗ Vì sao `if (guestName == null)` vô dụng?

👉 Vì:

* Exception xảy ra **TRƯỚC KHI vào method**
* Method `homePage()` **không bao giờ được gọi**

➡️ Do đó:

```java id="1f1xg4"
if (guestName == null)
```

❌ Không bao giờ chạy

---

## 🎯 Kết luận

| Vấn đề                | Nguyên nhân                  |
| --------------------- | ---------------------------- |
| Không vào được method | Cookie bị required           |
| Bị lỗi 400            | Spring throw exception trước |
| if null không chạy    | Method chưa được gọi         |

---

# 🚀 PHẦN 2 – THỰC THI (SỬA LỖI)

---

## ✅ Cách 1 – Dùng `required = false`

```java id="l2rpg8"
@CookieValue(value = "guest_name", required = false) String guestName
```

👉 Khi không có cookie:

* guestName = null
* Method vẫn chạy bình thường

---

## ✅ Cách 2 – Tốt hơn: Dùng `defaultValue`

```java id="0rdg2y"
@GetMapping("/home")
public String homePage(
        @CookieValue(value = "guest_name", defaultValue = "Khách lạ") String guestName,
        Model model
) {
    model.addAttribute("msg", "Chào mừng " + guestName + " trở lại!");
    return "home-page";
}
```

---

## 🎯 Ưu điểm của `defaultValue`

* ✔️ Không bao giờ bị null
* ✔️ Không cần if-else
* ✔️ Code gọn hơn
* ✔️ Tránh lỗi 400

---

## 🔄 Luồng xử lý sau khi fix

| Trường hợp      | guestName  | Kết quả                       |
| --------------- | ---------- | ----------------------------- |
| Không có cookie | "Khách lạ" | "Chào mừng Khách lạ trở lại!" |
| Có cookie       | "An"       | "Chào mừng An trở lại!"       |

---

## 🏁 Kết luận

* ❌ Mặc định `@CookieValue` là required → dễ gây lỗi 400
* ✔️ Dùng `defaultValue` để xử lý an toàn
* ✔️ Tránh kiểm tra null không cần thiết

---
