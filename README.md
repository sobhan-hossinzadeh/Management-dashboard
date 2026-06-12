markdown
# 🛒 Management Dashboard

<div dir="rtl">

## 📋 معرفی پروژه

این یک **پنل مدیریت فروشگاه هوشمند** است که با **Streamlit** و **SQLite** توسعه یافته است.  
سیستم شامل ماژول‌های زیر می‌باشد:

- ✅ احراز هویت کاربران با سطوح دسترسی (برنامه‌نویس، مدیر، کاربر عادی)
- ✅ داشبورد تحلیلی با نمودارهای فروش، سود، محصولات پرفروش و وضعیت موجودی
- ✅ مدیریت محصولات، مشتریان و تامین‌کنندگان (افزودن، ویرایش، حذف، جستجو)
- ✅ ثبت فاکتورهای فروش و خرید با محاسبات خودکار قیمت، تخفیف، مالیات
- ✅ نمایش فاکتورها با قابلیت مشاهده جزئیات و حذف
- ✅ آپلود فایل‌های CSV برای وارد کردن انبوه داده
- ✅ تاریخچه ورود کاربران به سیستم
- ✅ پشتیبانی از تاریخ شمسی (jdatetime)
- ✅ طراحی واکنش‌گرا و ریسپانسیو با CSS سفارشی

</div>

---

## 🚀 Features (English)

- **User Authentication** with role-based access (Admin, Programmer, User)
- **Interactive Dashboard** with KPIs, sales/purchase charts, top products, low stock alerts
- **CRUD Operations** for Products, Customers, Suppliers
- **Invoice Management** for sales and purchases with tax/discount calculation
- **CSV Import** for bulk data upload
- **Login History** tracking with duration and activity log
- **Persian (Jalali) date** support
- **Responsive UI** with custom CSS

---

## 🛠️ Tech Stack
```bash
| Technology | Usage |
|------------|-------|
| Python 3.10+ | Core language |
| Streamlit | Web UI framework |
| SQLite3 | Database |
| Pandas | Data manipulation |
| Matplotlib | Charts & visualization |
| jdatetime | Jalali date conversion |
| Plotly (optional) | Interactive charts |
```
---

## 📁 Project Structure
```bash
Smart-Store-Management-Panel/
│
├── main.py # Main application file
├── database/
│ ├── my_data.py # Database class & connection
│ └── my_database.db # SQLite database file
├── Functions/
│ ├── log.py # Login/logout functions
│ └── Actions.py # All CRUD and business logic
├── analysis_data.py # Dashboard analytics & charts
├── requirements.txt # Python dependencies
└── README.md # Project documentation

```

---

## 🔧 Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Smart-Store-Management-Panel.git
cd Smart-Store-Management-Panel
2. Create virtual environment (recommended)
bash
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
3. Install dependencies
bash
pip install -r requirements.txt
4. Run the application
bash
streamlit run app.py

```
---

## 📸 Screenshots
###login
<img width="1680" height="629" alt="Screenshot 2026-06-13 at 12 30 30 AM" src="https://github.com/user-attachments/assets/d19620bc-ef8f-4964-af01-841728db4f91" />
###The main dashboard
...
...

---

## 👥 User Roles
```bash
Role	Permissions
Programmer (role_id=1)	Full access: dashboard, add/edit/delete all data, CSV upload, user management
Admin (role_id=2)	Same as Programmer
User (role_id=3)	Can view and add invoices, but cannot edit/delete or access admin sections
Default login (after first run):
Username: admin
Password: admin123
(You can change this in the database)
```
---

## 📊 Dashboard Features
```bash
KPIs: Total sales, purchases, profit, customers, products, stock

Charts: Monthly sales, payment methods, sales vs purchase comparison

Top Products (by quantity sold)

Top Customers (by purchase amount)

Low Stock Alerts (configurable threshold)

Recent Invoices table

User Performance chart
```
---
## 📥 CSV Import Format Examples
```bash
Products.csv
csv
name,sku,buy_price,sell_price,stock,status
لپ‌تاپ ایسوس,ASUS-X509,15000000,18500000,10,active
موبایل سامسونگ,S23-ULTRA,35000000,42000000,5,active
Customers.csv
csv
full_name,phone,national_code,email
علی رضایی,09123456789,0012345678,ali@example.com
```
---
## 🧪 Future Improvements (Roadmap)
```bash
Multi-language support (English/Persian toggle)

Dark/Light theme switcher

Export reports to Excel/PDF

Barcode scanner integration

Email/SMS notification for low stock

REST API with FastAPI

Docker deployment
```
---


### 🤝 Contributing
Contributions, issues, and feature requests are welcome!
Feel free to check the issues page.
---

### 📧 Contact
Developer: سبحان (Sobhan)
Email: sobhan.h.2005@gmail.com
GitHub: sobhan-hossinzadeh
---

### 📜 License
This project is licensed under the MIT License - see the LICENSE file for details.
---

<div dir="rtl">
با تشکر از همه ابزارهای متن‌بازی که ساخت این پروژه را ممکن کردند.

</div> 

