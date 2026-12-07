# GAB-X COIN RUSH

Tanga tutish o'yini: Firebase Auth, Firestore, reyting, donat (coin) so'rovlari va admin panel.
Qimor emas: coinlar pulga almashtirilmaydi.

## Fayllar
- `index.html` — butun ilova
- `firestore.rules` — Firestore xavfsizlik qoidalari

## Ishga tushirish
1. Repo → Settings → Pages → Branch: `main`, Folder: `/ (root)` → Save.
2. Firebase Console (loyiha `gab-x-mini`) → Firestore → Rules → `firestore.rules` mazmunini joylab Publish qiling.
3. Authentication → Sign-in method → Email/Password yoqing.
4. Authentication → Settings → Authorized domains ga `USERNAME.github.io` ni qo'shing.
5. CEO hisobi bilan kiring → Admin → to'lov ma'lumotini kiriting.

## Xavfsizlik
- Service Account kalitlarini repoga joylamang. Bu loyihada ular kerak emas.
- `apiKey` Firebase web uchun ochiq bo'ladi, himoya Security Rules orqali ishlaydi.
- Coinni faqat admin qo'sha oladi.
