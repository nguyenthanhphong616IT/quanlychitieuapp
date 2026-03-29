# 💰 SMART DESK - Personal Finance Tracker

> ✨ Ứng dụng quản lý chi tiêu thông minh với trải nghiệm kéo-thả trực quan như bàn làm việc thực tế.

---

## 👨‍💻 Author

**Nguyễn Thanh Phong**

---

## 🚀 Giới thiệu

**Smart Desk** là một tính năng độc đáo trong ứng dụng quản lý tài chính cá nhân, cho phép người dùng:

* Kéo thả tiền vào ví 💸
* Chọn danh mục bằng thao tác trực quan 🎯
* Lưu giao dịch nhanh chóng ⚡

👉 Mục tiêu: Mang lại trải nghiệm **tự nhiên – trực quan – thú vị** khi quản lý chi tiêu.

---

## ✨ Tính năng nổi bật

### 🎮 Smart Desk Interaction

* Kéo & thả tiền vào ví
* Hiển thị ảnh tiền Việt Nam thực tế 🇻🇳
* Haptic feedback (rung khi thao tác)
* Animation mượt mà

### 🔊 Âm thanh sống động

* Phát âm thanh "ting" khi thao tác
* Tăng cảm giác tương tác thực tế

### 🧾 Quản lý giao dịch

* Lưu giao dịch vào SQLite
* Tự động cập nhật Home Screen
* Chọn ngày linh hoạt

### 🎯 UX/UI hiện đại

* Wallet animation
* NumPad chỉnh tiền
* Undo / Reset
* Notification realtime

---

## 📱 Cách sử dụng

1. Mở **Smart Desk**
2. Kéo tiền vào ví 💰
3. Chọn danh mục 📌
4. Chọn ngày 📅
5. Nhấn **Xong** để lưu

👉 Giao dịch sẽ tự động xuất hiện trên màn hình chính

---

## 🛠️ Công nghệ sử dụng

* **Flutter**
* **Provider (State Management)**
* **SQLite Database**
* **audioplayers**
* Material UI

---

## 📁 Cấu trúc project

```
lib/
 ├── screens/
 │    ├── smart_desk_screen.dart
 │    ├── home_screen.dart
 │
 ├── providers/
 │    └── transaction_provider.dart
 │
assets/
 ├── images/money/
 ├── sounds/
```

---

## ⚙️ Cài đặt & chạy project

```bash
git clone https://github.com/nguyenthanhphong616IT/quanlychitieuapp.git
cd quanlychitieuapp
flutter pub get
flutter run
```

---

## 🧩 Troubleshooting

### ❌ Không phát âm thanh

→ Kiểm tra:

```
assets/sounds/tieng_ting.mp3
```

### ❌ Không hiển thị ảnh tiền

→ Kiểm tra đường dẫn:

```
assets/images/money/
```

### ❌ Không lưu giao dịch

→ Kiểm tra `TransactionProvider`

---

## 🚀 Định hướng phát triển

* 🔊 Giọng nói (Text-to-Speech)
* 🤖 Gợi ý danh mục bằng AI
* 🎨 Animation nâng cao
* 📊 Thống kê chi tiêu

---

## 🌟 Demo UX

* Kéo tiền → Có âm thanh + rung
* Ví đổi màu theo danh mục
* Lưu → quay về Home + cập nhật realtime

---

## 📌 Status

> ✅ **Production Ready**

---

## 💖 Credits

Developed with ❤️ by **Nguyễn Thanh Phong**

---
