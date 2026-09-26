Products App

<div align="center"><img src="https://img.shields.io/badge/Kotlin-Android-purple?style=for-the-badge&logo=kotlin" />
<img src="https://img.shields.io/badge/Retrofit-REST%20API-009688?style=for-the-badge" />
<img src="https://img.shields.io/badge/Room-Database-3DDC84?style=for-the-badge" />
<img src="https://img.shields.io/badge/Architecture-MVVM-blue?style=for-the-badge" /></div><div dir="rtl" align="right">نبذة عن التطبيق

تطبيق Android لعرض المنتجات من الإنترنت باستخدام REST API.

يستخدم التطبيق Retrofit لجلب المنتجات، وRoom لتخزين البيانات محليًا وإتاحة عرضها عند عدم توفر اتصال بالإنترنت.

الميزات

- جلب المنتجات من REST API باستخدام Retrofit
- عرض قائمة المنتجات باستخدام RecyclerView
- عرض تفاصيل المنتج
- دعم العمل بدون اتصال بالإنترنت
- تخزين البيانات محليًا باستخدام Room
- استخدام معمارية MVVM
- التنقل بين الشاشات باستخدام Navigation Component
- Toolbar مع زر لتحديث البيانات
- تحميل صور المنتجات باستخدام Glide

</div><div dir="ltr" align="left">Tech Stack

Technology| Usage
Kotlin| Primary programming language
Retrofit| REST API requests
Room| Local database
Coroutines| Asynchronous operations
MVVM| Application architecture
Navigation Component| Screen navigation
RecyclerView| Product list
Glide| Image loading

</div><div dir="rtl" align="right">طريقة الاستخدام

1. عند فتح التطبيق يتم جلب المنتجات من الإنترنت.
2. يتم عرض المنتجات في قائمة.
3. يمكن الضغط على المنتج لعرض تفاصيله.
4. عند عدم توفر الإنترنت يتم عرض البيانات المخزنة محليًا.
5. يمكن استخدام زر التحديث لإعادة تحميل البيانات.

</div><div dir="ltr" align="left">Architecture

The application follows the MVVM architecture pattern.

The application uses Retrofit to retrieve products from the REST API and Room to store the data locally.

</div><div dir="ltr" align="left">Getting Started

Requirements

- Android Studio
- Android SDK
- Kotlin

Setup

1. Clone the repository.

git clone https://github.com/ahmedaldhmshidev-art/products-online-offline.git

2. Open the project in Android Studio.
3. Sync the project with Gradle.
4. Build and run the application.

</div><div dir="ltr" align="left">Project Status

Completed personal Android project.

</div><div dir="ltr" align="left">Author

Ahmed Ali Aldhmshi

GitHub: "ahmedaldhmshidev-art" (https://github.com/ahmedaldhmshidev-art)

</div>