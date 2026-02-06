# تعليمات التشغيل والاستخدام

## المتطلبات

التطبيق لا يحتاج إلى أي تثبيت أو خادم خلفي. كل ما تحتاجه هو:
- متصفح ويب حديث (Chrome, Firefox, Safari, Edge)
- اتصال بالإنترنت (للوصول إلى Firebase)

## طريقة التشغيل

### 1. التشغيل المحلي (للتطوير)

يمكنك تشغيل التطبيق مباشرة من المجلد باستخدام خادم محلي بسيط:

**باستخدام Python:**
```bash
cd we-c
python3 -m http.server 8000
```

ثم افتح المتصفح على: `http://localhost:8000`

**باستخدام Node.js (npx):**
```bash
cd we-c
npx serve
```

**باستخدام PHP:**
```bash
cd we-c
php -S localhost:8000
```

### 2. النشر على الإنترنت

يمكنك رفع المشروع على أي استضافة ثابتة (Static Hosting) مثل:

#### Firebase Hosting (موصى به)
```bash
# تثبيت Firebase CLI
npm install -g firebase-tools

# تسجيل الدخول
firebase login

# تهيئة المشروع
firebase init hosting

# اختر المجلد: we-c
# النشر
firebase deploy
```

#### Netlify
1. اذهب إلى [netlify.com](https://www.netlify.com/)
2. اسحب وأفلت مجلد `we-c` على الموقع
3. سيتم نشر التطبيق تلقائياً

#### Vercel
```bash
npm install -g vercel
cd we-c
vercel
```

#### GitHub Pages
1. ارفع المشروع على GitHub
2. اذهب إلى Settings > Pages
3. اختر البرانش واحفظ

## استخدام التطبيق

### تسجيل الدخول
1. افتح التطبيق، سيتم توجيهك تلقائياً لصفحة تسجيل الدخول
2. يمكنك تسجيل الدخول عبر:
   - البريد الإلكتروني وكلمة المرور
   - حساب Google
   - حساب Twitter
   - حساب GitHub

### توليد ID المستخدم
- عند تسجيل الدخول لأول مرة، سيتم توليد ID فريد مكون من 8 أرقام
- هذا الـ ID لن يتغير أبداً ويظهر في أعلى الشاشة

### الدخول للغرفة
- يمكنك الدخول للغرفة عبر الرابط: `room.html?id=ROOM_ID`
- استبدل `ROOM_ID` بمعرف الغرفة المطلوب

### مشاركة الغرفة
1. اضغط على زر المشاركة (أيقونة السهم) في الشريط السفلي
2. سيظهر لك رابط الغرفة
3. انسخ الرابط وشاركه مع أصدقائك
4. عند فتح الرابط:
   - إذا كان المستخدم مسجل دخول → سيدخل الغرفة مباشرة
   - إذا لم يكن مسجل → سيتم توجيهه لتسجيل الدخول ثم العودة للغرفة

### إرسال الرسائل
1. اكتب رسالتك في الحقل السفلي
2. اضغط Enter أو زر الإرسال
3. ستظهر رسالتك في منطقة الدردشة

### التبويبات
- **الجميع**: جميع الرسائل في الغرفة
- **الرسائل**: الرسائل الخاصة (قريباً)
- **هدية**: الهدايا المرسلة (قريباً)
- **إشعار**: الإشعارات (قريباً)

## إعدادات Firebase

إذا كنت تريد استخدام مشروع Firebase خاص بك:

1. أنشئ مشروع جديد على [Firebase Console](https://console.firebase.google.com/)
2. فعّل الخدمات التالية:
   - Authentication (Google, Twitter, GitHub, Email/Password)
   - Firestore Database
   - Realtime Database
3. انسخ إعدادات Firebase من Project Settings
4. استبدل الإعدادات في الملفات التالية:
   - `index.html`
   - `login.html`
   - `room.html`
   - `js/firebase-config.js`

مثال على الإعدادات:
```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID",
    databaseURL: "https://YOUR_PROJECT_ID.firebaseio.com"
};
```

## قواعد الأمان في Firebase

### Firestore Rules
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.uid == userId;
    }
    
    match /userIds/{id} {
      allow read: if request.auth != null;
      allow create: if request.auth != null;
    }
    
    match /rooms/{roomId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### Realtime Database Rules
```json
{
  "rules": {
    "roomMessages": {
      "$roomId": {
        ".read": true,
        ".write": "auth != null"
      }
    },
    "activeUsers": {
      "$roomId": {
        ".read": true,
        "$userId": {
          ".write": "auth != null && auth.uid == $userId"
        }
      }
    }
  }
}
```

## استكشاف الأخطاء

### المشكلة: لا يمكن تسجيل الدخول
- تأكد من تفعيل طرق المصادقة في Firebase Console
- تحقق من إعدادات Firebase في الكود

### المشكلة: لا تظهر الرسائل
- تأكد من تفعيل Realtime Database
- تحقق من قواعد الأمان

### المشكلة: لا يتم توليد ID
- تأكد من تفعيل Firestore
- تحقق من وجود مجموعة `userIds`

### المشكلة: الأيقونات الجانبية لا تظهر
- تأكد من وجود مجلد `assets` ووجود الصور فيه
- تحقق من مسارات الصور في `room.html`

## الدعم

إذا واجهت أي مشاكل أو كان لديك أسئلة:
1. راجع ملف `README.md` للمزيد من التفاصيل
2. تحقق من وحدة تحكم المتصفح (F12) للأخطاء
3. راجع وحدة تحكم Firebase للتحقق من البيانات

## الترخيص

هذا المشروع مفتوح المصدر ويمكن استخدامه وتعديله بحرية.
