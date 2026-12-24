<div align="center">

# سفرة · Sufra

**Food delivery with live courier tracking and a restaurant dashboard**

[![Live app](https://img.shields.io/badge/Live%20app-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/projects/sufra/) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `SVG Maps` · `Figma`

<img src="docs/cover.webp" alt="Sufra screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**تطبيق توصيل طعام ولوحة مطعم** · 2026

تطبيق توصيل طعام يعمل كاملاً في المتصفح: 12 مطعماً بقوائم وخيارات، أسعار توصيل ووقت وصول تُحسب من موقعك على الخريطة، سلة لمطعم واحد بكوبونات وإكرامية، تسجيل برقم الجوال ورمز تحقق، وتتبّع مباشر للطلب والمندوب. وفي تبويب آخر لوحة المطعم: تنبيه بالطلب الجديد، قبول بوقت تجهيز، جاهز للاستلام، إيقاف مؤقت، تعديل القائمة أو استيرادها، طباعة تذكرة المطبخ وتصدير السجل، والطرفان يتحدثان لحظياً.

**المشكلة:** الطلب بالهاتف يضيع فيه التفصيل، ولا يعرف الزبون كم سيدفع ولا متى يصل، والمطعم يستقبل الطلبات من قنوات متفرقة بلا وقت تجهيز واضح.

**الحل:** تسعير شفاف يُحسب للعنوان قبل الطلب، خيارات واضحة السعر لكل طبق، تتبّع حي بمراحل ووقت متوقع ومندوب على الخريطة، وشاشة مطبخ واحدة تستقبل كل طلب وتحدد وقته.

### أبرز المزايا

- مطاعم مرتبة حسب الموقع والتقييم والوقت والرسوم
- تحديد الموقع على الخريطة أو عنوان محفوظ
- خيارات إجبارية واختيارية وملاحظة للمطبخ
- استيراد قائمة المطعم، طباعة تذكرة المطبخ، وتصدير السجل CSV
- تتبّع مباشر: موافقة، تجهيز، مندوب على الخريطة، تقييم
- لوحة مطعم لحظية: قبول بوقت تجهيز، اعتذار، جاهز، إيقاف مؤقت
- عربي/إنجليزي، فاتح/داكن، والجوال أولاً

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5185/projects/sufra/
npm run build      # type-check, build and prerender to dist/
```

Runs fully in the browser on a built-in mock server, so no backend is needed. `core/` holds the shared plumbing (service layer, auth, i18n, theme, router, formatters) used by all my portfolio apps.

## Technical notes

Food delivery with live order tracking and a restaurant tablet panel — frontend-only, deployed at
`https://abdulhadi.review/projects/sufra/`. Arabic (RTL) first with English, light/dark, phone-first.
The backend is an in-browser mock: payments, SMS codes, couriers, courier tracking and the map are simulated.

**Try the realtime demo:** sign in as the demo customer, order from «بيت الكبسة»
(closed between 03:00 and 11:00 local time), then open `#/partner` in a second tab and sign in as the
restaurant manager. Accept the order there and watch the first tab update, then mark it ready and follow
the courier on the map. The demo clock runs 20× faster; an order left unanswered is accepted after 60 s.

The restaurant panel has an order board (accept, reject, ready, print an 80 mm ticket, copy the order text),
menu availability and prices, menu import from `name, price, category` lines with a restore button,
daily stats, and order history with CSV export.

Demo accounts: one-tap buttons on the sign-in page; the OTP is shown on screen in mock mode (`1234`).
Promo codes: `SUFRA20`, `FREEDEL`. Some restaurants also apply their own offer in the basket.

## Structure

```
src/
  api/          types.ts · services.ts · geo.ts (map, routes, delivery terms — shared by UI and mock)
  mock/         server.ts (routes, pricing, order clock) · seed.ts · data/{cuisines,restaurants}.json
  state/        cart (one restaurant) · quote · where (delivery point) · session (phone OTP) · context (partner tab) · store
  components/   Shell (header, tab bar, cart bar, location sheet) · MapView · ItemSheet · RestaurantCard
                Logo · Icon · ui · DevPanel (mock latency, failures, reset)
  pages/        Home · Restaurant · Search · Cart · Track · Orders · Auth · Account · NotFound
                partner/{Partner, ImportMenu, tools}
  i18n/         ar.ts · en.ts
  styles/       tokens.css · base.css
scripts/        prerender.mjs
docs/           api-contract.md · database-schema.md · architecture.md · lighthouse.json
```

Switch to a real backend with `VITE_USE_MOCK=false` and `VITE_API_URL=…` (see `docs/architecture.md`).

---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
