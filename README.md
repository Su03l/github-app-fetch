# 📄 GitHub Profile & Repos Viewer

<p align="center">
  <img src="./github-fetch.png" alt="GitHub Profile & Repos Viewer Preview" width="800"/>
</p>

## 🔹 Overview

هذا المشروع عبارة عن تطبيق ويب بسيط باستخدام React.js يسمح للمستخدمين بعرض معلومات حساب GitHub لأي مستخدم عام، بما في ذلك:

- صورة الملف الشخصي (avatar)
- اسم المستخدم (username)
- السيرة الذاتية (bio)
- عدد المتابعين (followers) وعدد المتابعين لهم (following)
- جميع المستودعات (repositories) مع تفاصيلها في جدول

---

## 🔹 Features

### بحث باسم المستخدم:

إدخال اسم المستخدم في خانة البحث، والضغط على زر "بحث" لجلب البيانات.

### عرض معلومات المستخدم:

- صورة الملف الشخصي (avatar)
- اسم المستخدم
- Bio
- Followers / Following / Repos Count
- زر للذهاب إلى الصفحة الشخصية على GitHub

### جدول المستودعات:

- **Name:** اسم المشروع
- **Full Name:** المسار الكامل للمشروع
- **Stars:** عدد النجوم
- **Forks:** عدد النسخ Fork
- **Language:** اللغة الأساسية
- **Created At:** تاريخ الإنشاء
- **Visit:** رابط لفتح المشروع في GitHub

### واجهة جذابة ومتجاوبة:

- تصميم modern مع Flexbox
- ألوان متناسقة (#1e1e1e, #8e44ad, #ccc8b9)
- hover effects للكارد والجدول

---

## 🔹 Tech Stack

- **Frontend:** React.js  
- **HTTP Requests:** Axios  
- **CSS Styling:** CSS3 (Flexbox, hover effects, responsive design)  
- **API:** GitHub REST API v3  

---

## 🔹 Installation

1. **Clone the repository:**

```bash
git clone https://github.com/yourusername/github-profile-viewer.git
Navigate to the project directory:

cd github-profile-viewer


Install dependencies:

npm install


Start the development server:

npm start


افتح المتصفح على:

http://localhost:3000


## 🔹 Usage
1. أدخل اسم مستخدم GitHub في خانة البحث.
2. اضغط على زر "بحث".
3. ستظهر الكارد مع صورة المستخدم وبياناته الأساسية.
4. أسفل الكارد سيظهر جدول يضم جميع المستودعات مع تفاصيلها وروابطها.

---

## 🔹 Future Improvements
- إضافة **pagination** للمستودعات لو أكثر من 100 repo
- **Dark / Light mode toggle**
- **فلترة المستودعات حسب الاسم أو اللغة**
- **تحميل البيانات كـ JSON**
- **إضافة دعم للمستخدمين الخاصين** عبر GitHub Personal Access Token
```
