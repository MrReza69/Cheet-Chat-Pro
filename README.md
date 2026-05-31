# cheetchat 💬

چت real-time با تماس صوتی و تصویری — terminal aesthetic

## ساختار
- `server/index.js` — سرور Node.js با WebSocket و signaling WebRTC
- `public/index.html` — کلاینت کامل (چت + صدا + ویدیو + PWA)
- `public/sw.js` — Service Worker برای PWA
- `public/manifest.json` — manifest برای نصب PWA

## Deploy روی Render (رایگان)

### ۱. سه بار deploy کن
هر سه سرویس در `render.yaml` تعریف شدن. با یک repo سه تا service جداگانه بساز.

### ۲. URLها رو توی index.html بذار
فایل `public/index.html` رو باز کن، آرایه `SERVERS` رو پیدا کن:

```js
const SERVERS = [
  { name: 'server-1', url: null }, // همین سرور — تغییر نده
  { name: 'server-2', url: 'https://cheetchat-2.onrender.com' }, // URL سرور ۲
  { name: 'server-3', url: 'https://cheetchat-3.onrender.com' }, // URL سرور ۳
];
```

URL واقعی سرورهای ۲ و ۳ رو از Render dashboard بگیر و جایگزین کن.

### ۳. دوباره deploy کن
بعد از تغییر URL ها، تمام سرویس‌ها رو دوباره deploy کن.

## قابلیت‌ها
- ✅ چت متنی real-time
- ✅ تماس صوتی (WebRTC peer-to-peer)
- ✅ تماس تصویری (WebRTC peer-to-peer)
- ✅ انتخاب سرور در صفحه ورود
- ✅ Auto-reconnect با exponential backoff
- ✅ Keep-alive هر ۱۴ دقیقه (جلوگیری از sleep در Render رایگان)
- ✅ PWA (نصب روی موبایل)
- ✅ تاریخچه ۱۰۰ پیام آخر
# Cheet-Chat-Pro
