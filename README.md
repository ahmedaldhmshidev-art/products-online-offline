# Products App

<div align="center">

<img src="https://img.shields.io/badge/Kotlin-Android-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin Android" />
<img src="https://img.shields.io/badge/Retrofit-REST%20API-009688?style=for-the-badge" alt="Retrofit REST API" />
<img src="https://img.shields.io/badge/Room-Database-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Room Database" />
<img src="https://img.shields.io/badge/Architecture-MVVM-02569B?style=for-the-badge" alt="MVVM Architecture" />

</div>

<div dir="rtl">

## نبذة عن التطبيق

تطبيق <span dir="ltr">**Android**</span> مبني بلغة <span dir="ltr">**Kotlin**</span> لعرض المنتجات من الإنترنت عبر <span dir="ltr">**REST API**</span>.

يعتمد التطبيق على <span dir="ltr">**Retrofit**</span> لجلب بيانات المنتجات من الشبكة، و<span dir="ltr">**Room Database**</span> لتخزينها محليا مما يتيح تصفح المنتجات حتى في حال عدم توفر اتصال بالإنترنت.

---

## الميزات الرئيسية

- جلب المنتجات من <span dir="ltr">REST API</span> باستخدام <span dir="ltr">Retrofit</span>.
- عرض قائمة المنتجات باستخدام <span dir="ltr">RecyclerView</span>.
- عرض شاشة تفاصيل المنتج عند اختياره.
- دعم العمل عند عدم توفر الإنترنت (<span dir="ltr">Offline Support</span>).
- تخزين البيانات محليا باستخدام <span dir="ltr">Room</span>.
- تنظيم المشروع وفق معمارية <span dir="ltr">MVVM</span>.
- التنقل بين الشاشات باستخدام <span dir="ltr">Navigation Component</span>.
- شريط علوي (<span dir="ltr">Toolbar</span>) مزود بزر لتحديث البيانات يدويا.
- تحميل صور المنتجات بكفاءة باستخدام <span dir="ltr">Glide</span>.

---

## طريقة الاستخدام

1. عند فتح التطبيق يتم جلب المنتجات من الإنترنت.
2. يتم عرض قائمة المنتجات في الواجهة الرئيسية.
3. اضغط على أي منتج لعرض تفاصيله الكاملة.
4. في حال عدم توفر اتصال بالإنترنت يتم عرض البيانات المخزنة محليا.
5. استخدم زر التحديث في الشريط العلوي لإعادة تحميل ومزامنة البيانات.

---

## حالة المشروع

مشروع <span dir="ltr">Android</span> شخصي مكتمل يوضح تطبيق <span dir="ltr">MVVM</span> وجلب البيانات عبر <span dir="ltr">Retrofit</span> والتخزين المحلي عبر <span dir="ltr">Room</span>.

</div>

---

<div dir="ltr">

## Overview

**Products App** is an Android application built with **Kotlin** for browsing products fetched from a **REST API**.

It uses **Retrofit** to retrieve remote product data and **Room Database** to persist data locally so users can view cached products even without an internet connection.

---

## Architecture

The application follows the **MVVM (Model-View-ViewModel)** architecture pattern to separate UI components from data retrieval and persistence logic, coordinating **Retrofit** remote calls and **Room** local storage cleanly.

---

## Tech Stack

| Technology | Usage |
| :--- | :--- |
| **Kotlin** | Primary programming language |
| **Retrofit** | REST API requests |
| **Room** | Local database persistence |
| **Coroutines** | Asynchronous operations |
| **MVVM** | Application architecture |
| **Navigation Component** | Fragment/screen navigation |
| **RecyclerView** | Product list rendering |
| **Glide** | Image loading and caching |

---

## Getting Started

### Requirements
- **Android Studio**
- **Android SDK**
- **Kotlin**

### Setup
1. Clone the repository:
   ```bash
   git clone [https://github.com/ahmedaldhmshidev-art/products-online-offline.git](https://github.com/ahmedaldhmshidev-art/products-online-offline.git)
   ```
2. Open the project in **Android Studio**.
3. Sync the project with **Gradle**.
4. Build and run the application on an emulator or physical device.

---

## Project Status

Completed personal Android project.

---

## Author

**Ahmed Ali Aldhmshi**  
GitHub: [@ahmedaldhmshidev-art](https://github.com/ahmedaldhmshidev-art)

</div>
