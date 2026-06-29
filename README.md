# fcm-sender-nodejs

microservice بسيط جداً لإرسال **Firebase Cloud Messaging (FCM)** notifications — REST API صغير بـ Express يستخدم Firebase Admin SDK. مفيد كـ backend موحد لإرسال push notifications من أي app.

> الاسم المقترح: **`fcm-sender-nodejs`**
> المجلد الحالي: `E:\fcm_sender`
> آخر تعديل: **2025-11-16**

---

## 🎯 الهدف من المشروع

microservice بياخد FCM token + title + body + data، ويبعت push notification:

### الـ API
- `GET /` → health check (يرجع `"FCM sender is running"`)
- `POST /send` → إرسال notification

### الـ Request Body لـ `/send`
```json
{
  "token": "fcm-device-token-here",
  "title": "عنوان الإشعار",
  "body": "نص الإشعار",
  "data": { "key": "value" }
}
```

### الـ Response
```json
// Success
{ "success": true, "id": "projects/plan-fd4d9/messages/..." }

// Error (400 — token missing)
{ "error": "token is required" }

// Error (500)
{ "success": false, "error": "..." }
```

---

## 🛠️ التقنيات المستخدمة

### Backend
- **Node.js** (ES Modules — `"type": "module"`)
- **Express 4.19**
- **firebase-admin 12.5** (Admin SDK للـ FCM)
- **CORS 2.8** (مفعّل لكل الـ origins)

### Configuration
- **Environment variable**: `SERVICE_ACCOUNT_JSON` — محتوى ملف Service Account JSON كامل (كـ string).
- **Environment variable**: `PORT` — البورت (default `8080`).

### Project
- اسم المشروع في Firebase: `plan-fd4d9` (من اسم ملف الـ Service Account).
- الـ Service Account file: `plan-fd4d9-firebase-adminsdk-fbsvc-01647523fd.json` (متضمن في الريبو ⚠️).

---

## 📦 هيكل المشروع

```
fcm_sender/
├── server.js              # كل التطبيق (1.5KB)
├── package.json
├── plan-fd4d9-firebase-adminsdk-fbsvc-01647523fd.json   # ⚠️ Service Account (لا تنشره!)
└── README.md
```

**ملف `server.js` كامل (~50 سطر):**
```js
import express from 'express';
import cors from 'cors';
import admin from 'firebase-admin';

const serviceAccountJson = process.env.SERVICE_ACCOUNT_JSON;
if (!serviceAccountJson) throw new Error('Missing SERVICE_ACCOUNT_JSON');

admin.initializeApp({
  credential: admin.credential.cert(JSON.parse(serviceAccountJson)),
});

const app = express();
app.use(cors());
app.use(express.json());

app.get('/', (_, res) => res.send('FCM sender is running'));

app.post('/send', async (req, res) => {
  try {
    const { token, title, body, data } = req.body;
    if (!token) return res.status(400).json({ error: 'token is required' });

    const message = {
      token,
      notification: { title: title ?? 'إشعار جديد', body: body ?? '' },
      android: { priority: 'high' },
      apns: { headers: { 'apns-priority': '10' } },
      data: data || {},
    };

    const id = await admin.messaging().send(message);
    return res.json({ success: true, id });
  } catch (e) {
    return res.status(500).json({ success: false, error: e.message });
  }
});

const port = process.env.PORT || 8080;
app.listen(port, () => console.log(`FCM sender running on ${port}`));
```

---

## 🚀 طريقة التشغيل

### 1) المتطلبات
- Node.js 18+
- Firebase project + Service Account JSON

### 2) الحصول على Service Account
1. روح لـ Firebase Console → Project Settings → Service Accounts.
2. اضغط **Generate New Private Key**.
3. احفظ الـ JSON (هيكون شكله زي `plan-fd4d9-firebase-adminsdk-fbsvc-XXXXXXXXXX.json`).

### 3) Installation
```bash
cd E:\fcm_sender
npm install
```

### 4) Environment Variables
**Linux / macOS / Git-Bash:**
```bash
export SERVICE_ACCOUNT_JSON="$(cat plan-fd4d9-firebase-adminsdk-fbsvc-01647523fd.json)"
export PORT=8080
```

**Windows PowerShell:**
```powershell
$env:SERVICE_ACCOUNT_JSON = Get-Content 'plan-fd4d9-firebase-adminsdk-fbsvc-01647523fd.json' -Raw
$env:PORT = 8080
```

**أو استخدم `.env` مع dotenv** (مش متضمن — ضيفه يدوياً).

### 5) تشغيل
```bash
npm start        # أو: node server.js
# FCM sender running on 8080
```

### 6) اختبار
```bash
# Health check
curl http://localhost:8080/
# → "FCM sender is running"

# إرسال إشعار
curl -X POST http://localhost:8080/send \
  -H "Content-Type: application/json" \
  -d '{
    "token": "fcm-token-from-client-app",
    "title": "اختبار",
    "body": "ده إشعار تجريبي"
  }'
```

---

## 📝 أوامر مفيدة

| الأمر | الوظيفة |
|---|---|
| `npm start` | تشغيل السيرفر |
| `node server.js` | نفس الشيء |

---

## 📅 آخر تعديل

**2025-11-16**

---

## ⚠️ ملاحظات مهمة

- ⚠️ **`plan-fd4d9-firebase-adminsdk-fbsvc-01647523fd.json` فيه Service Account بصلاحيات Admin كاملة** — **لازم** يكون في `.gitignore`.
- **مفيش authentication** على الـ endpoint — أي حد عارف الـ URL يقدر يبعت إشعارات. لو هنشره على production، **لازم** تضيف API key أو JWT auth.
- **CORS مفتوح لكل الـ origins** (`app.use(cors())`) — مقصود للـ development، **محتاج تقيّده** في production.
- **ES Modules**: `package.json` فيه `"type": "module"` — استخدم `import`/`export` مش `require`.
- **مفيش `dev` script** في package.json — `npm start` هو الـ default.
- **مفيش tests** — المشروع صغير جداً (~50 سطر).
- **لو بعت لإشعارات كتير**: الـ firebase-admin SDK بيتعامل مع retries تلقائياً، بس راقب الـ quota في Firebase Console.
- **Platform support**: الـ message config بيدعم `android` و `apns` (iOS) — للـ web push ضيف `webpush` config.