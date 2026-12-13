# گزارش جامع ممیزی فنی، امنیتی، تجربه کاربری، کارایی، سئو و تجاری پروژه **WaveloT.tech / Waveiot.tech B.V.**

> **وضعیت ممیزی:** این گزارش صرفاً بر پایه بررسی ایستای کامل سورس‌کد، پیکربندی‌ها، دارایی‌های استاتیک، خروجی Build موجود در پوشه `dist/` و تست‌های غیرمخرب و خواندنی (Read-Only) تهیه شده است. در طول این ممیزی **هیچ فایل کد، پیکربندی یا وابستگی پروژه تغییر داده نشده است**.

---

## خلاصه اجرایی (Executive Summary)

پروژه حاضر یک وب‌سایت **Single Page Application (SPA)** دوزبانه (`en` و `nl`) و بدون سرور بک‌اند (Stateless Static Frontend) برای معرفی و نمایش تعاملی سه‌بعدی سخت‌افزار ردیاب چشم **WaveloT.tech** (متعلق به **Waveiot.tech B.V.** در تیلبورگ هلند) است. رابط بصری صفحه اصلی و صحنه تعاملی Three.js (`EyeTrackerScene.tsx`) از نظر مهندسی گرافیک سه‌بعدی، پالت رنگی منسجم (`Wave Blue` / `Dawn Ash`) و پایداری تایپ‌اسکریپت (`tsc --noEmit` بدون خطا) سطح بالایی دارد، اما در لایه‌های **یکپارچگی عملکردی محصول، بهینه‌سازی دارایی‌ها، کدهای مرده (Dead Code)، دسترس‌پذیری (WCAG) و سئو/آمادگی تجاری** دچار شکاف‌های بحرانی است:

1. **۳ نقص عملکردی مستقیم در مسیر تبدیل کاربر (Lead Conversion & Product Showcase):**
   - کامپوننت `HardwareLoupeShowcase` در صفحه محصول (`src/components/HardwareLoupeShowcase.tsx`) عملاً نمایش تصاویر، سوئیچر مراحل و ذره‌بین را رندر نمی‌کند و فقط یک بنر متنی ایستا نمایش می‌دهد.
   - کامپوننت `ProductReleaseDossierCard` (`src/components/ProductReleaseDossierCard.tsx`) منطق و state فرم ثبت‌نام را دارد اما کل تگ `<form>` از JSX حذف شده است.
   - فرم‌های خبرنامه صفحه خانه (`src/pages/HomePage.tsx`) و تماس صفحه درباره ما (`src/pages/AboutPage.tsx`) پیام موفقیت نمایش می‌دهند اما داده کاربر را به هیچ API، ایمیل یا فضای ذخیره‌سازی ارسال نمی‌کنند و بلافاصله در حافظه پاک می‌شوند.
2. **حجم سنگین و تکرار دارایی‌ها در خروجی تولید (`dist/` = `34 MB`):**
   - حدود **۲٬۴۹۰ خط کد مرده** در ۳ ماژول رهاشده (`KinematicsExplorer.tsx`، `kinematicsSceneHelpers.ts`، `productSceneModels.ts`) به همراه مدل‌های سه‌بعدی بلااستفاده (`eye_anatomy.glb` با حجم `3.8 MB` و `camera_pod/` با حجم `~1.7 MB`) و ده‌ها فایل PNG/MP4 بلااستفاده در `public/assets/aistudio/` (`14 MB`) و کپی مضاعف `src/assets/images/` (`4.1 MB`) باعث تورم شدید خروجی نهایی شده‌اند.
   - ناهمخوانی لینک‌های `<link rel="preload">` در `index.html` با تصاویر واقعی لودشده در `HomePage` و `ProductPage` باعث دانلود اضافی تصاویر بدون استفاده در لود اولیه می‌شود.
3. **نقص‌های دسترس‌پذیری (WCAG 2.1 AA) و ترجمه:** وجود کنترل‌های تعاملی تودرتو (`<button>` داخل `<div role="button">`)، ویجت گیمبال فقط-اشاره‌گر بدون پشتیبانی صفحه‌کلید، و باقی ماندن چند برچسب انگلیسی هاردکدشده در حالت زبان هلندی (`nl`).
4. **هویت برند و سئو:** استفاده هم‌زمان از نام‌های `WaveloT.tech`، `Waveiot.tech B.V.`، `WAVELO` و باقی ماندن نام قدیمی `"Helder — Product Launch"` در `metadata.json`؛ به همراه مسیریابی مبتنی بر Hash (`#home`، `#product`، `#about`) و تگ ایستای `<html lang="en">` در `index.html`.

---

## فاز ۱ — شناسایی و نقشه‌برداری کامل پروژه

### ۱. نام، نوع و هدف محصول
- **نام محصول / برند در رابط کاربری:** `WaveloT.tech` (در بخش‌هایی `WAVELO` و در اطلاعات حقوقی شرکت `Waveiot.tech B.V.`)؛ در `metadata.json` به‌اشتباه `"Helder — Product Launch"` ثبت شده است.
- **نوع محصول:** وب‌سایت معرفی سخت‌افزار، ویترین تعاملی سه‌بعدی (WebGL) و جذب سرنخ (Product Showcase & Brand Launch SPA).
- **هدف:** معرفی سیستم ردیاب چشم دو-محوره ریلی بالاسری (`1,080 mm` ریل آلومینیومی با گیمبال و دوربین `90 Hz` مادون‌قرمز `850 nm` برای میزهای سه‌مانیتوره)، ارائه شبیه‌ساز سه‌بعدی تعاملی و نمایش مشخصات مهندسی به زبان‌های انگلیسی و هلندی.

### ۲. زبان‌ها، فریم‌ورک‌ها و کتابخانه‌های اصلی (با نسخه دقیق از `package.json`)
| دسته | ابزار / کتابخانه | نسخه در `package.json` | وضعیت استفاده واقعی در `src/` |
|---|---|---|---|
| زبان و کامپایلر | TypeScript | `^7.0.2` | فعال (تمام فایل‌های `src/` با `.ts`/`.tsx`) |
| رابط کاربری | React & React DOM | `^19.0.1` | فعال |
| ابزار بیلد و Dev Server | Vite + `@vitejs/plugin-react` | `^8.3.0` / `^6.1.1` | فعال |
| استایل‌دهی | Tailwind CSS v4 + `@tailwindcss/vite` + `autoprefixer` | `^4.3.3` / `^4.3.3` / `^10.4.21` | فعال (`@import "tailwindcss";` در `src/index.css`) |
| گرافیک سه‌بعدی | Three.js + `@types/three` | `^0.187.0` | فعال (`EyeTrackerScene.tsx` و ماژول‌های وابسته) |
| انیمیشن | Motion (`motion/react`) | `^12.23.24` | فعال (`src/App.tsx`) |
| آیکون‌ها | Lucide React | `^0.546.0` | فعال |
| پکیج‌های سرور/AI نصب‌شده اما بلااستفاده | `express` (`^4.21.2`), `dotenv` (`^17.2.3`), `@google/genai` (`^2.4.0`), `tsx` (`^4.21.0`), `@types/express` (`^4.17.21`) | در `package.json` | **بلااستفاده** — هیچ ایمپورت یا فایل سروری در پروژه وجود ندارد |
| ابزار اجرا/تست | `@types/node`, `esbuild` | `^22.14.0` / `^0.25.0` | زیرساخت Vite/Node |

### ۳. معماری کلی و ساختار پوشه‌ها
پروژه از الگوی **Client-Side Rendered SPA** پیروی می‌کند. کل منطق برنامه و داده‌های دوزبانه در کلاینت اجرا می‌شوند:

```text
/
├── .env.example                 # الگوی متغیرهای محیطی (GEMINI_API_KEY, APP_URL) - بدون فایل .env واقعی
├── .gitignore                   # نادیده گرفتن node_modules, dist, *.local
├── Info.md                      # مستندات فارسی معرفی پشته فنی پروژه
├── bun.lock                     # فایل قفل وابستگی‌های Bun (دارای 269 پکیج از جمله three@0.187.0)
├── index.html                   # سند ورودی HTML، متاتگ‌های OG، preload تصاویر و Google Fonts
├── metadata.json                # متادیتای پلتفرم AI Studio (نام قدیمی Helder و قابلیت Gemini بدون استفاده)
├── package.json                 # اسکریپت‌ها و وابستگی‌ها
├── tsconfig.json                # پیکربندی تایپ‌اسکریپت (strict: false به‌صورت پیش‌فرض، noEmit: true)
├── vite.config.ts               # پیکربندی Vite + manualChunks + پلاگین copy-unbundled-src-assets
├── public/                      # دارایی‌های استاتیک کپی‌شونده به ریشه dist/ (حدود 23 MB)
│   ├── assets/aistudio/         # تصاویر WebP/PNG/JPEG، لوگوها و یک ویدیو MP4 3.3MB (حدود 14 MB)
│   └── models/                  # مدل‌های سه‌بعدی GLB/GLTF (operator.glb, eye_anatomy.glb, camera_pod/)
└── src/
    ├── main.tsx                 # نقطه ورود React (createRoot)
    ├── App.tsx                  # پوسته اصلی، لودر بوت، state زبان و صفحه، مسیریابی Hash
    ├── index.css                # Tailwind v4 @theme tokens و انیمیشن‌های CSS + prefers-reduced-motion
    ├── assets/images/           # تصاویر محلی (WebP و JPG، حدود 4.1 MB)
    ├── i18n/translations.ts     # فرهنگ لغت و محتوای کامل EN / NL (1,145 خط)
    ├── utils/assetPreloader.ts  # کش حافظه و پیش‌بارگذاری پس‌زمینه تصاویر و operator.glb
    ├── pages/
    │   ├── HomePage.tsx         # صفحه اصلی (Hero، دوربین 2D، نوار متحرک، صحنه 3D، شبکه ASCII، آکاردئون، نکات، فرم خبرنامه)
    │   ├── ProductPage.tsx      # صفحه محصول (Hero، بنچمارک 2-DOF، بازرس سخت‌افزار ناقص، ماتریس مشخصات، کارت دوزیه ناقص)
    │   └── AboutPage.tsx        # صفحه درباره ما (Hero، آمار، داستان شرکت، گالری تیم، نقشه تعاملی تیلبورگ، فرم تماس)
    └── components/
        ├── BrandLogo.tsx
        ├── EngineeringAccordion.tsx
        ├── EyeTrackerScene.tsx        # موتور اصلی WebGL/Three.js (3,745 خط - lazy loaded)
        ├── eyeTrackerTextures.ts      # بافت‌های پویای 2D Canvas برای مانیتورها، ماگ، میز و هولوگرام (1,955 خط)
        ├── EyeTrackingLoader.tsx
        ├── Footer.tsx
        ├── HardwareLoupeShowcase.tsx  # کامپوننت ناقص بازرسی سخت‌افزار (456 خط؛ رندر تصویر و تب‌ها حذف شده)
        ├── Header.tsx
        ├── HeroInteractiveEye.tsx     # دوربین تعاملی 2D SVG دنبال‌کننده ماوس و اسکرول (512 خط)
        ├── InteractiveLocationCard.tsx
        ├── KinematicMarquee.tsx
        ├── KinematicsExplorer.tsx     # کد مرده (1,682 خط - هیچ‌جا ایمپورت نشده)
        ├── kinematicsSceneHelpers.ts  # کد مرده (375 خط - فقط توسط KinematicsExplorer استفاده می‌شود)
        ├── OpticalAsciiTiles.tsx
        ├── PrecisionButton.tsx
        ├── ProductDofBento.tsx
        ├── ProductReleaseDossierCard.tsx # کارت دوزیه با فرم حذف‌شده از JSX
        ├── ProductSpecMatrix.tsx
        ├── productSceneModels.ts      # کد مرده (433 خط - فقط توسط KinematicsExplorer استفاده می‌شود)
        ├── realisticOperator.ts       # لودر و کنترل‌کننده آناتومی، چشم و بیان چهره operator.glb
        ├── ResilientImage.tsx
        ├── SpotlightCard.tsx
        └── TeamScrollGallery.tsx
```

### ۴. نقاط ورود Frontend و Backend
- **Frontend Entry Points:**
  - سند HTML: `/index.html` (بارگذاری ماژول `/src/main.tsx`).
  - نقطه ورود JS/TS: `/src/main.tsx` (خط ۱ تا ۵) که `<App />` را در `#root` رندر می‌کند.
  - کامپوننت ریشه: `/src/App.tsx`.
- **Backend Entry Points:**
  - **وجود ندارد.** هیچ فایل `server.ts`، `server.js` یا مسیر `/api/*` در مخزن وجود ندارد و پروژه در زمان اجرا کاملاً سمت کلاینت (Static SPA) است.

### ۵. صفحات، Routeها، Layoutها و کامپوننت‌های اصلی
مسیریابی از کتابخانه Router استفاده نمی‌کند و در `src/App.tsx:16-95` با `window.location.hash` و state داخلی `page` مدیریت می‌شود:
- **Layout مشترک (`src/App.tsx:98-165`):** شامل `MotionConfig (reducedMotion="user")`، لودر اولیه تمام‌صفحه (`EyeTrackingLoader`)، هدر ثابت (`Header`)، بخش `<main>` با انیمیشن `AnimatePresence mode="wait"` و فوتر (`Footer`).
- **صفحات:**
  1. `#home` (`HomePage.tsx`): صفحه پیش‌فرض؛ شامل Hero تمام‌صفحه به همراه `HeroInteractiveEye`، `KinematicMarquee`، `EyeTrackerScene` (به صورت `React.lazy`)، کارت‌های ۳ ستون و `OpticalAsciiTiles`، `EngineeringAccordion`، کارت‌های نکات عملیاتی و فرم خبرنامه.
  2. `#product` (`ProductPage.tsx`): Hero با پارالاکس نشانگر و ۴ کارت آمار، `KinematicMarquee`، `ProductDofBento` (اسلایدر محور X و گیمبال ۲ محوره)، `HardwareLoupeShowcase` (ناقص)، `ProductSpecMatrix`، و `ProductReleaseDossierCard` (فرم حذف‌شده).
  3. `#about` (`AboutPage.tsx`): Hero، آمار شرکت، داستان و تصاویر استودیو/ساختمان، ۳ اصل طراحی، `TeamScrollGallery`، اطلاعات تماس رسمی و `InteractiveLocationCard` و فرم تماس.

### ۶. APIها، سرویس‌ها، Middlewareها و جریان داده
- **API و Middleware بک‌اند:** وجود ندارد. هیچ درخواست `fetch` به API خارجی یا بک‌اند ارسال نمی‌شود.
- **تنها درخواست‌های شبکه داخلی در زمان اجرا:**
  - دریافت مدل `operator.glb` در `src/components/realisticOperator.ts:214` (با `GLTFLoader`) و پیش‌بارگذاری آن در `src/utils/assetPreloader.ts:90` (`fetch('/models/operator.glb', { cache: 'force-cache' })`).
  - دریافت تصاویر استاتیک از `/assets/aistudio/*`، `/src/assets/images/*` و تصاویر باندل‌شده Vite.
- **جریان داده:** داده‌های متنی به‌صورت ثابت از `translations[language]` در `src/i18n/translations.ts` خوانده می‌شوند و از طریق props به صفحات و کامپوننت‌ها تزریق می‌گردند. تغییرات تعاملی (زبان، مسیر صفحه، وضعیت فرم‌ها، تنظیمات صحنه 3D) تنها در React State و `Ref`های حافظه موقت مرورگر نگهداری می‌شوند.

### ۷. دیتابیس، مدل‌ها و Migrationها
- **وجود ندارد.** هیچ دیتابیس رابطه‌ای یا غیررابطه‌ای، اسکیما، ORM (مانند Drizzle/Prisma) یا لایه ذخیره‌سازی پایدار (حتی `localStorage`/`IndexedDB`/`sessionStorage`) در پروژه وجود ندارد.

### ۸. سیستم احراز هویت، نقش‌ها و سطح دسترسی
- **وجود ندارد.** هیچ سیستم لاگین، سشن، کوکی، توکن JWT/OAuth یا کنترل دسترسی (RBAC) در پروژه پیاده‌سازی نشده است و تمامی صفحات عمومی هستند.

### ۹. فایل‌های تنظیمات، متغیرهای محیطی و وابستگی‌ها
- **`.env.example`:** دو متغیر `GEMINI_API_KEY` و `APP_URL` را به‌عنوان نمونه پلتفرم تعریف کرده است، اما در کل کد `src/` و `vite.config.ts` هیچ خوانش `import.meta.env` یا `process.env.GEMINI_API_KEY` وجود ندارد (تنها `process.env.DISABLE_HMR` در `vite.config.ts:52,54` خوانده می‌شود). هیچ فایل `.env` واقعی در مخزن نیست.
- **`vite.config.ts`:** شامل پلاگین React، Tailwind، تقسیم‌بندی باندل (`vendor-three`، `vendor-motion`، `vendor-icons`)، `allowedHosts: true` و پلاگین سفارشی `copy-unbundled-src-assets` (`vite.config.ts:16-29`) که کل پوشه `src/assets` را هنگام بیلد به `dist/src/assets` کپی می‌کند.
- **`tsconfig.json`:** هدف `ES2022`، `moduleResolution: "bundler"`، `allowJs: true`، `noEmit: true`؛ فاقد `"strict": true`، `"noUnusedLocals": true` یا `"noUnusedParameters": true`.

### ۱۰. روش Build، Run، Test و Deploy
از `package.json:6-12`:
- `npm run dev`: اجرای `vite --port=3000 --host=0.0.0.0` (سرور توسعه و پاسخ HTTP 200 در پورت 3000 تایید شد).
- `npm run build`: اجرای `vite build` و تولید خروجی استاتیک در `dist/` (موجود و تاییدشده به حجم `34 MB`).
- `npm run preview`: اجرای `vite preview`.
- `npm run lint`: اجرای `tsc --noEmit` (در بررسی انجام‌شده با کد خروج 0 و بدون خطا پاس شد).
- **تست خودکار (Unit / Integration / E2E):** **وجود ندارد.** هیچ فایل تست (`*.test.*`, `*.spec.*`) یا فریم‌ورک تست (Vitest/Jest/Playwright) یا ابزار Lint استاتیک (ESLint/Stylelint) در پروژه نصب نشده است.
- **استقرار (Deploy):** تنها نیازمند میزبانی استاتیک پوشه `dist/` (مانند Nginx، Cloudflare Pages، Vercel، Netlify) بدون نیاز به اجرای Node.js در تولید.

### ۱۱. سرویس‌ها و APIهای خارجی
- **Google Fonts (`index.html:50-55`):** دریافت آنلاین فونت‌های `DM Sans` و `Plus Jakarta Sans` از `fonts.googleapis.com` و `fonts.gstatic.com`.
- **Google Maps Search Link (`src/components/InteractiveLocationCard.tsx:85,170`):** لینک خروجی (`<a>` با `target="_blank" rel="noopener noreferrer"`) به مختصات و آدرس تیلبورگ (`Renkumlaan 117, 5035 EC Tilburg`). هیچ فراخوانی API گوگل مپس انجام نمی‌شود.
- **URLهای تزئینی داخل بافت Canvas (`src/components/eyeTrackerTextures.ts:1549-1551`):** رشته‌های نمایشی ساختگی (`techpulse.news`, `voyageplate.com`, `oceanatlas.org`) صرفاً به‌عنوان متن روی مانیتور سه‌بعدی نقاشی می‌شوند و هیچ درخواست شبکه‌ای ارسال نمی‌کنند.

### ۱۲. وضعیت مستندات، README و راهنماها
- **`README.md`:** وجود ندارد.
- **`Info.md` (`46` خط):** فایل راهنمای فارسی در ریشه پروژه وجود دارد که پشته فنی، نبود بک‌اند و نبود دیتابیس را توضیح داده است. **نکته ممیزی:** خط ۲۱ `Info.md` ادعا می‌کند مدل‌های «آناتومی چشم و صحنه‌های سینماتیک» در سایت استفاده می‌شوند، در حالی که `KinematicsExplorer.tsx` و `eye_anatomy.glb` در رابط کاربری فعلی هیچ جا لود یا رندر نمی‌شوند.

### نمودار متنی معماری جریان داده و ارتباط اجزا

```text
[Browser / User]
   │
   ├──► /index.html ──► Google Fonts CDN (DM Sans, Plus Jakarta Sans)
   │                ──► Preloads (2 عدد ناهماهنگ با Heroهای واقعی)
   │
   └──► /src/main.tsx ──► /src/App.tsx
                           ├── State: language ('en'|'nl'), page ('home'|'product'|'about' via #hash)
                           ├── Preloader: assetPreloader.ts ──► /assets/aistudio/*, /src/assets/images/*, /models/operator.glb
                           ├── Shared Chrome: Header.tsx, Footer.tsx, BrandLogo.tsx, EyeTrackingLoader.tsx
                           │
                           ├──► HomePage.tsx
                           │     ├── HeroInteractiveEye.tsx (2D SVG + pointer/scroll rAF)
                           │     ├── EyeTrackerScene.tsx [React.lazy]
                           │     │     ├── realisticOperator.ts ──► fetch /models/operator.glb
                           │     │     └── eyeTrackerTextures.ts ──► 2D CanvasTextures + nature_*.jpg
                           │     ├── OpticalAsciiTiles.tsx, EngineeringAccordion.tsx, SpotlightCard.tsx
                           │     └── Newsletter <form> ──► [Ephemeral React State - بدون ارسال/ذخیره]
                           │
                           ├──► ProductPage.tsx
                           │     ├── ProductDofBento.tsx (Slider + Gimbal)
                           │     ├── HardwareLoupeShowcase.tsx ──► [ناقص: بدون رندر تصویر/ذره بین/تب]
                           │     ├── ProductSpecMatrix.tsx (ASCII Canvas + Spec Cards)
                           │     └── ProductReleaseDossierCard.tsx ──► [ناقص: منطق فرم بدون تگ <form>]
                           │
                           └──► AboutPage.tsx
                                 ├── TeamScrollGallery.tsx, InteractiveLocationCard.tsx (──► Google Maps Link)
                                 └── Contact <form> ──► [Ephemeral React State - بدون ارسال/ذخیره]

   [کدهای رهاشده / Dead Code در src/components/ (در هیچ صفحه‌ای ایمپورت نشده‌اند)]
   ├── KinematicsExplorer.tsx (1,682 خط)
   ├── kinematicsSceneHelpers.ts (375 خط)
   └── productSceneModels.ts (433 خط) ──► /models/eye_anatomy.glb & /models/camera_pod/*
```

---

## فاز ۲ — ممیزی جامع Frontend و چندتخصصی

در این بخش تمام یافته‌ها بر اساس شواهد عینی کد و خروجی ابزارها در چهار دسته شفاف دسته‌بندی شده‌اند:
- **مشکل قطعی:** ایراد، باگ، کد شکسته یا نقص قابل اثبات با مسیر فایل و شماره خط.
- **ریسک بالقوه:** نقطه‌ای که تحت شرایط خاص (ترافیک، مرورگر، مقیاس‌پذیری یا تغییر محیط) می‌تواند منجر به خطا یا آسیب شود.
- **پیشنهاد بهبود:** ارتقای استاندارد مهندسی، سئو، UX، نگهداری و ارزش تجاری.
- **مورد بررسی‌نشده:** مواردی که به‌دلیل محدودیت‌های محیط ممیزی (عدم وجود بک‌اند، عدم اجرای مرورگر Headless/Lighthouse یا تست نفوذ واقعی) بررسی نشده‌اند.

---

### ۰. ممیزی تفصیلی Frontend (پوشش کامل ۱۷ محور روی تمام صفحات و کامپوننت‌ها)

#### ۰.۱. کیفیت ساختار کد، خوانایی، نگهداشت‌پذیری و تفکیک مسئولیت‌ها
- **`مشکل قطعی` — فایل‌های تک‌تکه عظیم (God Components / Monoliths):**
  - `src/components/EyeTrackerScene.tsx` دارای **۳٬۷۴۵ خط** کد است و هم‌زمان راه‌اندازی WebGL، نورپردازی، ساخت هندسه میز/ریل/گیمبال/مانیتورها/صندلی/لوازم، انیمیشن ریل و چشم، ماشین حالت مکالمه ۵ مرحله‌ای، کنترل لمسی موبایل، `OrbitControls`، و حدود ۳۰۰ خط JSX پنل کنترل را یک‌جا در یک کامپوننت نگهداری می‌کند.
  - `src/components/eyeTrackerTextures.ts` (**۱٬۹۵۵ خط**) تمامی بافت‌های Procedural (چوب، ماگ، دفترچه، پلاک برند، ۸ حالت مانیتور و بنر هولوگرام) را در یک فایل جمع کرده است.
  - `src/i18n/translations.ts` (**۱٬۱۴۵ خط**) کل اینترفیس‌ها و محتوای دو زبان را در یک فایل واحد نگه می‌دارد که شامل داده‌های کد مرده (`breakdownStages` و `simulator*`) نیز هست.
  - `src/components/KinematicsExplorer.tsx` (**۱٬۶۸۲ خط**) به همراه `kinematicsSceneHelpers.ts` (**۳۷۵ خط**) و `productSceneModels.ts` (**۴۳۳ خط**) نیز ساختار یکپارچه مشابه دارند اما به‌کل بلااستفاده هستند.
- **`پیشنهاد بهبود`:** تفکیک `EyeTrackerScene.tsx` به زیرماژول‌های مستقل (ساخت صحنه و مش‌ها، موتور انیمیشن و ماشین حالت، هوک مدیریت WebGL/ResizeObserver، و کامپوننت UI پنل کنترل) و تقسیم `translations.ts` به فایل‌های `en.ts` و `nl.ts`.

#### ۰.۲. معماری کامپوننت‌ها، تکرار کد و وابستگی‌های غیرضروری
- **`مشکل قطعی` — کامپوننت‌های نیمه‌کاره با رابط شکسته:**
  - `src/components/HardwareLoupeShowcase.tsx:28-37,400-455`: تمام داده‌های ۴ زاویه (`STAGES_EN`/`STAGES_NL`) را تعریف کرده و از `ProductPage.tsx:166-170` پراپ‌های `imageSrc` و `imageAlt` می‌گیرد، اما آن‌ها را مصرف نمی‌کند و هیچ تصویر/تب/ذره‌بینی رندر نمی‌شود.
  - `src/components/ProductReleaseDossierCard.tsx:1-47,83-112`: ایمپورت‌ها و هوک‌های فرم (`email`, `error`, `submitted`, `handleSubmit`) را دارد ولی کل `<form>` از خروجی JSX حذف شده است.
- **`مشکل قطعی` — تکرار کد و منطق در لایه UI:**
  - سوئیچر زبان `EN` / `NL` با منطق و استایل تکراری دو بار در `src/components/Header.tsx:132-181` (دسکتاپ) و `257-286` (موبایل) و یک بار دیگر در `src/components/Footer.tsx:61-67` پیاده شده است.
  - الگوی Regex اعتبارسنجی ایمیل (`/^\S+@\S+\.\S+$/` معادل `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`) به‌صورت کپی‌شده در سه فایل `HomePage.tsx:68`، `AboutPage.tsx:29` و `ProductReleaseDossierCard.tsx:39` تکرار شده است.
  - ساختار Hero تمام‌صفحه (`min-h-[100svh]` + گرادیان دوجهته + عنوان `clamp(...)` + دکمه اسکرول دایره‌ای پایین) در `HomePage.tsx:81-145`، `ProductPage.tsx:48-146` و `AboutPage.tsx:48-92` تکرار شده است.
- **`مشکل قطعی` — وابستگی‌های غیرضروری در `package.json`:** پکیج‌های `express`، `dotenv`، `@google/genai`، `tsx` و `@types/express` (`package.json:14,18,19,34,36`) هیچ مصرفی در پروژه ندارند.

#### ۰.۳. مدیریت State و چرخه عمر کامپوننت‌ها
- **`مشکل قطعی` — شناسه تکراری SVG در صورت رندر هم‌زمان `EyeTrackingLoader`:**
  - `src/components/EyeTrackingLoader.tsx:62,68` از شناسه‌های ثابت DOM (`id="waveStrokeGrad"` و `id="irisApertureClip"`) استفاده می‌کند. هنگام بوت صفحه اصلی، `App.tsx:101-116` (لودر تمام‌صفحه)، `HomePage.tsx:165-173` (`Suspense` fallback) و `EyeTrackerScene.tsx:3421-3427` (لودر GLB) می‌توانند هم‌زمان در DOM حضور داشته باشند و ID تکراری ایجاد کنند. استفاده از `React.useId()` ضروری است.
- **`مشکل قطعی` — رها ماندن `setTimeout` در `InteractiveLocationCard` و `EyeTrackerScene`:**
  - `src/components/InteractiveLocationCard.tsx:28`: `window.setTimeout(() => setCopied(false), 1800)` در `ref` ذخیره نمی‌شود و هنگام Unmount یا کلیک‌های پیاپی پاک‌سازی (`clearTimeout`) نمی‌گردد (Race Condition روی وضعیت `copied`).
  - `src/components/EyeTrackerScene.tsx:2209-2211`: تایمر ۱۸۰ میلی‌ثانیه‌ای `setGlbLoaded(true)` با فلگ `disposed` محافظت شده، اما در تابع cleanup خط `3110` با `clearTimeout` لغو نمی‌شود.
- **`مشکل قطعی` — بازنشانی نشدن `imgError` در تغییر `variant` لوگو:**
  - `src/components/BrandLogo.tsx:14`: در صورت خطای بارگذاری یکی از دو فایل لوگو (`wavelo-logo-white.webp` یا `wavelo-logo-dark.webp`)، مقدار `imgError` برای همیشه `true` می‌ماند و با اسکرول صفحه و تغییر `variant` (سفید ↔ تیره) دیگر تصویر جدید امتحان نمی‌شود (`useEffect` روی `src` وجود ندارد).
- **`نکته مثبت + ریسک بالقوه` — همگام‌سازی State با `Ref` در حلقه WebGL:**
  - `EyeTrackerScene.tsx` برای جلوگیری از ساخت مجدد صحنه در تغییر هر تنظیم (مثل رنگ بدنه، حالت مانیتور، مکث و...) تنظیمات را در `Ref` آینه می‌کند و از انباشت Context جلوگیری می‌کند (الگوی صحیح). با این حال `src/main.tsx:5` برنامه را در `<React.StrictMode>` نپیچانده است؛ در نتیجه تست چرخه دوگانه Mount/Unmount (به‌خصوص برای `warmStarted` سراسری در `assetPreloader.ts:73` و پاک‌سازی منابع WebGL) در محیط توسعه اجرا نمی‌شود.
  - در `HomePage.tsx:51` برای ارسال دستور اسکرول/نمای دوربین به `EyeTrackerScene` از `nonce: Date.now()` استفاده شده؛ اگر دو فراخوانی در یک میلی‌ثانیه رخ دهد `useEffect` فعال نمی‌شود (استفاده از شمارنده صعودی یا `crypto.randomUUID` امن‌تر است).

#### ۰.۴. مدیریت فرم‌ها، اعتبارسنجی ورودی و پیام خطا
- **`مشکل قطعی` — فقدان واقعی ارسال و ذخیره‌سازی داده در همه فرم‌ها:**
  - `HomePage.tsx:65-76` (خبرنامه)، `AboutPage.tsx:27-39` (تماس) و `ProductReleaseDossierCard.tsx:37-47` (فرم حذف‌شده از JSX) هیچ ارسال شبکه‌ای یا ذخیره‌سازی واقعی ندارند و داده کاربر پس از پیام موفقیت از بین می‌رود.
- **`مشکل قطعی` — نبود خطای تفکیک‌شده برای فیلدها در فرم تماس `AboutPage`:**
  - `src/pages/AboutPage.tsx:30-33,347-351`: هر سه فیلد `name`، `email` و `message` فقط یک پیام خطای مشترک زیر فرم نمایش می‌دهند؛ هیچ نشانگر بصری (`border-red-*`)، `aria-invalid` یا `aria-describedby` روی فیلد خطادار قرار نمی‌گیرد.
- **`ریسک بالقوه` — نبود محدودیت طول (`maxLength`) و `autoComplete`:**
  - هیچ فیلدی در `HomePage.tsx:312-322` و `AboutPage.tsx:293-345` دارای `maxLength` (مثلاً برای پیام `textarea`)، `required` یا `autoComplete="name"` / `autoComplete="email"` نیست.

#### ۰.۵. مدیریت Loading، Empty State، Error State و Success State
- **Loading State (وضعیت مثبت کلی + شکاف):**
  - `App.tsx:28-79`: لودر اولیه با شمارنده پیشرفت (`32%` تا `100%`) و تایمر ایمنی `850ms` از قفل شدن صفحه جلوگیری می‌کند و `prefers-reduced-motion` را رعایت می‌نماید.
  - `HomePage.tsx:164-174` و `EyeTrackerScene.tsx:3421-3427`: هر دو حالت Lazy load جاوااسکریپت و دانلود `operator.glb` دارای نمایشگر پیشرفت (`EyeTrackingLoader`) هستند.
- **`مشکل قطعی` — پنهان کردن خطای بارگذاری مدل سه‌بعدی `operator.glb` (نبود Error State):**
  - در `src/components/realisticOperator.ts:376-380` هنگام شکست دانلود یا پارس `/models/operator.glb`، تابع `onError` صرفاً `console.error(...)` ثبت کرده و بلافاصله `onProgress?.(100); onLoaded?.();` را صدا می‌زند! در نتیجه لودر بسته می‌شود و کاربر بدون هیچ پیام خطا یا دکمه تلاش مجدد با **یک صندلی خالی و بی‌سرنشین** در صحنه 3D روبه‌رو می‌شود (نه Error State، نه Empty State معنادار).
- **`مشکل قطعی` — نبود پیام خطا در شکست کپی کلیپ‌بورد:**
  - `src/components/InteractiveLocationCard.tsx:22-32`: اگر `navigator.clipboard.writeText` به دلیل محدودیت دسترسی یا بستر غیرایمن رد شود، بلاک `catch` فقط `setCopied(false)` را اجرا می‌کند و هیچ بازخورد متنی/جایگزینی به کاربر نمی‌دهد.
- **Error State تصاویر (`ResilientImage`):** `src/components/ResilientImage.tsx:45-77` دارای Fallback بصری SVG و متنی در زمان خطای تصویر است (نکته مثبت)، اما حالت Loading پیش از آماده شدن تصویر صرفاً یک کادر خاکستری خالی (`bg-dawn-200/70`) بدون برچسب `aria-busy` است.
- **Success State:** در `HomePage.tsx:292-301` و `AboutPage.tsx:273-282` با `role="status"` نمایش داده می‌شود، اما بدون دکمه بازگشت برای ارسال پیام یا ایمیل جدید، و بدون ارسال واقعی داده.

#### ۰.۶. مدیریت خطاهای Runtime و خطاهای Console
- **`مشکل قطعی` — نبود کامل React `ErrorBoundary` در ریشه و اطراف صحنه 3D Lazy:**
  - در کل پروژه (`src/main.tsx` و `src/App.tsx` و `src/pages/HomePage.tsx:164-184`) هیچ `ErrorBoundary` وجود ندارد. اگر بارگذاری Chunk تنبل `EyeTrackerScene` به دلیل قطع شبکه شکست بخورد یا Three.js در زمان ایجاد شیدر/بافت خطای غیرمنتظره پرتاب کند، کل برنامه React سقوط کرده و صفحه سفید نمایش داده می‌شود.
- **بررسی لاگ‌های Console:** در کل سورس‌کد `src/` تنها یک مورد `console.error('Failed to load /models/operator.glb:', err)` (`realisticOperator.ts:377`) وجود دارد و هیچ `console.log`/`console.warn` رهاشده‌ای دیده نشد.

#### ۰.۷. مسیریابی، لینک‌های خراب، مسیرهای نامعتبر و صفحات 404
- **`مشکل قطعی` — نبود صفحه 404 و بلعیدن خاموش مسیرهای نامعتبر:**
  - `src/App.tsx:16-23`: تابع `getInitialPage()` فقط `#home`، `#product` و `#about` را می‌پذیرد و هر Hash نامعتبر دیگری (مثلاً `/#pricing`، `/#contact` یا `/anything`) را بدون هشدار، تغییر Hash یا نمایش صفحه 404 به `'home'` برمی‌گرداند. همچنین لینک‌های مسیر واقعی بدون `#` (مثل `/product` یا `/about`) مستقیماً صفحه `'home'` را رندر می‌کنند چون `window.location.pathname` اصلاً خوانده نمی‌شود.
- **`مشکل قطعی` — استفاده از `<button>` به جای `<a href>` در ناوبری صفحات:**
  - `src/components/Header.tsx:97-125,231-250` و `src/components/Footer.tsx:37-57` تمام لینک‌های ناوبری بین صفحات را با `<button type="button">` پیاده کرده‌اند؛ این کار کپی آدرس صفحه، باز کردن در تب جدید (`Ctrl+Click` / راست‌کلیک) و خزش لینک‌ها را از بین می‌برد.
- **لینک‌های خراب:** تمام مسیرهای داخلی تصویر در کامپوننت‌های فعال در بررسی فایل‌های `public/` و `src/assets/images/` وجود داشتند؛ اما `HardwareLoupeShowcase.tsx` تصاویر `PHOTO_FRONT`, `PHOTO_EYE`, `PHOTO_PCCR` را تعریف کرده ولی استفاده نمی‌کند، و ۲ لینک خارجی گوگل مپس (`InteractiveLocationCard.tsx:85,170`) و `mailto:`/`tel:` (`AboutPage.tsx:233,245`) از نظر نحوی سالم هستند.

#### ۰.۸. مدیریت Session، Token و اطلاعات حساس در سمت کاربر
- **`تایید‌شده / بدون یافته حساس`:** هیچ احراز هویت، توکن JWT/OAuth، کوکی (`document.cookie`)، `localStorage` یا `sessionStorage` و کلید API در کد سمت کلاینت وجود ندارد.
- **`ریسک بالقوه` — از دست رفتن زبان انتخاب‌شده و وضعیت کاربر با Refresh صفحه:** به دلیل ذخیره نشدن زبان (`language` در `App.tsx:26`) در URL یا `localStorage`، با رفرش صفحه یا اشتراک‌گذاری لینک از صفحه هلندی (`nl`)، سایت دوباره به زبان انگلیسی (`en`) برمی‌گردد.

#### ۰.۹. ارتباط با API، Timeout، Retry و مدیریت پاسخ‌های ناموفق
- **API سرور:** وجود ندارد (کل داده‌ها استاتیک در `translations.ts` هستند).
- **`مشکل قطعی` — نبود Timeout و Retry در دریافت دارایی سنگین `operator.glb` و تصاویر پس‌زمینه:**
  - `src/components/realisticOperator.ts:213-381`: `GLTFLoader` هیچ `AbortController`/Timeout یا مکانیزم Retry ندارد و در خطا بی‌صدا شکست را می‌پوشاند.
  - `src/utils/assetPreloader.ts:90-92`: `fetch('/models/operator.glb', { cache: 'force-cache' })` فاقد `AbortSignal.timeout` است و در صورت شکست هیچ تلاشی نمی‌کند (صرفاً نادیده گرفته می‌شود).
  - `src/components/eyeTrackerTextures.ts:1278-1315` (بارگذاری `nature_alpine_forest...jpg` و `nature_green_waterfall...jpg` برای مانیتورها): بدون خطای قابل مشاهده؛ در صورت خطا مانیتور با رنگ پس‌زمینه خالی نقاشی می‌شود.

#### ۰.۱۰. جلوگیری از درخواست‌های تکراری و Race Condition
- **`نکته مثبت` — جلوگیری از دانلود تکراری تصاویر:**
  - `src/utils/assetPreloader.ts:4-5,36-71` از `decodedImageCache` (`Set`) و `inFlightPreloads` (`Map<string, Promise<void>>`) استفاده می‌کند تا برای یک `src` واحد بیش از یک بار `Image()` ساخته نشود.
- **`ریسک بالقوه` — دانلود هم‌زمان `operator.glb` از دو مسیر و Race Condition تایمرها:**
  - هنگامی که کاربر مستقیماً وارد `#home` می‌شود، `App.tsx:39` از طریق `warmSiteAssetsInBackground()` یک درخواست `fetch('/models/operator.glb', { cache: 'force-cache' })` می‌زند (`assetPreloader.ts:90`) و تقریباً هم‌زمان `HomePage` کامپوننت `EyeTrackerScene` را مانت می‌کند که `GLTFLoader` نیز `/models/operator.glb` را درخواست می‌دهد (`realisticOperator.ts:214`). اگر کش HTTP مرورگر قبل از کامل شدن دانلود اول آماده نباشد، فایل `4.6 MB` ممکن است **دو بار به‌طور موازی دانلود شود**.
  - تایمرهای hover در `EngineeringAccordion.tsx:43` و `TeamScrollGallery.tsx:69` به‌درستی هنگام unmount پاک می‌شوند (`cancelHoverIntent`)، اما در `InteractiveLocationCard.tsx:28` تایمر پاک نمی‌شود و امکان ایجاد Race Condition دارد.

#### ۰.۱۱. کیفیت TypeScript و سیستم Type Checking
- **`وضعیت بررسی`:** اجرای `npm run lint` (`tsc --noEmit`) با کد خروج `0` بدون خطای کامپایل تکمیل شد و در کل `src/` هیچ استفاده از `any`، `as any`، `@ts-ignore` یا `@ts-expect-error` مشاهده نشد (مثبت).
- **`مشکل قطعی` — تنظیمات سست `tsconfig.json`:** نبود `"strict": true`، `"noUncheckedIndexedAccess": true`، `"noUnusedLocals": true` و `"noUnusedParameters": true` باعث شده ایمپورت‌ها و متغیرهای بلااستفاده (`ProductReleaseDossierCard.tsx:2-3,32-37` و `HardwareLoupeShowcase.tsx:29-30,34-37`) بدون هیچ خطا یا هشداری باقی بمانند.
- **`ریسک بالقوه`:** نسخه `"typescript": "^7.0.2"` در `package.json:35` همراه با `allowJs: true` استفاده شده است؛ همچنین چند غیرقطعی‌بودن آرایه‌ای بدون گارد strict وجود دارد (مثل دسترسی اندیس مستقیم در `ProductPage.tsx:123` یا `KinematicsExplorer.tsx`).

#### ۰.۱۲. استفاده صحیح از HTML Semantic و ساختار DOM
- **`نقاط مثبت`:** استفاده صحیح از `<header>`، `<nav aria-label=...>`، `<main>`، `<footer>`، `<section>`، لیست تعاریف `<dl>/<dt>/<dd>` در `AboutPage.tsx:216-261` و `<form>`/`<label>` در فرم‌های موجود.
- **`مشکل قطعی` — سلسله‌مراتب معیوب سرفصل‌ها (Heading Hierarchy):**
  - در `src/pages/HomePage.tsx`: پس از `<h1>` (`خط 109`)، کارت‌های سه ستون مستقیماً `<h2>` دارند (`خط 201`) بدون یک عنوان بخش والد، سپس کامپوننت `OpticalAsciiTiles` (`خط 215` -> `OpticalAsciiTiles.tsx:262`) یک `<h3>` رندر می‌کند که از نظر ساختاری به بخش `walkthrough` بعدی ربطی ندارد و زیرمجموعه کارت‌های ستونی قبلی محسوب می‌شود.
  - در `src/pages/ProductPage.tsx`: بخش ۳ (`HardwareLoupeShowcase.tsx:425`) مستقیماً `<h3>` رندر می‌کند بدون آنکه این `<section>` (`ProductPage.tsx:165-171`) دارای `<h2>` باشد (پرش یا اشتراک والد با بخش ۲).
- **`مشکل قطعی` — نقض قوانین تعاملی HTML و ARIA:**
  - دکمه‌های `<button>` داخل `<div role="button">` در `EngineeringAccordion.tsx:64-163` (و `KinematicsExplorer.tsx:1576-1655`).
  - کارت‌های `<div role="button">` فاقد هندلر `Enter`/`Space` در `TeamScrollGallery.tsx:163-196`.
  - کنترل فقط-موس `<div role="region" onClick={...}>` در `HeroInteractiveEye.tsx:237-242` و گیمبال فقط-اشاره‌گر در `ProductDofBento.tsx:183-216`.

#### ۰.۱۳. سازگاری با مرورگرهای رایج
- **`ریسک بالقوه` — وابستگی بحرانی بافت‌های 3D به `CanvasRenderingContext2D.prototype.roundRect`:**
  - فایل `src/components/eyeTrackerTextures.ts` **۱۸ بار** (`خطوط 614, 884, 903, 958, 1028, 1063, 1069, 1150, 1164, 1501, 1534, 1591, 1600, 1608, 1619, 1626, 1725, 1754, 1904`) متد `c.roundRect(...)` را بدون بررسی وجود یا Polyfill صدا می‌زند. این متد در **Firefox نسخه < 112**، **Safari < 15.4** و مرورگرهای قدیمی‌تر پشتیبانی نمی‌شود و در زمان لود `HomePage` باعث پرتاب `TypeError` و سقوط کامل برنامه (به علت نبود `ErrorBoundary`) می‌گردد.
- **`ریسک بالقوه` — استفاده از ویژگی‌های مدرن CSS/HTML بدون Fallback صریح:**
  - `100svh` (`HomePage.tsx:81`, `ProductPage.tsx:48`, `AboutPage.tsx:48`, `EyeTrackerScene.tsx:3356`)، `overflow-x-clip` (`ProductPage.tsx:36`)، `text-wrap: balance` (`src/index.css:46`) و `fetchPriority` (`ResilientImage.tsx:87`)؛ هرچند در مرورگرهای مدرن ۲۰۲۵+ پشتیبانی کامل دارند، روی `iOS Safari < 15.4` ارتفاع `100svh` نامعتبر است و نیاز به Fallback `min-h-screen` دارد.

#### ۰.۱۴. مشکلات احتمالی Hydration، SSR/CSR و Rendering
- **`تایید‌شده (عدم ریسک Hydration)`:** برنامه به‌صورت **CSR خالص** از طریق `ReactDOM.createRoot` (`src/main.tsx:5`) و `vite build` اجرا می‌شود و هیچ رندر سمت سرور (SSR/Next.js) ندارد؛ بنابراین خطای Hydration Mismatch وجود ندارد.
- **`پیشنهاد بهبود` — بهینه‌سازی چرخه رندر اولیه و اسکرول:**
  - در `src/App.tsx:29,101-116` پوشش لودر (`bootVisible = true`) هنگام ورود اولیه روی کل صفحه می‌آید؛ اگر چه تصویر Hero در پشت آن در حال رندر است، اما فیدآوت آن تا `850ms` می‌تواند LCP اندازه‌گیری‌شده توسط ابزارهایی مثل Lighthouse را به تاخیر بیندازد.
  - در `src/pages/HomePage.tsx:52`، `ProductPage.tsx:32` و `AboutPage.tsx:42` فراخوانی `scrollIntoView({ behavior: 'smooth' })` بدون بررسی `prefers-reduced-motion` انجام شده و با قاعده CSS در `src/index.css:126` (`scroll-behavior: auto`) هم‌خوانی ندارد.

#### ۰.۱۵. کیفیت تصاویر، فونت‌ها، آیکون‌ها و Assetها
- **فونت‌ها (`index.html:50-55` و `src/index.css:4-5`):** از فونت‌های گوگل `Plus Jakarta Sans` و `DM Sans` به همراه fallback سیستمی `-apple-system, BlinkMacSystemFont, sans-serif` استفاده شده؛ اما در شبکه کند یا مسدود بودن CDN گوگل، بارگذاری فونت کاملاً وابسته به سرور خارجی است و فونت Self-hosted در پروژه نیست (`پیشنهاد بهبود`).
- **آیکون‌ها:** تمام آیکون‌های UI از `lucide-react` به‌صورت Tree-shaken (`vendor-icons` = `36 KB`) و با `aria-hidden="true"` استفاده شده‌اند که بسیار تمیز و بهینه است.
- **`مشکل قطعی` — ناهماهنگی و بهینه‌نشدن تصاویر:**
  - `ResilientImage.tsx:85` برای کل تصاویر سایت (حتی تصاویر خارج از Viewport مثل کارت‌های تیم و تصاویر استودیو در پایین صفحه About) از `loading="eager"` استفاده کرده است.
  - تصاویر JPG داخل `src/assets/images/` (`nature_green_waterfall...jpg` با `1.4 MB`، `nature_alpine_forest...jpg` با `969 KB`، `camera_above_curved_monitor...jpg` با `603 KB`، `home_camera_monitor_top...jpg` با `553 KB`) بیش‌ازحد سنگین‌اند و در `dist/` هم در `dist/assets/` و هم در `dist/src/assets/images/` تکرار شده‌اند.

#### ۰.۱۶. نبود منابع، فایل‌های بلااستفاده و وابستگی‌های سنگین
- علاوه بر **`~17+ MB` فایل‌های بلااستفاده** در `public/assets/aistudio/` و `public/models/` (که در بخش ۱.۴ و ۳.۱ فهرست شدند):
  - ۳ ماژول کلان بلااستفاده (`KinematicsExplorer.tsx`, `kinematicsSceneHelpers.ts`, `productSceneModels.ts` با ۲٬۴۹۰ خط).
  - متغیر `image_2119c23d.webp` که در `assetPreloader.ts:23` پیش‌لود می‌شود ولی هیچ جا نمایش داده نمی‌شود.
  - ۵ وابستگی سرور/AI بلااستفاده در `package.json`.
  - دو `preload` اشتباه در `index.html:18-24,38-43` که فایل‌های غیرمصرفی `hero_home_wavelo_clean.webp` و `hero_product_precision.webp` را دانلود می‌کنند.

#### ۰.۱۷. استانداردهای کدنویسی و الگوهای ضدالگو (Anti-Patterns)
- **`مشکل قطعی` / ضدالگوهای شناسایی‌شده در سورس‌کد:**
  1. **Magic Numbers و منطق مختلط:** اعداد خام مختصات، تایمینگ مکالمه و ماتریس‌ها بدون ثابت‌های معنادار در `EyeTrackerScene.tsx` و `eyeTrackerTextures.ts`؛ و منطق CSS inline برای عرض/موقعیت/گرادیان در **`21` نقطه** از کامپوننت‌ها (`ProductDofBento.tsx`, `TeamScrollGallery.tsx`, `ProductReleaseDossierCard.tsx`, `SpotlightCard.tsx`, `EyeTrackingLoader.tsx`, `ProductPage.tsx`).
  2. **متون هاردکدشده خارج از لایه i18n:** برچسب‌های انگلیسی داخل JSX در `HomePage.tsx:140`، `ProductPage.tsx:141`، `AboutPage.tsx:87`، `OpticalAsciiTiles.tsx:273,279-281`، `InteractiveLocationCard.tsx:54,67,158`، `ProductDofBento.tsx:144,154` و `ProductSpecMatrix.tsx:215,233`.
  3. **استفاده از اندیس آرایه (`idx`) به عنوان React `key`:** در `src/pages/AboutPage.tsx:121`، `src/components/HeroInteractiveEye.tsx:455` و `src/components/KinematicMarquee.tsx:12`.
  4. **رندر کردن State خطا یا فرم با داده‌های غیرواقعی (Mock Success):** تایید موفق ثبت‌نام/ارسال پیام بدون ذخیره یا ارسال واقعی در `HomePage` و `AboutPage`.
  5. **کپی‌کردن دست‌نخورده `src/assets` در بیلد (`vite.config.ts:16-29`)** به جای اصلاح ایمپورت‌های ES، که هم تکرار فایل و هم نقض کش مرورگر ایجاد می‌کند.

---

### ۱. معماری نرم‌افزار، عملکرد محصول و QA

#### ۱.۱. حذف کامل تصویر، ذره‌بین و انتخابگر زاویه در بازرس سخت‌افزار (`مشکل قطعی`)
- **محل:** `src/components/HardwareLoupeShowcase.tsx:28-37` و `400-455`؛ فراخوانی‌شده در `src/pages/ProductPage.tsx:166-170`.
- **شواهد:**
  - `ProductPage.tsx:167-168` پراپ‌های `imageSrc={PRODUCT_DETAIL_IMAGE}` و `imageAlt={copy.heroImageAlt}` را به `HardwareLoupeShowcase` پاس می‌دهد.
  - در `HardwareLoupeShowcase.tsx:34-37` و `39-393` چهار عکس واقعی سخت‌افزار (`PHOTO_SIDE`, `PHOTO_FRONT`, `PHOTO_EYE`, `PHOTO_PCCR`) و آرایه‌های دوزبانه `STAGES_EN` و `STAGES_NL` با مختصات دقیق پین‌ها (`xPct`, `yPct`) تعریف شده‌اند.
  - اما در بدنه کامپوننت (`400-455`)، پراپ‌های `imageSrc` و `imageAlt` اصلاً Destructure و مصرف نمی‌شوند، `activeStage = stages[0]` ثابت قفل شده (`خط 405`)، هیچ تب انتخاب مرحله‌ای وجود ندارد، و هیچ تگ `<img>`، پین موقعیت‌یاب یا لنز بزرگ‌نمایی (Loupe) رندر نمی‌شود! کاربر در صفحه محصول صرفاً یک نوار متنی و ۴ دکمه `LENS` / `RAIL` / `BELT` / `SCREEN` می‌بیند.
- **ریشه و پیامد:** احتمالاً در یک بازطراحی ناتمام، بخش بصری کامپوننت حذف شده ولی داده‌های `STAGES_EN/NL` و فراخوانی `ProductPage` باقی مانده‌اند. این موضوع بخش اصلی نمایش سخت‌افزار در صفحه محصول را از کار انداخته است.

#### ۱.۲. حذف تگ `<form>` در کارت دریافت مستندات مهندسی و SDK (`مشکل قطعی`)
- **محل:** `src/components/ProductReleaseDossierCard.tsx:5-47` و `83-112`؛ فراخوانی‌شده در `src/pages/ProductPage.tsx:184-193`.
- **شواهد:**
  - `ProductPage.tsx:185-190` پراپ‌های فرم (`notifyPlaceholder`, `notifySubmit`, `notifyError`, `notifySuccess`) و تیتر `"Request early-access hardware specifications"` را ارسال می‌کند.
  - کامپوننت `ProductReleaseDossierCard` ایمپورت‌های `ArrowRight`، `CheckCircle2`، `PrecisionButton` (`خطوط 2-3`) و stateهای `email`، `error`، `submitted` و تابع `handleSubmit` (`خطوط 32-47`) را تعریف کرده است، ولی در JSX (`خط 84`) ستون عنوان را `lg:col-span-12` گرفته و هیچ تگ `<form>`، `<input>` یا دکمه ارسالی رندر نمی‌کند.
- **پیامد:** کاربر به دعوت‌به‌اقدام «درخواست دسترسی زودهنگام» می‌رسد اما عملاً هیچ فیلدی برای ثبت ایمیل وجود ندارد و بخشی از کد داخل فایل بلااستفاده مانده است.

#### ۱.۳. فرم‌های خبرنامه و تماس ساختگی با از دست رفتن خاموش داده کاربر (`مشکل قطعی`)
- **محل:** `src/pages/HomePage.tsx:65-76` و `291-333`؛ `src/pages/AboutPage.tsx:27-39` و `272-359`.
- **شواهد:** هر دو فرم پس از اعتبارسنجی Regex ایمیل، صرفاً `setSubmitted(true)` / `setSent(true)` را اجرا کرده و مقدار ورودی‌ها را خالی (`setEmail('')`, `setName('')`, `setMessage('')`) می‌کنند بدون ارسال به بک‌اند، سرویس فرم (مثل Formspree/Webhook)، یا حتی باز کردن کلاینت ایمیل (`mailto:`). با این حال پیام `notifySuccess` و `successMessage` به کاربر وعده «ارسال یک ایمیل اطلاع‌رسانی در زمان عرضه» یا «پاسخ تیم استودیو ظرف دو روز کاری» می‌دهد.
- **پیامد:** فریب ناخواسته کاربر (Silent Data Loss) و از دست رفتن ۱۰۰٪ سرنخ‌های تجاری.

#### ۱.۴. انباشت سنگین کد مرده (Dead Code) و فایل‌های رهاشده (`مشکل قطعی`)
- **محل و شواهد:** با جست‌وجوی کل ایمپورت‌ها در `src/` مشخص شد:
  - `src/components/KinematicsExplorer.tsx` (**۱٬۶۸۲ خط**)، `src/components/kinematicsSceneHelpers.ts` (**۳۷۵ خط**) و `src/components/productSceneModels.ts` (**۴۳۳ خط**) جمعاً **۲٬۴۹۰ خط** کد تایپ‌اسکریپت و Three.js هستند که در هیچ صفحه یا کامپوننتی (`HomePage`, `ProductPage`, `AboutPage`, `App`) ایمپورت نشده‌اند.
  - به تبع آن، بخش کلیدی `simulator*` و `breakdownStages` در `src/i18n/translations.ts` (انگلیسی و هلندی)، و فایل‌های سه‌بعدی `public/models/eye_anatomy.glb` (`3.8 MB`) و `public/models/camera_pod/*` (`~1.7 MB`) عملاً بدون مصرف هستند.
  - علاوه بر این در `public/assets/aistudio/` تصاویر تکراری و بلااستفاده (`image_5e7f0dc8.png` `2.1M`, `Nexora_Executive_Tech_Workspace_59cf17f0.png` `2.1M`, `image_fc239d87.png` `1.7M`, `image_bc0b9034.png` `1.6M`, `image_10b8988b.png` `1.4M`, `image_af4ba1b6.png` `519K`, `photo_2026-12-04_00-35-58_4768a1ce.jpg` `187K`, `image_2119c23d.png` `101K`, `image_ffdb5d2d.png` `88K`, `image_fadf9475.png` `80K`, `1_076b085e.png` `46K`, `1_cd02d562.png` `33K`, `images__93__bae0b21d.jpeg` `25K`) و ویدیوی `Eye_Tracking_System_Commercial_Video_80dc45e4.mp4` (`3.3M`) بدون حتی یک ارجاع در کد باقی مانده‌اند. حتی `image_2119c23d.webp` فقط در `src/utils/assetPreloader.ts:23` پیش‌لود می‌شود ولی هیچ‌جا نمایش داده نمی‌شود!
- **پیامد:** افزایش شدید زمان نگهداری کد، ابهام برای توسعه‌دهندگان، و تحمیل مگابایت‌ها فایل اضافی به بسته نهایی انتشار.

#### ۱.۵. عدم فعال بودن Strict Type Checking در TypeScript (`ریسک بالقوه`)
- **محل:** `tsconfig.json:1-28`.
- **شواهد:** گزینه‌های `"strict": true`، `"noUnusedLocals": true` و `"noUnusedParameters": true` تنظیم نشده‌اند؛ به همین دلیل ایمپورت‌های بلااستفاده در `ProductReleaseDossierCard.tsx:2-3` و پراپ‌های مصرف‌نشده در `HardwareLoupeShowcase.tsx:29-30` بدون اخطار `tsc --noEmit` عبور کرده‌اند. همچنین نسخه تایپ‌اسکریپت پروژه `^7.0.2` است (`package.json:35`).

#### ۱.۶. استفاده از `window.history.pushState` بدون همگام‌سازی کامل رویداد `popstate` (`ریسک بالقوه`)
- **محل:** `src/App.tsx:81-95`.
- **شواهد:** ناوبری در خط ۹۲ با `window.history.pushState(null, '', '#' + nextPage)` انجام می‌شود اما شنونده رویداد روی `hashchange` بسته شده است (`خط 85`). در برخی مرورگرها هنگام تغییر URL با `pushState` و سپس زدن دکمه Back/Forward مرورگر، اگر وضعیت state یا اسکرول مدیریت نشود تجربه بازگشت به موقعیت قبلی یکنواخت نیست (هرچند مرورگر مدرن هنگام عبور بین hashها `hashchange` را هم تریگر می‌کند).

---

### ۲. امنیت (Security & Threat Model)

#### ۲.۱. عدم وجود بک‌اند، دیتابیس و احراز هویت در پروژه فعلی (ملاحظه معماری)
با توجه به اینکه برنامه کاملاً استاتیک و سمت کلاینت است و هیچ کلید API، سشن، دیتابیس یا پرداخت آنلاین در آن پیاده‌سازی نشده است، سطح حمله (Attack Surface) محدود به موارد سمت کلاینت، زنجیره تامین پکیج‌ها (Supply Chain) و پیکربندی سرور میزبان است.

#### ۲.۲. نتیجه اسکن تزریق کد، XSS، اسرار و لینک‌های خروجی
- **XSS / DOM Injection:** با جست‌وجوی سراسر `src/` و `index.html` هیچ موردی از `dangerouslySetInnerHTML`، `innerHTML`، `outerHTML`، `eval()` یا `new Function()` یافت نشد؛ تمام متون از طریق رندر استاندارد JSX ری‌اکت ایمن می‌شوند. (`مشکل قطعی امنیتی در این بخش یافت نشد`).
- **افشای کلیدها و اسرار (Secrets):** در کد `src/` و `.env.example` هیچ توکن یا کلید API واقعی (مانند `AIza...`, `sk-...`, `ghp_...`) وجود ندارد.
- **لینک‌های خروجی (`target="_blank"`):** دو لینک نقشه گوگل در `src/components/InteractiveLocationCard.tsx:86-87` و `171-172` به‌درستی دارای `rel="noopener noreferrer"` هستند که از حمله Tabnabbing جلوگیری می‌کند.
- **اسکن آسیب‌پذیری وابستگی‌ها (Supply Chain):** اجرای خواندنی `bun audit` در محیط ممیزی برای `bun.lock` (`269` پکیج از جمله `three@0.187.0`) نتیجه `No vulnerabilities found` گزارش کرد. دستور `npm audit` به‌دلیل نبود `package-lock.json` با خطای `ENOLOCK` متوقف شد.

#### ۲.۳. نبود پیکربندی هدرهای امنیتی HTTP (CSP و غیره) در خروجی استاتیک (`ریسک بالقوه`)
- **محل:** خروجی `dist/` و پاسخ سرور توسعه (`curl -sS -I http://127.0.0.1:3000/`).
- **شواهد:** پاسخ فعلی تنها شامل هدرهای پایه Vite (`Vary: Origin`, `Content-Type: text/html`, `Cache-Control: no-cache`, `Etag`) است و هیچ فایل پیکربندی میزبان استاتیک (مانند `vercel.json`, `netlify.toml`, `_headers` یا نمونه Nginx) برای اعمال `Content-Security-Policy`، `X-Content-Type-Options: nosniff`، `Referrer-Policy`، `Permissions-Policy` و `X-Frame-Options` در مخزن وجود ندارد.
- **توصیه (`پیشنهاد بهبود`):** هنگام استقرار روی CDN/وب‌سرور، CSP صریح با اجازه `fonts.googleapis.com`، `fonts.gstatic.com`، `blob:`/`data:` برای بافت‌های Three.js و `wasm-unsafe-eval` (در صورت نیاز DRACO/WebGL) تنظیم شود.

#### ۲.۴. نبود محدودیت نرخ/محافظت ضد ربات برای زمان اتصال فرم‌های آینده (`ریسک بالقوه`)
- **محل:** `src/pages/HomePage.tsx:65-76`، `src/pages/AboutPage.tsx:27-39`، `src/components/ProductReleaseDossierCard.tsx:37-47`.
- **توضیح:** در صورت اتصال فرم‌ها به یک Endpoint واقعی در آینده، اعتبارسنجی فعلی فقط در کلاینت با Regex ساده انجام می‌شود؛ نبود Honeypot/Rate Limiting/Server Validation می‌تواند باعث سوءاستفاده Spam شود. همچنین در `AboutPage.tsx:233,245` و `Footer.tsx:74` ایمیل `waveiot.tech@gmail.com` و شماره تماس بدون محافظت نمایش داده شده‌اند (گرچه به‌عنوان اطلاعات تماس رسمی ثبت شرکت هلندی عمداً عمومی هستند).

#### ۲.۵. ریسک تخصیص منابع GPU در رندرینگ مداوم WebGL (`ریسک بالقوه`)
- **محل:** `src/components/EyeTrackerScene.tsx:383-395` و `3101-3108`؛ `src/components/eyeTrackerTextures.ts:1777-1823`.
- **شواهد:** رندرر WebGL بدون بررسی صریح سقف حافظه یا توقف هنگام مخفی بودن برگه مرورگر (`document.hidden`) در هر فریم اجرا می‌شود و در دستگاه‌های ضعیف‌تر، اگرچه fallback تشخیص Software GL (`isSoftwareGl`) و رویداد `webglcontextlost` پیاده‌سازی شده‌اند، نبود `IntersectionObserver` برای توقف رندر هنگام اسکرول خارج از دید می‌تواند باعث مصرف بالای باتری و داغ شدن GPU در موبایل شود.

---

### ۳. کارایی، باندلینگ و بهینه‌سازی دارایی‌ها (Performance)

#### ۳.۱. خروجی تولید بسیار سنگین (`34 MB`) ناشی از فایل‌های بلااستفاده و تکرار دارایی‌ها (`مشکل قطعی`)
- **شواهد از `dist/`:**
  - کل حجم `dist/` برابر **`34 MB`** است:
    - `dist/assets/aistudio/`: **`14 MB`** (شامل PNGهای غیرفشرده ۱.۴ تا ۲.۱ مگابایتی در کنار نسخه‌های WebP همان تصاویر، و ویدیوی `3.3 MB` بدون استفاده).
    - `dist/models/`: **`~10 MB`** (`operator.glb` `4.6 MB` که واقعی استفاده می‌شود + `eye_anatomy.glb` `3.8 MB` و `camera_pod/` `1.7 MB` که فقط در کد مرده هستند).
    - `dist/src/assets/images/`: **`4.1 MB`** که به‌دلیل پلاگین `copy-unbundled-src-assets` در `vite.config.ts:16-29` عیناً به `dist/src/assets/images/` کپی می‌شود؛ در حالی که ۴ تصویر سنگین JPG از همین پوشه (`home_camera_monitor_top...jpg` `553K`، `camera_above_curved_monitor...jpg` `603K`، `nature_alpine_forest...jpg` `969K`، `nature_green_waterfall...jpg` `1.4M`) هم‌زمان توسط Vite در `dist/assets/*-<hash>.jpg` هم باندل شده‌اند (**تکرار کامل ۳.۵ مگابایت**).
  - باندل‌های جاوااسکریپت (`dist/assets/`):
    - `vendor-three-*.js`: **`1.6 MB`**
    - `index-*.js`: **`765 KB`** (شامل ۱٬۱۴۵ خط `translations.ts` و کامپوننت‌های همه صفحات بدون Lazy Split برای صفحات `ProductPage` و `AboutPage`)
    - `vendor-motion-*.js`: **`327 KB`**
    - `EyeTrackerScene-*.js`: **`165 KB`** (به صورت Lazy Split جدا شده که نکته مثبتی است)
    - `vendor-icons-*.js`: **`36 KB`**
    - `index-*.css`: **`88 KB`**
- **ریشه و پیامد:** ترکیب تصاویر JPG/PNG بهینه‌نشده (مثلاً `nature_green_waterfall_1797083578953.jpg` با حجم `1.4 MB` فقط برای نقاشی داخل بوم `800x440` مانیتور 3D!) و الگوی دوگانه آدرس‌دهی رشته‌ای (`/src/assets/images/*.webp`) در کنار `import` ماژولی، هم حجم استقرار را ۳ برابر کرده و هم کش طولانی‌مدت (Cache Busting با Hash) برای فایل‌های کپی‌شده از `src/assets` از بین رفته است.

#### ۳.۲. ناهمخوانی لینک‌های `<link rel="preload">` در `index.html` با تصاویر واقعی Hero (`مشکل قطعی`)
- **محل:** `index.html:18-49` در مقایسه با `src/pages/HomePage.tsx:17,32` و `src/pages/ProductPage.tsx:10,19`.
- **شواهد:**
  - `index.html:18-24` فایل `/src/assets/images/hero_home_wavelo_clean.webp` را با `fetchpriority="high"` پیش‌بارگذاری می‌کند، ولی `HomePage.tsx:17,32` تصویر `home_camera_monitor_top_1797095975580.jpg` (`553 KB`) را نمایش می‌دهد!
  - `index.html:38-43` فایل `/src/assets/images/hero_product_precision.webp` را پیش‌لود می‌کند، در حالی که `ProductPage.tsx:10,19` تصویر `camera_above_curved_monitor_1797095705748.jpg` (`603 KB`) را نمایش می‌دهد!
- **پیامد:** مرورگر در همان لحظه نخست دو تصویر WebP را با اولویت بالا دانلود می‌کند که اصلاً در صفحه دیده نمی‌شوند (و هشدار کنسول مرورگر برای unused preload ایجاد می‌کند) و هم‌زمان تصویر واقعی LCP Hero بدون preload با حجم بالا دانلود می‌شود.

#### ۳.۳. پیش‌بارگذاری تهاجمی بیش از ۱۵ مگابایت دارایی در لحظه بوت (`ریسک بالقوه`)
- **محل:** `src/App.tsx:39` و `src/utils/assetPreloader.ts:10-34,75-95`.
- **شواهد:** تابع `warmSiteAssetsInBackground()` بلافاصله پس از مانت `App` تمام تصاویر صفحات Product و About و فایل `4.6 MB` مدل `/models/operator.glb` را هم‌زمان در پس‌زمینه `fetch` و `Image.decode()` می‌کند؛ حتی اگر کاربر روی موبایل با اینترنت محدود باشد یا هیچ‌وقت به صفحه `About` نرود (و حتی شامل `image_2119c23d.webp` است که هیچ جا نمایش داده نمی‌شود). همچنین در حالت `AboutPage` یا `ProductPage` هم قبل از ورود به صفحه اصلی `operator.glb` دانلود می‌شود.

#### ۳.۴. حلقه `requestAnimationFrame` بدون وقفه و ترسیم مکرر ۳ بافت `CanvasTexture` (`ریسک بالقوه`)
- **محل:** `src/components/EyeTrackerScene.tsx:2878-3108`؛ `src/components/eyeTrackerTextures.ts:1777-1823`.
- **شواهد:** حلقه رندر `tick()` حتی زمانی که صحنه سه‌بعدی با اسکرول از صفحه خارج می‌شود یا کاربر دکمه `Pause` را می‌زند متوقف نمی‌شود (`requestAnimationFrame(tick)` همواره فراخوانی می‌شود تا کاربر بتواند با OrbitControls بچرخاند). همچنین به دلیل عدم استفاده از `IntersectionObserver`، پس از اسکرول به بخش‌های پایینی صفحه اصلی، کارت گرافیک همچنان صحنه سه‌بعدی و آپلود بافت‌ها به GPU را ادامه می‌دهد.

#### ۳.۵. پیشنهاد بهبود باندل و فشرده‌سازی مدل‌ها (`پیشنهاد بهبود`)
- فعال‌سازی فشرده‌سازی Mesh/Draco روی `operator.glb` (`4.6 MB` -> معمولاً زیر `1.2 MB`)، تبدیل JPGهای `nature_*.jpg` (`2.3 MB`) و Heroها (`1.15 MB`) به WebP کم‌حجم متناسب با ابعاد نمایش، و Lazy-load کردن صفحات `ProductPage` و `AboutPage` برای سبک‌تر شدن `index-*.js`.

---

### ۴. رابط کاربری، تجربه کاربری (UI/UX)، دوزبانه‌سازی و آمادگی تجاری

#### ۴.۱. ناهماهنگی شدید نام برند، محصولات و رنگ‌ها در متن و متادیتا (`مشکل قطعی`)
- **شواهد:**
  1. `metadata.json:2`: `"name": "Helder — Product Launch"` (نام قدیمی باقی‌مانده از پروژه پایه).
  2. `src/i18n/translations.ts`: استفاده هم‌زمان و بدون قاعده از `WaveloT.tech` (`خط 198, 393, 405, 599`)، `Waveiot.tech B.V.` (`خط 554, 644, 659` — حرف `i` به جای `l`)، و `WAVELO` (`خط 270, 421, 477`).
  3. تناقض رنگ محصول در صفحه Product: در خط `405` (`translations.ts`) محصول با نام «واگن آبی موجی (Wave Blue camera carriage)» معرفی می‌شود، اما چند خط پایین‌تر در `breakdownStages` (`خط 421` و نسخه هلندی `خط 903`) از «واگن نارنجی سیگنال (Signal Orange WAVELO carriage)» یاد شده است.

#### ۴.۲. رشته‌های انگلیسی ترجمه‌نشده در رابط کاربری هلندی (`nl`) (`مشکل قطعی`)
- **شواهد دقیق در کد:**
  - `src/pages/HomePage.tsx:140`: `aria-label="Scroll to 3D viewport"` (ثابت انگلیسی).
  - `src/pages/ProductPage.tsx:141`: `aria-label="Scroll to hardware architecture"` (ثابت انگلیسی).
  - `src/pages/AboutPage.tsx:87`: `aria-label="Scroll to studio profile"` (ثابت انگلیسی).
  - `src/components/OpticalAsciiTiles.tsx:273,279-281`: `aria-label="Optical grid modes"` و دکمه‌های `'Reticle Field'`، `'Iris Matrix'`، `'Beam Vectors'` بدون ترجمه هلندی.
  - `src/components/InteractiveLocationCard.tsx:54,67,158`: `'Studio Map'`، `'HQ Building'` و `'Copied Tilburg address'` بدون ترجمه هلندی.
  - `src/components/ProductDofBento.tsx:144,154`: برچسب `'X-AXIS'` و `aria-label="Test DOF-1 lateral carriage slider"` بدون ترجمه هلندی.
  - `src/components/ProductSpecMatrix.tsx:215,233`: `'SPEC 0...'` و `'CNC Anodized'` بدون ترجمه هلندی.

#### ۴.۳. تجربه کاربری موبایل و خوانایی در صحنه 3D (`پیشنهاد بهبود`)
- در `EyeTrackerScene.tsx:3363-3418` محافظ اسکرول تک‌انگشتی (`Double-tap to interact` + دکمه خروج) برای جلوگیری از گیر افتادن اسکرول موبایل روی بوم 3D بسیار هوشمندانه و حرفه‌ای پیاده شده است. با این حال در حالت باز کردن پنل تنظیمات (`controlsCollapsed === false`) تعداد دکمه‌ها زیاد است (بیش از ۲۵ دکمه برای دوربین، حالت حرکت، سبک نشانگر، رنگ بدنه، پس‌زمینه و فید هر ۳ مانیتور) که در موبایل اسکرول عمودی بلندی ایجاد می‌کند.

#### ۴.۴. آمادگی تجاری، حقوقی و اعتماد کاربر در اتحادیه اروپا/هلند (`پیشنهاد بهبود`)
- شرکت ثبت‌شده در هلند است (`Waveiot.tech B.V.`, `KvK: 82284148`, `BTW: 862410897B01` در `AboutPage.tsx:257`)، اما:
  - هیچ لینک یا صفحه‌ای برای **سیاست حفظ حریم خصوصی (Privacy Policy / AVG-GDPR)** یا **شرایط استفاده (Terms)** در `Footer.tsx` یا کنار فرم‌های دریافت ایمیل وجود ندارد.
  - آدرس ایمیل تماس رسمی یک ایمیل عمومی رایگان است (`waveiot.tech@gmail.com` در `AboutPage.tsx:233` و `Footer.tsx:74`) که در مقایسه با دامنه برند (`@wavelot.tech` یا `@waveiot.tech`) برای محصول B2B/مهندسی اعتبار کمتری القا می‌کند؛ همچنین در `Footer.tsx:74` این ایمیل به‌صورت متن ساده نوشته شده و قابل کلیک (`mailto:`) نیست.

---

### ۵. دسترس‌پذیری (Accessibility / WCAG 2.1)

#### ۵.۱. کنترل‌های تعاملی تودرتو (Nested Interactive Controls) (`مشکل قطعی`)
- **محل:**
  - `src/components/EngineeringAccordion.tsx:64-78` و `151-160`: یک `<div role="button" tabIndex={0}>` کل پنل را در بر گرفته و داخل آن دکمه `<PrecisionButton>` (`<button>`) قرار داده است!
  - `src/components/KinematicsExplorer.tsx:1576-1591` و `1649`: الگوی مشابه `<button>` داخل `<div role="button">` (در کامپوننت کد مرده).
  - `src/components/TeamScrollGallery.tsx:163-196`: استفاده از `<div role="button">` فاقد کنترل `onKeyDown` اختصاصی برای `Enter`/`Space` روی خود کارت (فقط `ArrowLeft`/`ArrowRight` روی کانتینر والد تعریف شده و زدن `Enter` یا `Space` روی کارت فوکوس‌شده، برخلاف قرارداد `role="button"`، هیچ واکنشی ندارد!).
- **پیامد:** نقض مستقیم WCAG 4.1.2 (Name, Role, Value) و HTML Living Standard؛ صفحه‌خوان‌ها (Screen Readers) در تشخیص و فعال‌سازی دکمه داخلی دچار تداخل می‌شوند.

#### ۵.۲. ویجت تعاملی گیمبال بدون دسترسی صفحه‌کلید (`مشکل قطعی`)
- **محل:** `src/components/ProductDofBento.tsx:183-216`.
- **شواهد:** ناحیه تعاملی «Aim Gimbal Axis» فقط رویدادهای `onPointerDown` و `onPointerMove` دارد و فاقد `tabIndex={0}`، `role` مناسب (مثلاً اسلایدر دو‌بعدی یا دکمه‌های جهت‌دار جایگزین)، `aria-label` و کنترل `onKeyDown` است؛ بنابراین کاربران کیبورد و صفحه‌خوان هیچ راهی برای تعامل با آن ندارند (نقض WCAG 2.1.1 Keyboard).

#### ۵.۳. نقص معنایی و برچسب‌گذاری فرم‌ها و دکمه‌های انتخابی (`مشکل قطعی`)
- **محل:**
  - `src/pages/HomePage.tsx:312-331` و `src/pages/AboutPage.tsx:293-351`: فیلدهای `input` و `textarea` فاقد `autoComplete` (`email`, `name`)، فاقد `aria-invalid={Boolean(error)}` و فاقد `aria-describedby` برای اتصال پیام خطای `role="alert"` به فیلد مربوطه هستند (و برای کاربر مشخص نیست کدام فیلد خالی یا نامعتبر است چون هر ۳ فیلد در `AboutPage.tsx:30` یک پیام خطای عمومی مشترک دارند).
  - `src/components/ProductSpecMatrix.tsx:252-256`: دکمه‌های کارت مشخصات وضعیت انتخاب‌شده را فقط با کلاس رنگی نشان می‌دهند و فاقد `aria-pressed={isSelected}` هستند.
  - `src/components/EyeTrackerScene.tsx:3457-3460` و `3513-3550`: دکمه‌های انتخاب دوربین و حالت حرکت فاقد `aria-pressed` هستند (در حالی که دکمه `operator_face` در خط `3306` و `showBeams` در خط `3479` آن را دارند).

#### ۵.۴. متن جایگزین نادرست تصویر Hero در صفحه About (`مشکل قطعی`)
- **محل:** `src/pages/AboutPage.tsx:49-51` و `141-143`.
- **شواهد:** تصویر Hero صفحه (`hero_about_tilburg.webp`) از `alt={copy.studioImageAlt}` استفاده می‌کند؛ متنی که مربوط به نمونه مواد آلومینیوم و سرامیک در عکس دیگری (`about_studio_atelier.webp` در خط `143`) است، نه تصویر Hero تیلبورگ.

#### ۵.۵. رعایت ناکامل `prefers-reduced-motion` در صحنه 3D و پارالاکس (`ریسک بالقوه`)
- **محل:** `src/App.tsx:41-49,98`، `src/index.css:124-136`، `src/components/HeroInteractiveEye.tsx:65-67`، `src/components/OpticalAsciiTiles.tsx:68`، `src/components/ProductSpecMatrix.tsx:70`.
- **شواهد:** در حالی که بخش‌های CSS و بوم‌های 2D و لودر به‌خوبی `prefers-reduced-motion` را رعایت می‌کنند، `EyeTrackerScene.tsx` و پارالاکس موس تصویر Hero در `ProductPage.tsx:58-62` هیچ بررسی‌ای برای `prefers-reduced-motion` ندارند و صحنه 3D به‌صورت خودکار با حرکت مداوم ریل، سر اپراتور و دوربین (`behind_user` sweep) اجرا می‌شود. همچنین استفاده از `<button>` به جای `<a href>` برای ناوبری در `Header.tsx` و `Footer.tsx` رفتارهای بومی مرورگر (مثل باز کردن در تب جدید با کلیک وسط/راست) را سلب می‌کند.

---

### ۶. سئو و متادیتا (SEO & Discoverability)

#### ۶.۱. مسیریابی مبتنی بر Hash (`#product`، `#about`) و عنوان/توضیحات یکسان برای کل سایت (`مشکل قطعی`)
- **محل:** `index.html:2-17` و `src/App.tsx:16-23,89-95`.
- **شواهد:**
  - تمامی صفحات از یک سند HTML با `<title>WaveloT.tech — Eye-Tracking Optics</title>` و یک `meta description` واحد استفاده می‌کنند و هیچ تغییری در `document.title` یا `meta[name="description"]` هنگام جابه‌جایی بین `home`، `product` و `about` انجام نمی‌شود.
  - آدرس‌ها به شکل `#product` و `#about` هستند که موتورهای جست‌وجو آن‌ها را به‌عنوان URLهای مجزا ایندکس نمی‌کنند (کل صفحات Product و About در عمل از ایندکس شدن مجزا محروم‌اند).

#### ۶.۲. ایستا بودن `<html lang="en">` و نبود متاتگ‌های چندزبانه (`مشکل قطعی`)
- **محل:** `index.html:2` و `src/App.tsx:33-35`.
- **شواهد:** زبان پیش‌فرض HTML در سرور استاتیک همیشه `lang="en"` است و صفحه هلندی آدرس مستقل (مثل `/nl/...`) یا تگ‌های `hreflang` (`en` / `nl`) ندارد؛ بنابراین موتورهای جست‌وجو فقط نسخه انگلیسی را می‌بینند.

#### ۶.۳. نبود فایل‌های و متادیتای استاندارد سئو (`پیشنهاد بهبود`)
- نبود `public/robots.txt`، نبود `public/sitemap.xml`، نبود `<link rel="canonical">`، نبود `<meta property="og:image">` و تصویر اشتراک‌گذاری اجتماعی (در حالی که `twitter:card` روی `summary_large_image` در `index.html:17` تنظیم شده است!) و نبود Structured Data (`JSON-LD` برای `Organization` و `Product`).
- همچنین فایل `metadata.json:2,5` نام قدیمی `"Helder — Product Launch"` و قابلیت بلااستفاده `"MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"` را نگه داشته است.

---

### ۷. DevOps، ساخت (Build)، وابستگی‌ها و نگهداری

#### ۷.۱. ناهمخوانی ابزار مدیریت پکیج (`bun.lock` در برابر اسکریپت‌های `npm`) (`ریسک بالقوه`)
- **محل:** ریشه پروژه (`bun.lock` در کنار `package.json`).
- **شواهد:** در ریشه فقط `bun.lock` قرار دارد و `package-lock.json` وجود ندارد. اگر در محیط CI/CD از `npm ci` یا `npm audit` استفاده شود دستور به دلیل نبود `package-lock.json` با خطا شکست می‌خورد (چنان‌که `npm audit` در همین ممیزی خطای `ENOLOCK` داد).

#### ۷.۲. وابستگی‌های سنگین و بلااستفاده در `package.json` (`مشکل قطعی`)
- **محل:** `package.json:14,18,19,34,36`.
- **شواهد:** پکیج‌های `@google/genai` (`^2.4.0`)، `express` (`^4.21.2`)، `dotenv` (`^17.2.3`)، `tsx` (`^4.21.0`) و `@types/express` (`^4.17.21`) نصب هستند ولی در کل پروژه حتی یک بار هم استفاده نشده‌اند. (روی باندل مرورگر اثر نمی‌گذارند چون Vite Tree-shaking انجام می‌دهد، اما زمان نصب `node_modules`، سطح آسیب‌پذیری زنجیره تامین و سردرگمی تیم را افزایش می‌دهند).

#### ۷.۳. نبود شبکه ایمنی تست و لنت خودکار کد (`پیشنهاد بهبود`)
- **محل:** `package.json:6-12`.
- **شواهد:** اسکریپت `lint` فقط `tsc --noEmit` است و هیچ ابزار ESLint، تست واحد (Vitest) یا تست End-to-End (Playwright) برای بررسی خودکار فرم‌ها، مسیریابی، ریسپانسیو و سلامت Three.js وجود ندارد.

---

### ۸. موارد بررسی‌نشده و محدودیت‌های ممیزی (`مورد بررسی‌نشده`)

به دلیل ماهیت این مرحله (ممیزی بدون تغییر کد و بدون دسترسی به مرورگر واقعی یا محیط استقرار خارجی)، موارد زیر **بررسی نشده‌اند** و باید در مرحله تست اجرایی ارزیابی شوند:
1. **رندر واقعی مرورگر و WebGL در دستگاه‌های مختلف:** خروجی فریم‌ریت واقعی (FPS)، مصرف حافظه GPU روی موبایل/سافاری/فایرفاکس، و کیفیت بصری شیدرهای `operator.glb` در مرورگر واقعی تست نشده‌اند (صرفاً پاسخ HTTP `200 OK` سرور توسعه روی `127.0.0.1:3000` و موفقیت `tsc --noEmit` و وجود خروجی `vite build` بررسی شده است).
2. **امتیاز Lighthouse، Core Web Vitals (LCP / INP / CLS) و اسکن خودکار Axe/Screen Reader:** بدون اجرای Chrome Headless/Lighthouse اندازه‌گیری عددی زمان بارگذاری و کنتراست پیکسلی در شرایط اسکرول و انیمیشن‌های هم‌زمان انجام نشده است.
3. **هدرهای سرور تولید (Production Host Headers) و گواهی TLS:** چون مخزن فقط خروجی استاتیک تولید می‌کند و سرور میزبان واقعی در دسترس نیست، هدرهای واقعی CDN/Nginx (مثل HSTS، Brotli/Gzip، Cache-Control فایل‌های `.glb` و `.webp`) قابل بررسی نبودند.
4. **عملکرد سمت سرور و دیتابیس:** به‌دلیل نبود بک‌اند و دیتابیس، موضوعاتی مثل کوئری‌های SQL، نرخ پاسخ API، Migration و Auth عملاً وجود ندارند تا تست شوند.

---

## فاز ۳ — ممیزی Backend و API

> **وضعیت پایه معماری سرور:** بر اساس پیمایش کامل درخت فایل‌های مخزن (`find . -maxdepth 4 -not -path '*/node_modules*' -not -path './dist*' -not -path './.git*'`) و جست‌وجوی کل سورس‌کد برای الگوهای سرور و شبکه، **این پروژه فاقد هرگونه سرور بک‌اند اختصاصی، مسیر API، دیتابیس، سیستم احراز هویت یا پردازشگر پس‌زمینه است** و به‌صورت یک وب‌اپلیکیشن کاملاً استاتیک سمت کلاینت (`vite build` -> خروجی استاتیک `dist/`) پیاده‌سازی شده است. بر اساس اصول ممیزی، نبود قابلیت‌هایی که در معماری فعلی وجود ندارند به عنوان «باگ» ثبت نشده، اما **بقایای متناقض پیکربندی سرور، رفتار سرور توسعه Vite، ادعاهای بدون پشتوانه سرور در فرم‌های کاربری و ریسک‌های استقرار استاتیک** به‌طور دقیق بررسی و مستند شده‌اند.

### ۱. ماتریس بررسی تمام ۱۸ محور Backend و API

| محور ممیزی | وضعیت واقعی در پروژه | دسته‌بندی | شواهد عینی و توضیح فنی |
|---|---|---|---|
| **۱. معماری لایه‌ها (Controller / Service / Repository)** | وجود ندارد (SPA استاتیک) | اطلاع‌رسانی معماری / `پیشنهاد بهبود` | هیچ فایل `server.ts`، `server.js`، `api/*` یا لایه منطق سمت سرور وجود ندارد (`ls server.*` ناموفق بود). تنها اسکریپت `clean` در `package.json:10` به `rm -rf dist server.js` اشاره دارد و پکیج `express` (`package.json:19`) بدون مصرف نصب است. |
| **۲. اعتبارسنجی ورودی‌ها در سمت سرور** | وجود ندارد | `مشکل قطعی` (در تناقض با فرم‌های UI) | فرم‌های `HomePage.tsx:65-76`، `AboutPage.tsx:27-39` و منطق `ProductReleaseDossierCard.tsx:37-47` فقط اعتبارسنجی Regex سمت کلاینت دارند و داده‌ها اصلاً به سروری ارسال نمی‌شوند. در نبود اعتبارسنجی سرور، اگر API اضافه شود، کلاینت قابل دور زدن است. |
| **۳. مدیریت خطا و پاسخ‌های استاندارد API** | وجود ندارد؛ رفتار Fallback در Dev Server | `ریسک بالقوه` | با فراخوانی `curl -sS -I http://127.0.0.1:3000/api/health`، سرور Vite به جای `404 JSON` پاسخ **`200 OK` با `Content-Type: text/html`** برمی‌گرداند (SPA HTML Fallback). اگر در استقرار تولید هم روتینگ `/api/*` از SPA جدا نشود، درخواست‌های API خراب به‌جای JSON خطا، صفحه HTML می‌گیرند. |
| **۴. احراز هویت، مجوزدهی و کنترل دسترسی در Endpointها** | وجود ندارد | اطلاع‌رسانی معماری | سایت کاملاً عمومی و بدون کاربر لاگین‌کرده، نقش یا Endpoint محافظت‌شده است. هیچ Middleware احراز هویتی وجود ندارد. |
| **۵. احتمال IDOR، دسترسی افقی/عمودی و Broken Access Control** | موضوعیت ندارد | اطلاع‌رسانی معماری | به‌دلیل نبود Endpoint داده‌محور، دیتابیس یا شناسه رکورد کاربر، امکان وقوع IDOR یا Broken Access Control در کد فعلی وجود ندارد. |
| **۶. Rate Limiting و مقابله با سوءاستفاده از API** | وجود ندارد | `ریسک بالقوه` (برای اتصال فرم‌ها) | در حال حاضر هیچ Endpoint فعالی هدف DoS اپلیکیشن نیست، اما سه فرم جمع‌آوری ایمیل/پیام برای اتصال به سرویس خارجی یا بک‌اند آینده فاقد محدودیت نرخ (Rate Limit)، Honeypot و CAPTCHA/Turnstile هستند. |
| **۷. مدیریت Session، Cookie، JWT و انقضای Token** | وجود ندارد | اطلاع‌رسانی معماری | هیچ کوکی، Session، JWT یا توکن احراز هویت سمت سرور یا کلاینت تولید/مصرف نمی‌شود. |
| **۸. CORS، CSRF و سیاست‌های امنیتی مرتبط** | تنظیمات Dev در Vite + نبود هدرهای تولید | `ریسک بالقوه` | در `vite.config.ts:49` گزینه `allowedHosts: true` محدودیت Host Header (DNS Rebinding) را در سرور توسعه غیرفعال کرده است. همچنین در پاسخ سرور (`curl -I`) هیچ هدر امنیتی (`CSP`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`) یا فایل پیکربندی CORS/Host برای محیط تولید وجود ندارد. |
| **۹. مدیریت فایل، Upload، نوع فایل، حجم و مسیر ذخیره‌سازی** | Upload وجود ندارد؛ سرو فایل‌های استاتیک سنگین | `ریسک بالقوه` | هیچ قابلیت آپلود فایلی وجود ندارد. در سرو فایل‌های استاتیک، فایل `operator.glb` با حجم **`4,721,528` بایت (~4.72 MB)** در مسیر `/models/operator.glb` (`curl -I`: `Content-Type: model/gltf-binary`, `Cache-Control: no-cache`) بدون فشرده‌سازی Draco و بدون هدرهای کش بلندمدت (`immutable`) در پیکربندی مخزن سرو می‌شود. |
| **۱۰. جلوگیری از SQLi، NoSQLi، Command Injection و Path Traversal** | موضوعیت ندارد (فاقد DB و پردازشگر فایل سرور) | اطلاع‌رسانی معماری | هیچ کوئری دیتابیس، `child_process`/`exec` یا API خواندن/نوشتن فایل با ورودی کاربر در مخزن وجود ندارد؛ سرو فایل‌های استاتیک صرفاً بر عهده Vite/وب‌سرور میزبان است. |
| **۱۱. جلوگیری از XSS و تزریق محتوای ناامن** | فقط رندر سمت کلاینت وجود دارد | `تایید‌شده` | هیچ API تولیدکننده HTML، PDF یا ایمیل سمت سرور وجود ندارد؛ در سمت کلاینت نیز هیچ `dangerouslySetInnerHTML`/`innerHTML` یافت نشد. |
| **۱۲. مدیریت درخواست‌های هم‌زمان، Race Condition و عملیات تکراری** | فقط در دانلود Asset کلاینت | `ریسک بالقوه` | سمت سروری وجود ندارد؛ اما بین `assetPreloader.ts:90` (`fetch('/models/operator.glb')`) و `realisticOperator.ts:214` (`GLTFLoader`) امکان درخواست هم‌زمان و تکراری فایل `4.72 MB` در شروع لود وجود دارد، و فرم‌ها فاقد کلید Idempotency یا قفل دکمه ارسال در زمان انتظار شبکه آینده هستند. |
| **۱۳. تراکنش‌ها، Consistency و مدیریت شکست عملیات** | وجود ندارد | اطلاع‌رسانی معماری | فاقد دیتابیس و تراکنش. با این حال در جریان منطقی فرم‌ها (`HomePage.tsx`, `AboutPage.tsx`) نمایش موفقیت بدون ثبت تراکنش ارسال، نقض یکپارچگی داده کاربر (Silent Data Loss) محسوب می‌شود. |
| **۱۴. Logging، Monitoring و ثبت رویدادهای حساس** | وجود ندارد | `پیشنهاد بهبود` | هیچ لاگر ساختاریافته سمت سرور، Audit Log یا سرویس مانیتورینگ خطای کلاینت (مثل Sentry) برای ثبت شکست‌های WebGL یا عدم بارگذاری `operator.glb` در مخزن پیکربندی نشده است. |
| **۱۵. عملکرد Endpointها و درخواست‌های پرهزینه** | فقط سرو استاتیک مدل‌ها و تصاویر | `مشکل قطعی` (باندل استاتیک) | Endpoint بک‌اند وجود ندارد، اما سرو فایل‌های استاتیک سنگین (`34 MB` کل `dist/` شامل `operator.glb` با `4.72 MB` و JPGهای `1.4 MB`) پرهزینه‌ترین نقطه مصرف پهنای‌باند سرور میزبان است. |
| **۱۶. Pagination، Filtering، Sorting و محدودیت حجم پاسخ** | موضوعیت ندارد (داده ثابت درون باندل) | اطلاع‌رسانی معماری | تمام لیست‌ها (تیم ۴ نفره، ۴ مشخصات، ۶ فصل، ۳ اصل) آرایه‌های کوتاه ثابت در `translations.ts` هستند و هیچ API لیست‌گیری یا صفحه‌بندی وجود ندارد. |
| **۱۷. مستندسازی API و قراردادهای ورودی/خروجی** | وجود ندارد / تناقض متادیتا | `مشکل قطعی` (تناقض مستندات) | هیچ فایل OpenAPI/Swagger نیست. در مقابل، `metadata.json:5` قابلیت `"MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"` و `.env.example:1-9` کلید `GEMINI_API_KEY` و `APP_URL` را تعریف کرده‌اند در حالی که هیچ API یا فراخوانی سروری Gemini در کل پروژه وجود ندارد. |
| **۱۸. مدیریت Background Job، Queue و Webhook** | وجود ندارد | اطلاع‌رسانی معماری | هیچ صف کار، کرون‌جاب یا Webhook در مخزن وجود ندارد. |

### ۲. یافته‌های تفصیلی در مرز سرور و زیرساخت API

1. **بقایای متناقض بک‌اند در فایل‌های پیکربندی (`مشکل قطعی`):**
   - `package.json:10,14,18,19,34,36`: وجود `express` (`^4.21.2`)، `dotenv` (`^17.2.3`)، `@google/genai` (`^2.4.0`)، `tsx` (`^4.21.0`)، `@types/express` (`^4.17.21`) و دستور `rm -rf dist server.js` نشان می‌دهد پروژه احتمالاً از یک قالب Full-Stack مشتق شده اما لایه سرور آن هیچ‌گاه ساخته نشده یا حذف شده است.
   - `metadata.json:5` همچنان `"MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"` را اعلام می‌کند و `.env.example` متغیرهای سروری بی‌مصرف نگه داشته است، در حالی که `Info.md:30-35` صراحتاً نبود سرور بک‌اند را تایید می‌کند.
2. **نبود بک‌اند سبک یا Form Endpoint برای تعهدات تجاری فرم‌ها (`مشکل قطعی`):**
   - سه بخش کلیدی تبدیل کاربر (`HomePage.tsx` خبرنامه، `AboutPage.tsx` فرم تماس، و `ProductReleaseDossierCard.tsx` درخواست دوزیه فنی) نیازمند حداقل یک Endpoint واقعی (`POST /api/contact` و `POST /api/subscribe`) یا یک سرویس Form Backend امن در تولید هستند.
3. **نبود پیکربندی میزبان استاتیک و ایزوله‌سازی مسیر `/api/*` (`ریسک بالقوه`):**
   - در آزمایش روی سرور توسعه (`curl -sS -I http://127.0.0.1:3000/api/health`)، مسیر ناموجود `/api/health` با وضعیت `200 OK` و محتوای HTML صفحه اصلی پاسخ داده شد. در استقرار واقعی باید قوانین Rewrite طوری تنظیم شوند که مسیرهای `/api/*` به SPA هدایت نشوند و هدرهای امنیتی + `Cache-Control` بهینه اعمال گردند.
4. **معماری پیشنهادی برای پیاده‌سازی Backend در فاز بعدی (`پیشنهاد بهبود`):**
   - اگر تیم قصد راه‌اندازی `server.ts` با `express` (یا Serverless API) برای دریافت فرم‌ها و ارسال ایمیل اطلاع‌رسانی/تاییدیه را دارد، رعایت موارد زیر الزامی است:
     1. جداسازی کامل لایه‌ها (`routes/leads.ts` -> `controllers/leadsController.ts` -> `services/mailerService.ts` -> `repositories/leadsRepo.ts`).
     2. اعتبارسنجی سخت‌گیرانه ورودی با **Zod** (بررسی طول مجاز، فرمت ایمیل، حذف کاراکترهای کنترلی Header Injection ایمیل).
     3. پاسخ‌های خطا و موفقیت استاندارد با فرمت `{ ok: boolean, code: string, message: string, fieldErrors?: Record<string, string> }`.
     4. اعمال **Rate Limiting** مبتنی بر IP (مثلاً `express-rate-limit`) + بررسی Origin/CORS محدود به دامنه اصلی + توکن ضدربات (Turnstile/Honeypot).
     5. ثبت درخواست‌های دریافتی در دیتابیس/صف پایدار قبل از ارسال ایمیل (با کلید Idempotency برای جلوگیری از ارسال تکراری روی دابل‌کلیک) و حذف PII از لاگ‌های خطا.
5. **موارد بررسی‌نشده در بخش Backend (`مورد بررسی‌نشده`):**
   - رفتار واقعی سرور/CDN تولید (Nginx، Cloudflare، Vercel یا Cloud Run) شامل هدرهای واقعی `CSP`، `HSTS`، فشرده‌سازی Brotli/Gzip برای `.glb` و عملکرد واقعی شبکه هنگام اتصال به API خارجی در این مخزن قابل بررسی نبود؛ زیرا هیچ زیرساخت سرور واقعی یا پیکربندی استقرار در کد وجود ندارد.

---

## فاز ۴ — ممیزی دیتابیس و داده

> **وضعیت پایه لایه داده و ذخیره‌سازی:** بر اساس بررسی کامل درخت فایل‌ها، `package.json`، پیکربندی‌ها و جست‌وجو در سراسر `src/` برای الگوهای ذخیره‌سازی (`localStorage`، `sessionStorage`، `indexedDB`، `document.cookie`، `sqlite`، `postgres`، `mysql`، `prisma`، `drizzle`، `mongoose`، `firebase`، `supabase` و دستورات SQL)، **این پروژه فاقد هرگونه موتور دیتابیس (رابطه‌ای یا غیررابطه‌ای)، ORM، اسکریپت Migration یا حتی ذخیره‌سازی پایدار سمت مرورگر است** (تاییدشده در `Info.md:38-44`). در زمان اجرا، کل داده‌های متنی از آبجکت تایپ‌اسکریپتی ایستا در `src/i18n/translations.ts` (`1,145` خط) و ثابت‌های درون کامپوننت‌ها خوانده می‌شوند و ورودی کاربران در فرم‌ها فقط به‌صورت موقت در React `useState` نگهداری شده و بلافاصله پس از سابمیت پاک می‌شوند. در این فاز، علاوه‌بر ثبت دقیق وضعیت زیرساخت دیتابیس، **ساختار مدل‌سازی داده‌های استاتیک کلاینت، یکپارچگی ارجاعی بین ماژول‌ها، بارگذاری بیش‌ازحد داده، اعتبارسنجی، سیاست نگهداری/GDPR و داده‌های Hard-coded یا ساختگی** با شواهد خط‌به‌خط ممیزی شده است.

### ۱. ماتریس بررسی تمام ۱۲ محور دیتابیس و داده

| محور ممیزی | وضعیت واقعی در پروژه | دسته‌بندی | شواهد عینی و توضیح فنی |
|---|---|---|---|
| **۱. طراحی Schema، روابط، کلیدهای اصلی و خارجی** | دیتابیس ندارد؛ Schema تایپ‌اسکریپت در کلاینت | `پیشنهاد بهبود` / `مشکل قطعی` (هم‌ترازی مدل داده) | هیچ جدول SQL، کلید اصلی (PK) یا کلید خارجی (FK) در مخزن وجود ندارد. در لایه کلاینت، مدل داده در `TranslationContent` (`src/i18n/translations.ts:29-179`)، `HardwareLoupeShowcase.tsx:10-26` و `EyeTrackerScene.tsx:41-106` تعریف شده است؛ اما رابطه بین داده‌ها (مثل `TeamScrollGallery.tsx:160` که `disciplines[idx]` را به‌جای فیلد داخل شیء عضو تیم با اندیس آرایه جفت می‌کند) شکننده و بدون کلید رابطه‌ای صریح است. |
| **۲. صحت Constraintها و Referential Integrity** | بدون DB Constraint؛ نقض ارجاع بین ماژول‌ها | `مشکل قطعی` | به‌دلیل نبود `strict: true` و `noUncheckedIndexedAccess` در `tsconfig.json` و نبود اعتبارسنجی زمان ساخت، ارجاعات بین‌ماژولی یتیم و شکسته وجود دارد: (۱) فیلد `camOperatorFace` در `EyeTrackerSceneCopy` (`EyeTrackerScene.tsx:76`) و `translations.ts:215,695` و عضو `'operator_face'` در `CameraPresetId` (`EyeTrackerScene.tsx:47,3066`) پس از حذف از UI یتیم مانده‌اند؛ (۲) کل بخش `breakdownStages` و `simulator*` در `translations.ts:96-103,415-500,897-982` به کامپوننت حذف‌شده `KinematicsExplorer` اشاره دارند؛ (۳) پراپ‌های فرم در `ProductReleaseDossierCard.tsx:5-13` بدون رندر `<form>` باقی مانده‌اند؛ (۴) کلیدهای `key={idx}` در `AboutPage.tsx:121`، `HeroInteractiveEye.tsx:455` و `KinematicMarquee.tsx:12` فاقد شناسه یکتای پایدارند. |
| **۳. Indexها و کوئری‌های کند یا غیرضروری** | موضوعیت ندارد (فاقد DB و SQL) | اطلاع‌رسانی معماری | هیچ کوئری SQL/NoSQL، فیلتر سروری یا Index دیتابیسی در کد وجود ندارد. جست‌وجوها صرفاً `.map()` روی آرایه‌های کوتاه حافظه (`3` تا `6` آیتم) هستند. |
| **۴. N+1 Query و بارگذاری بیش از حد داده (Over-fetching)** | بدون SQL N+1؛ Over-fetching شدید در باندل و Assetها | `مشکل قطعی` | در شبکه/باندل معادل بارگذاری بیش‌ازحد داده رخ می‌دهد: (۱) `assetPreloader.ts:10-34,75-94` بلافاصله هنگام بوت تمام `20` تصویر (شامل `image_2119c23d.webp` بلااستفاده و تصاویر صفحات دیگر) + `operator.glb` (`4.72 MB`) را یکجا پیش‌بارگذاری می‌کند؛ (۲) در صورت لود مستقیم صفحه خانه، بین `assetPreloader.ts:90` و `realisticOperator.ts:214` احتمال درخواست موازی دوگانه فایل `4.72 MB` وجود دارد؛ (۳) کل داده‌های هر دو زبان `en` و `nl` (`~50 KB` در `translations.ts`) یکجا در باندل اصلی `index-*.js` بارگذاری می‌شوند بدون Lazy-split زبانی. |
| **۵. Migrationها و امکان اجرای امن آن‌ها** | وجود ندارد | اطلاع‌رسانی معماری | هیچ فایل یا ابزار Migration (`drizzle-kit`, `prisma migrate`, `knex`, `alembic`) در مخزن تعریف نشده است. |
| **۶. Transaction و مدیریت هم‌زمانی** | بدون DB Transaction؛ Race Condition سمت کلاینت | `ریسک بالقوه` | به‌دلیل نبود دیتابیس، Transaction اسید (ACID) موضوعیت ندارد. با این حال در تعاملات کاربر: (۱) فرم‌های `HomePage.tsx:65-76` و `AboutPage.tsx:27-39` فاقد فلگ `isSubmitting` و کلید Idempotency برای اتصال ایمن آینده به API هستند؛ (۲) در `InteractiveLocationCard.tsx:28` تایمر `setTimeout` پاک‌سازی نمی‌شود؛ (۳) `HomePage.tsx:51` از `nonce: Date.now()` استفاده می‌کند که در فراخوانی هم‌میلی‌ثانیه‌ای هم‌نام می‌شود. |
| **۷. سیاست حذف، آرشیو و نگهداری داده** | حذف آنی و خاموش داده کاربر + نبود سیاست GDPR | `مشکل قطعی` | در فرم‌های خبرنامه (`HomePage.tsx:74-75`) و تماس (`AboutPage.tsx:35-38`)، پس از اعتبارسنجی صرفاً `setEmail('')` / `setName('')` / `setMessage('')` اجرا می‌شود؛ یعنی **۱۰۰٪ داده‌های ورودی کاربر بلافاصله بدون ذخیره یا ارسال نابود می‌شوند**، در حالی که پیام موفقیت وعده پیگیری می‌دهد. همچنین هیچ سیاست نگهداری/حذف داده (Privacy Policy / AVG-GDPR)، فرم لغو اشتراک (Unsubscribe) یا Soft-Delete در پروژه وجود ندارد. |
| **۸. اعتبارسنجی و پاک‌سازی داده** | اعتبارسنجی حداقلی فقط در کلاینت | `مشکل قطعی` / `ریسک بالقوه` | هر سه هندلر فرم (`HomePage.tsx:68`, `AboutPage.tsx:29-30`, `ProductReleaseDossierCard.tsx:39`) فقط الگوی `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` را چک می‌کنند؛ هیچ کنترل طول (`maxLength`) برای `name`، `email` و `message` (`HomePage.tsx:312-322`، `AboutPage.tsx:293-345`)، پاک‌سازی کاراکترهای کنترلی (`\r\n` برای جلوگیری از Email Header Injection آینده) یا Schema اعتبارسنجی (مانند `Zod`) وجود ندارد. |
| **۹. جداسازی داده کاربران و پروژه‌ها (Tenant/Project Isolation)** | موضوعیت ندارد (فاقد حساب کاربری/پروژه چندمستاجری) | اطلاع‌رسانی معماری | سیستم کنونی یک وب‌سایت معرفی عمومی بدون ثبت‌نام، پروفایل کاربری یا Workspace چندمستاجری است و هیچ داده متعلق به کاربر ذخیره نمی‌شود. |
| **۱۰. کنترل دسترسی سطح دیتابیس و Row Level Security (RLS)** | وجود ندارد (فاقد DB) | اطلاع‌رسانی معماری / `پیشنهاد بهبود` | هیچ دیتابیسی وجود ندارد که RLS روی آن تعریف شود. در صورت اضافه‌شدن جدول `leads`/`contact_messages` (مثلاً در PostgreSQL/Supabase یا Firestore) در آینده، باید دسترسی `INSERT` عمومی با محدودیت نرخ و بدون اجازه `SELECT`/`UPDATE`/`DELETE` برای کاربران ناشناس و محدود به نقش `admin` برای خواندن پیاده شود. |
| **۱۱. Backup، Restore و بازیابی اطلاعات** | وجود ندارد (فقط کد در Git) | اطلاع‌رسانی معماری (بر اساس شواهد مخزن) | هیچ پیکربندی بکاپ خودکار، Snapshot دیتابیس، اسکریپت Export/Restore یا حافظه پایدار محلی (`localStorage`) در مخزن دیده نشد؛ فایل `.gitignore` صرفاً `node_modules`، `dist` و `*.local` را مستثنی کرده است. |
| **۱۲. داده‌های آزمایشی، ساختگی یا Hard-coded** | حجم بالای داده Hard-coded، دمو و باقی‌مانده قالب | `مشکل قطعی` | چندین دسته داده Hard-coded، نمایشی/دمو و بقایای محیط ساخت در کد تولید وجود دارد که جزئیات دقیق همه آن‌ها در بخش ۲ زیر مستند شده است. |

---

### ۲. فهرست دقیق داده‌های Hard-coded، ساختگی و بقایای قالب در کد تولید

بررسی دقیق تمام فایل‌های `src/` و ریشه مخزن نشان داد داده‌های زیر به‌صورت Hard-coded یا نمونه در کد باقی مانده‌اند:

1. **اطلاعات تماس، حقوقی و برند پراکنده در چندین فایل (`مشکل قطعی` — نبود Single Source of Truth):**
   - `AboutPage.tsx:233-258`, `Footer.tsx:74`, `InteractiveLocationCard.tsx:25,79,85,142,164,170`: اطلاعات تماس (`waveiot.tech@gmail.com`، `+31647200179`، `Renkumlaan 117, 5035 EC Tilburg`، مختصات `51.5719° N · 5.0168° E`، شماره ثبت هلند `KvK: 82284148 · BTW: 862410897B01`) به‌جای یک ماژول پیکربندی مرکزی یا منبع i18n، مستقیماً در JSX چندین کامپوننت کپی شده و تغییر آن‌ها مستلزم ویرایش دستی چند فایل است.
   - استفاده از ایمیل عمومی `@gmail.com` به‌جای دامنه اختصاصی شرکت و تناقض نام برند (`WaveloT.tech` / `Waveiot.tech B.V.` / `WAVELO`) و رنگ واگن (`Wave Blue` در `translations.ts:405` در برابر `Signal Orange` در `translations.ts:421,903`).
2. **پروفایل اعضای تیم و مشخصات «مقدماتی» Hard-coded (`ریسک تجاری` — نیازمند تایید مالک محصول):**
   - `src/i18n/translations.ts:566-595` (انگلیسی) و `1048-1077` (هلندی): مشخصات ۴ عضو تیم (`Hendrik van der Meer`, `Dr. Sofie Verhoeven`, `Pieter de Groot`, `Anouk Lindeman`) به‌صورت ثابت کدنویسی شده و در `TeamScrollGallery.tsx:160,290,314,379` برچسب‌های `'Tilburg Studio'` / `'Tilburg Lab'` خارج از فایل ترجمه سخت‌کد شده‌اند. از روی مخزن به‌تنهایی قابل احراز نیست که اسامی اعضای تیم واقعی هستند یا محتوای نمونه طراحی (Editorial Persona) — **باید پیش از انتشار نهایی توسط کارفرما تایید شود**.
   - `src/i18n/translations.ts:517`: جدول مشخصات سخت‌افزاری صراحتاً با تیتر `'Preliminary Optical & Mechanical Envelope'` علامت‌گذاری شده و مقادیری نظیر `1,080 mm`، `850 nm IR`، `90 Hz`، `11.1 ms` و `0.42°` به‌صورت ثابت در متن قرار دارند.
3. **داده‌ها و تله‌متری شبیه‌سازی‌شده داخل صحنه 3D و بافت‌های Canvas (`اطلاع‌رسانی فنی`):**
   - `src/components/eyeTrackerTextures.ts:1548-1553`: سه URL و وب‌سایت ساختگی (`https://techpulse.news/ai-optics`، `https://voyageplate.com/coastal-journal`، `https://oceanatlas.org/blue-expedition`).
   - `src/components/eyeTrackerTextures.ts:1364-1463, 1506-1527`: متن و اعداد آزمایشی مقاله ویکی‌پدیا و عکاسی طبیعت (`Alpine forest watershed`، `ELEV 2,140m`، `NDVI 0.847`، `Dissolved O₂ 9.84 mg/L`، `R² = 0.964`، `FIELD PHOTO #04/#07`).
   - `src/components/eyeTrackerTextures.ts:126`: بذر تصادفی ثابت (`let seed = 31337`) برای تولید بافت‌ها.
   - `src/components/EyeTrackerScene.tsx`: مختصات ریل (`Rail X`) و زاویه گیمبال (`Gimbal`) نمایش‌داده‌شده در HUD از شبیه‌سازی ریاضی مرورگر می‌آیند، نه داده واقعی سخت‌افزار.
4. **بقایای قالب (Starter Template) و متغیرهای غیرمصرفی (`مشکل قطعی`):**
   - `package.json:2`: `"name": "react-example"` (نام پیش‌فرض قالب باقی مانده است).
   - `metadata.json:2,5`: `"name": "Helder — Product Launch"` و `"majorCapabilities": ["MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API"]`.
   - `.env.example:4,9`: متغیرهای آزمایشی قالب (`GEMINI_API_KEY="MY_GEMINI_API_KEY"` و `APP_URL="MY_APP_URL"`) بدون هیچ استفاده‌ای در کد.
   - `EyeTrackerScene.tsx` (بخش `touchLockHint`/`touchExitLabel` در `translations.ts:256-257` و `camOperatorFace` در `translations.ts:215,695`): کلید `camOperatorFace` پس از حذف بخش Face & Talk همچنان در رابط `EyeTrackerSceneCopy` و `translations.ts` باقی مانده است.

### ۳. پیشنهاد معماری Schema برای زمان اتصال دیتابیس واقعی (`پیشنهاد بهبود`)

با توجه به ماهیت محصول (ویترین سخت‌افزار + جذب سرنخ B2B و درخواست SDK/Datasheet در اروپا)، در صورت افزودن دیتابیس رابطه‌ای (مانند PostgreSQL با Drizzle/Prisma) یا Firestore در گام بعدی، ساختار زیر توصیه می‌شود:

1. **جدول `newsletter_subscribers` (خبرنامه و درخواست دیتاشیت):**
   - `id` (`UUID PK`), `email` (`VARCHAR(254) UNIQUE NOT NULL`, نرمال‌سازی‌شده به lowercase), `source_page` (`ENUM('home', 'product_dossier') NOT NULL`), `locale` (`ENUM('en', 'nl') NOT NULL`), `consent_given_at` (`TIMESTAMPTZ NOT NULL`), `unsubscribed_at` (`TIMESTAMPTZ NULL`), `created_at` (`TIMESTAMPTZ DEFAULT now()`).
   - **ایندکس:** `UNIQUE INDEX` روی `LOWER(email)` برای جلوگیری از تکرار و ثبت Idempotent؛ بدون ذخیره PII اضافی.
2. **جدول `contact_inquiries` (پیام‌های فرم صفحه About):**
   - `id` (`UUID PK`), `full_name` (`VARCHAR(120) NOT NULL`), `email` (`VARCHAR(254) NOT NULL`), `message` (`TEXT NOT NULL`, حداکثر `4000` کاراکتر), `locale` (`ENUM('en', 'nl') NOT NULL`), `idempotency_key` (`UUID UNIQUE`), `status` (`ENUM('new', 'replied', 'archived') DEFAULT 'new'`), `created_at` (`TIMESTAMPTZ DEFAULT now()`), `retention_expires_at` (`TIMESTAMPTZ`).
3. **الزامات امنیتی و انطباق داده (GDPR / AVG):**
   - تعریف سیاست نگهداری خودکار (مثلاً پاک‌سازی یا ناشناس‌سازی خودکار پیام‌های منقضی‌شده پس از `retention_expires_at`)، لینک مستقیم Privacy Policy در فوتر و زیر فرم‌ها، فعال‌سازی بکاپ خودکار روزانه (Point-in-Time Recovery)، و عدم قرار دادن رشته‌های `leads` در دسترسی `SELECT` کلاینت عمومی (فقط `INSERT` از طریق API اعتبارسنجی‌شده یا RLS محدود به نقش ادمین).

### ۴. موارد بررسی‌نشده در بخش دیتابیس و داده (`مورد بررسی‌نشده`)

- به‌دلیل نبود دیتابیس، فایل Migration، اسکریپت بکاپ یا سرویس ذخیره‌سازی ابری فعال در مخزن، موارد زیر در عمل وجود نداشتند و بررسی‌نشده محسوب می‌شوند: اجرای واقعی Query Plan (`EXPLAIN ANALYZE`)، رفتار Lock و Deadlock در Transactionهای هم‌زمان، تست بازیابی بکاپ (Restore Drill)، و بررسی رول‌ها/سیاست‌های واقعی RLS در محیط تولید.

---

## فاز ۵ — ممیزی امنیتی (OWASP Top 10 و تحلیل ریسک چندلایه)

> **دامنه و روش ممیزی امنیتی:** این فاز بر پایه بازرسی ایستا و غیرتخریبی سورس‌کد (`src/`، `index.html`، `vite.config.ts`، `package.json`، `metadata.json`، `.env.example`، `.gitignore`)، بررسی خروجی ساخت (`dist/`)، بررسی قفل وابستگی‌ها (`bun audit` روی `269` پکیج) و بررسی هدرها و پاسخ‌های غیرتغییردهنده سرور توسعه محلی (`127.0.0.1:3000`) انجام شده است. برای تمامی یافته‌ها، **سناریوی سوءاستفاده صرفاً در سطح توضیحی و غیرعملیاتی** تشریح شده و هیچ دستورالعمل مخرب یا افشای Secret در گزارش قرار نگرفته است. مواردی که وابسته به پیکربندی زیرساخت واقعی تولید (CDN / WAF / TLS) هستند، در بخش «موارد بررسی‌نشده» جداگانه ثبت شده‌اند.

### ۱. ماتریس ارزیابی OWASP Top 10 (۲۰۲۱)

| دسته OWASP | وضعیت در پروژه | شدت ریسک | خلاصه شواهد فنی |
|---|---|---|---|
| **A01: Broken Access Control** | موضوعیت محدود (فاقد Auth/Endpoint)؛ ریسک در Dev Server و Static Expose | متوسط (در Dev) / پایین (در `dist/`) | کل سایت عمومی و فاقد احراز هویت است. با این حال در سرور توسعه Vite (`127.0.0.1:3000`) دسترسی مستقیم به `/package.json`، `/Info.md`، `/src/App.tsx` و حتی `/report.md` پاسخ `200 OK` می‌گیرد (اگرچه `/.env.example` با `403` مسدود می‌شود). در `dist/` فایل‌های سورس و `.map` وجود ندارند. |
| **A02: Cryptographic Failures** | فاقد رمزنگاری/تولید کلید؛ نبود HSTS در مخزن و فونت خارجی | متوسط | هیچ داده حساس، پسورد یا توکنی ذخیره یا رمزنگاری نمی‌شود. اما هیچ پیکربندی اجبار HTTPS/HSTS در مخزن نیست، و بارگذاری فونت از CDN گوگل بدون اجبار سیاست امنیتی میزبان در لایه استقرار بررسی‌نشده است. همچنین `HomePage.tsx:51` از `Date.now()` و `eyeTrackerTextures.ts:126` از PRNG غیررمزنگاری استفاده می‌کنند که فقط برای انیمیشن بصری است (ریسک امنیتی ندارد). |
| **A03: Injection (XSS / SQLi / Header)** | بدون SQLi/XSS فعال؛ ریسک آتی در ورودی فرم‌ها | پایین (فعلی) / بالا (در اتصال بک‌اند) | در کل `src/` و `index.html` هیچ Sink خطرناکی (`dangerouslySetInnerHTML`, `innerHTML`, `eval`, `new Function`) و هیچ کوئری SQL/Shell وجود ندارد. با این حال فیلدهای فرم (`HomePage`, `AboutPage`) فاقد `maxLength` و پاک‌سازی کاراکترهای کنترلی سرآیند ایمیل (`\r\n`) هستند. |
| **A04: Insecure Design** | طراحی ناقص در فرم‌ها، حذف خاموش داده و نبود ضدربات | بالا | سه فرم جذب سرنخ داده کاربر را بدون ذخیره/ارسال پاک می‌کنند و پیام موفقیت جعلی می‌دهند؛ هیچ مکانیزم ضداسپم (Turnstile/Honeypot/Rate Limit)، سیاست حفظ حریم خصوصی (GDPR) و قفل ارسال تکراری در طراحی لحاظ نشده است. |
| **A05: Security Misconfiguration** | نبود کامل Security Headerها + `allowedHosts: true` | متوسط تا بالا | پاسخ سرور فاقد `Content-Security-Policy`، `X-Frame-Options`، `X-Content-Type-Options`، `Referrer-Policy` و `Permissions-Policy` است. در `vite.config.ts:49` گزینه `allowedHosts: true` بررسی هدر `Host` را در Dev غیرفعال کرده است. همچنین مسیر ناموجود `/api/health` با `200 text/html` پاسخ می‌گیرد. |
| **A06: Vulnerable & Outdated Components** | بدون CVE شناخته‌شده در `bun audit`؛ وابستگی‌های اضافی | پایین تا متوسط | `bun audit` روی `269` پکیج نتیجه `No vulnerabilities found` داد (`vite 8.4.2`, `esbuild 0.25.12`, `express 4.22.3`, `three 0.187.0`, `react 19.3.1`). با این حال وجود ۵ پکیج بلااستفاده (`express`, `@google/genai`, `dotenv`, `tsx`, `@types/express`) سطح آسیب‌پذیری زنجیره تامین را بی‌دلیل افزایش داده و نبود `package-lock.json` اجرای `npm audit` را مسدود می‌کند (`ENOLOCK`). |
| **A07: Identification & Authentication Failures** | وجود ندارد (سایت عمومی بدون ورود/ثبت‌نام) | موضوعیت ندارد | هیچ سیستم ورود، ثبت‌نام، بازیابی رمز عبور، مدیریت سشن، JWT یا کوکی در پروژه پیاده‌سازی نشده است. |
| **A08: Software & Data Integrity Failures** | نبود SRI روی فونت CDN + دور زدن Hash فایل‌ها | متوسط | استایل فونت گوگل (`index.html:52-55`) بدون `integrity` (SRI) بارگذاری می‌شود؛ همچنین پلاگین `copy-unbundled-src-assets` (`vite.config.ts:16-29`) فایل‌های `src/assets/` را بدون Hash یکپارچگی محتوایی در `dist/src/assets/` کپی می‌کند. |
| **A09: Security Logging & Monitoring Failures** | نبود لاگ‌برداری امنیتی و Error Boundary | متوسط | هیچ `ErrorBoundary`، ثبت رویدادهای خطای کلاینت (مثل Sentry) یا مانیتورینگ خطای بارگذاری `operator.glb` وجود ندارد و خطاها (`realisticOperator.ts:377`, `assetPreloader.ts:90`, `InteractiveLocationCard.tsx:29`) بی‌صدا سرکوب می‌شوند. |
| **A10: SSRF (Server-Side Request Forgery)** | موضوعیت ندارد (فاقد سرور و Fetch سروری) | موضوعیت ندارد | سرور بک‌اند یا پروکسی URL سمت سرور وجود ندارد تا مهاجم بتواند سرور را به ارسال درخواست به شبکه داخلی وادار کند. |

---

### ۲. بررسی تفصیلی تمام محورهای ۲۲گانه امنیتی

#### ۲.۱. نبود کامل Security Headerها و سیاست CSP (`Security Misconfiguration` — `مشکل قطعی` / `ریسک بالقوه`)
- **شواهد:** خروجی `curl -sS -I http://127.0.0.1:3000/` فقط هدرهای `Vary: Origin`, `Content-Type: text/html`, `Cache-Control: no-cache`, `Etag` را برمی‌گرداند. در مخزن هیچ فایل تنظیمات میزبان (`vercel.json`, `netlify.toml`, `_headers`, `nginx.conf`) برای تزریق `Content-Security-Policy`، `X-Frame-Options` (یا `frame-ancestors`)، `X-Content-Type-Options: nosniff`، `Strict-Transport-Security`، `Referrer-Policy` و `Permissions-Policy` وجود ندارد.
- **سناریوی سوءاستفاده (توضیحی):** در نبود `X-Frame-Options` / `CSP frame-ancestors`، سایت می‌تواند داخل یک `<iframe>` در صفحه شخص ثالث بارگذاری شود و در سناریوی Clickjacking کاربر به‌جای تعامل عادی با دکمه‌های صحنه یا لینک‌ها به کلیک ناخواسته هدایت شود. همچنین نبود `CSP` باعث می‌شود در صورت بروز هرگونه تزریق اسکریپت در آینده یا تغییر مسیر توسط افزونه‌های مخرب/شبکه ناامن، مرورگر محدودیتی برای اجرای اسکریپت‌های ناشناس نداشته باشد.
- **اصلاح پیشنهادی:** افزودن هدرهای استاندارد امنیتی در پیکربندی سرور استقرار (با `frame-ancestors 'none'`، `X-Content-Type-Options: nosniff`، `Referrer-Policy: strict-origin-when-cross-origin`، `Permissions-Policy` محدودکننده دوربین/میکروفون/مکان‌یابی، و `CSP` سخت‌گیرانه سازگار با فونت‌ها و بافت‌های `blob:`/`data:` WebGL).

#### ۲.۲. پیکربندی `allowedHosts: true` و دسترسی عمومی به فایل‌های پروژه در محیط توسعه (`Broken Access Control` / `Misconfiguration` — `ریسک بالقوه`)
- **شواهد:**
  - `vite.config.ts:49`: تنظیم `allowedHosts: true` بررسی هدر `Host` را در سرور Vite غیرفعال کرده است.
  - در بررسی زنده روی سرور توسعه (`127.0.0.1:3000`)، درخواست‌های مستقیم به `/package.json`، `/Info.md`، `/report.md` و `/src/App.tsx` همگی وضعیت `200 OK` برگرداندند (فقط `/.env.example` با `403 Forbidden` مسدود شد). هرچند در خروجی تولید `dist/` این فایل‌ها کپی نمی‌شوند (`ls -la dist/` تنها شامل `assets/`، `models/`، `src/assets/` و `index.html` بدون فایل‌های `.map` است).
- **سناریوی سوءاستفاده (توضیحی):** اگر سرور توسعه Vite به‌اشتباه در محیطی خارج از ایزوله‌سازی پلتفرم یا با نام دامنه غیرمجاز در دسترس قرار گیرد، غیرفعال بودن اعتبارسنجی `Host` خطر حملات **DNS Rebinding** را فعال می‌کند؛ در این سناریو یک وب‌سایت بیرونی با دستکاری DNS می‌تواند مرورگر قربانی را وادار به خواندن فایل‌های محلی سورس‌کد یا گزارش‌های ممیزی از سرور توسعه کند. همچنین اگر مدیر سیستم به‌اشتباه ریشه مخزن را به‌جای پوشه `dist/` روی وب‌سرور عمومی سرو کند، فایل‌های داخلی مخزن (مثل `report.md` و `package.json`) افشا می‌شوند.
- **اصلاح پیشنهادی:** در محیط تولید **صرفاً پوشه `dist/`** از طریق وب‌سرور استاتیک سرو شود، هرگز `vite` به‌عنوان سرور عمومی تولید استفاده نشود، و برای تست‌های محلی دامنه‌های مجاز صریح جایگزین `allowedHosts: true` گردند (در صورت عدم نیاز زیرساخت پیش‌نمایش).

#### ۲.۳. یکپارچگی نرم‌افزار و زنجیره تامین (`Software & Data Integrity` / `Vulnerable Components` — `ریسک بالقوه`)
- **شواهد:**
  - `index.html:50-55`: لود استایل فونت‌ها از `https://fonts.googleapis.com` و `https://fonts.gstatic.com` بدون `integrity` (SRI)؛ هرچند Google Fonts به‌صورت فنی برای CSS پویا از SRI پشتیبانی نمی‌کند، اما اتصال به سرور خارجی، IP و متادیتای بازدیدکنندگان اروپایی را در زمان لود به سرور شخص ثالث ارسال می‌کند (نکته انطباق GDPR/AVG در آلمان و هلند).
  - `vite.config.ts:16-29`: پلاگین `copy-unbundled-src-assets` فایل‌های `src/assets/` را بدون Hash یکپارچگی محتوا در `dist/src/assets/` کپی می‌کند.
  - `package.json:14,18,19,34,36`: نصب بودن ۵ پکیج غیرضروری (`express@4.22.3`, `@google/genai@2.32.0`, `dotenv`, `tsx@4.23.16`, `@types/express`) با وجود `No vulnerabilities found` در `bun audit`.
- **سناریوی سوءاستفاده (توضیحی):** هر کتابخانه اضافی در `node_modules` یک مسیر بالقوه برای حملات زنجیره تامین (Supply Chain Attack) در نصب‌های آتی یا اسکریپت‌های `postinstall` ایجاد می‌کند. همچنین وابستگی به CDN فونت خارجی بدون میزبانی محلی (Self-hosting)، ریسک در دسترس نبودن یا تغییر غیرمنتظره استایل خارجی و انتقال داده ترافیکی کاربران به شخص ثالث را به‌همراه دارد.

#### ۲.۴. طراحی ناامن و نقض یکپارچگی ورودی‌ها در فرم‌ها (`Insecure Design` & `Injection` Readiness — `مشکل قطعی`)
- **شواهد:**
  - `HomePage.tsx:65-76, 312-322`، `AboutPage.tsx:27-39, 293-345`، `ProductReleaseDossierCard.tsx:37-47`: هیچ‌کدام `maxLength`، پاک‌سازی کاراکترهای کنترلی (`\r`/`\n`) یا محافظت ضداسپم و Rate Limit ندارند و پیام موفقیت ساختگی نمایش می‌دهند.
- **سناریوی سوءاستفاده (توضیحی):** هنگامی که این فرم‌ها بدون تغییر به یک سرویس ارسال ایمیل بک‌اند متصل شوند، یک کاربر یا ربات خودکار می‌تواند: (۱) با ارسال انبوه درخواست بدون محدودیت نرخ، سهمیه سرویس ایمیل را مصرف کرده یا صندوق تیم پشتیبانی را با اسپم اشباع کند (Mail Bombing / DoS)، (۲) مقادیر بسیار بزرگ (`message` چند مگابایتی) ارسال کند که باعث خطای حافظه یا سرریز ستون دیتابیس شود، و (۳) در صورت قرارگرفتن مستقیم مقدار `name` یا `email` در سرآیندهای ایمیل (مثل `Reply-To` یا `Subject`) بدون حذف کاراکترهای خط جدید، حمله **Email Header Injection** انجام دهد.

#### ۲.۵. وضعیت سایر محورهای امنیتی ۲۲گانه (بررسی شواهد و تحلیل ریسک)

| محور امنیتی درخواستی | وضعیت واقعی در کد | تحلیل شواهد و سناریوی ریسک توضیحی |
|---|---|---|
| **XSS (Cross-Site Scripting)** | `تایید‌شده` (بدون یافته فعال) | کل کامپوننت‌ها از JSX استاندارد React استفاده می‌کنند که متون را به‌صورت خودکار Escape می‌کند؛ هیچ `dangerouslySetInnerHTML`، `innerHTML`، `eval()` یا تولید HTML خام در پروژه نیست. |
| **SQL Injection و سایر تزریق‌ها** | موضوعیت ندارد (فاقد DB/Shell) | هیچ موتور دیتابیس، ORM یا اجرای دستور سیستمی (`child_process`) در پروژه وجود ندارد. |
| **CSRF (Cross-Site Request Forgery)** | موضوعیت محدود (فاقد Session/Cookie و Endpoint) | در نبود کوکی احراز هویت و Endpoint تغییردهنده وضعیت، بردار کلاسیک CSRF فعال نیست. در صورت راه‌اندازی بک‌اند در آینده و استفاده از Cookie، توکن CSRF و `SameSite=Lax/Strict` یا ارسال فقط از طریق JSON API با بررسی Origin الزامی است. |
| **افشای Secret و فایل‌های `.env`** | `تایید‌شده` (فاقد Secret) / تناقض پیکربندی | هیچ فایل `.env` واقعی در مخزن نیست و هیچ کلید واقعی (`AIza...`، `sk-...`، `ghp_...`) در کد وجود ندارد. فقط `.env.example` مقادیر نمونه بلااستفاده (`MY_GEMINI_API_KEY`, `MY_APP_URL`) و `metadata.json:5` قابلیت غیرمصرفی `SERVER_SIDE_GEMINI_API` دارد. همچنین اطلاعات تماس `AboutPage.tsx` و `Footer.tsx` (`waveiot.tech@gmail.com`، شماره تلفن، KvK/BTW) عمداً عمومی هستند ولی ایمیل `@gmail.com` در معرض جمع‌آوری ربات‌های اسپم است. |
| **HTTPS، HSTS و تنظیمات Cookie** | فاقد Cookie؛ نبود پیکربندی HTTPS/HSTS در مخزن | هیچ کوکی‌ای در کلاینت یا سرور ست نمی‌شود (بنابراین آسیب‌پذیری `Secure`/`HttpOnly`/`SameSite` روی کوکی فعلی وجود ندارد). اما اجبار HTTPS و هدر `Strict-Transport-Security` به پیکربندی میزبان تولید واگذار شده است و در کد/کانفیگ مخزن تنظیم نشده‌اند. |
| **سیاست CORS** | فاقد API بک‌اند | درخواست‌های `fetch` فقط به همان مبدا (`/models/operator.glb`) ارسال می‌شوند و API سروری برای پیکربندی `Access-Control-Allow-Origin` وجود ندارد. در صورت ساخت API فرم، CORS باید صریحاً به دامنه اصلی سایت محدود شود (نه `*`). |
| **اعتبارسنجی Redirectها و URLهای ورودی** | `تایید‌شده` (امن در کد فعلی) | مسیریابی در `App.tsx:16-23` با لیست سفید ثابت (`'home' \| 'product' \| 'about'`) انجام می‌شود و از هیچ پارامتر `?redirect=` یا `?next=` برای هدایت کاربر استفاده نمی‌شود؛ لینک‌های خارجی نقشه در `InteractiveLocationCard.tsx:85,170` ثابت و دارای `rel="noopener noreferrer"` هستند (بدون امکان Open Redirect). |
| **امنیت آپلود و دانلود فایل** | آپلود ندارد؛ دانلود استاتیک ایمن | هیچ قابلیت آپلود فایلی وجود ندارد. دانلود سمت کلاینت نیز صرفاً فایل ثابت `/models/operator.glb` و تصاویر داخلی هستند. |
| **ضعف Auth، ثبت‌نام، ورود، Reset Password و نقش‌ها (RBAC)** | موضوعیت ندارد (فاقد حساب کاربری) | سایت تماماً عمومی است؛ هیچ صفحه ورود، ثبت‌نام، توکن بازیابی یا تفکیک نقش وجود ندارد. |

### ۳. موارد بررسی‌نشده و نیازمند ارزیابی در زیرساخت تولید (`مورد بررسی‌نشده`)

1. **پیکربندی TLS/HTTPS، هدرهای واقعی CDN/Proxy و WAF در محیط تولید:** چون مخزن فاقد فایل تنظیمات سرور تولید است و تست نفوذ یا اسکن روی دامنه‌های زنده خارجی مجاز و ممکن نبود، وضعیت واقعی `HSTS`، نسخه TLS، `CSP` اعمال‌شده توسط میزبان (مثل Cloud Run/Nginx/Cloudflare) و مقاومت در برابر اسپم/DDoS لایه لبه بررسی نشده‌اند.
2. **اسکن پویا (DAST) روی محیط واقعی پس از اتصال فرم‌ها:** تا زمانی که Endpoint واقعی برای فرم‌های خبرنامه و تماس ساخته نشود، تست عملی نرخ درخواست، CORS پاسخ‌های API و پیکربندی کوکی/CSRF قابل اجرا نیست.

---

## فاز ۶ — ممیزی Responsive و موبایل (`320px` تا `1920px`)

> **شفافیت روش بررسی (عدم اجرای تست مرورگر واقعی):** در محیط ممیزی فعلی مرورگر Headless (Chromium / Google Chrome / Playwright) نصب نبود (`which chromium google-chrome playwright` بدون نتیجه)؛ بنابراین **تست رندر واقعی پیکسلی در مرورگر روی ویوپورت‌های فیزیکی یا شبیه‌ساز انجام نشده است**. تمامی یافته‌های این بخش با دقت مهندسی و بر پایه تحلیل مستقیم ساختار DOM، کلاس‌های Tailwind CSS v4 (نقاط شکست پیش‌فرض `sm: 640px`، `md: 768px`، `lg: 1024px`، `xl: 1280px`)، اندازه متن‌ها، پراپرتی‌های `overflow`/`whitespace-nowrap`/`min-w-0`، ارتفاع‌ها (`100svh`) و الگوی لمسی کد استخراج شده‌اند.

### ۱. ارزیابی در عرض‌های مرجع استاندارد

| رده عرض صفحه | عرض‌های بررسی‌شده | وضعیت کلی چیدمان | نکات کلیدی مشاهده‌شده در کد |
|---|---|---|---|
| **موبایل کوچک** | `320px` | `مشکل قطعی` (تراکم و کلیپ‌شدن) | فضای مفید درون کارت‌ها با padding دوطرفه به `224px–288px` می‌رسد: در `OpticalAsciiTiles.tsx:274,289` سه دکمه `whitespace-nowrap` بدون `flex-wrap` از عرض کادر بیرون زده و دکمه سوم کلیپ می‌شود؛ در `ProductPage.tsx:107` دکمه طولانی `PrecisionButton` با `whitespace-nowrap` (`Explore Interactive 3D on Home` / `Bekijk interactieve 3D op Home`) در `320px` لبه کادر را تحت فشار می‌گذارد یا سرریز می‌دهد. همچنین شبکه ۲ستونه پیش‌تنظیم دوربین در `EyeTrackerScene.tsx:3447` با `whitespace-nowrap` روی برچسب‌های طولانی (به‌ویژه هلندی) بسیار تنگ است. |
| **موبایل استاندارد و بزرگ** | `375px`, `390px`, `430px` | `نسبتاً خوب` + `ریسک لمسی و Safe Area` | گریدها تک‌ستونه (`grid-cols-1`) و مرتب هستند؛ تصاویر Hero با `object-[74%_42%]` / `object-[66%_42%]` / `object-[58%_35%]` برای کادر عمودی تنظیم شده‌اند؛ صحنه 3D قفل پیش‌فرض با `touchAction: 'pan-y'` و باز/قفل با دابل‌تپ مانع گیر افتادن اسکرول صفحه می‌شود. اما دکمه‌های متعدد کنترلی ارتفاع زیر `44px` دارند و پشتیبانی صریح از `viewport-fit=cover` و `env(safe-area-inset-*)` وجود ندارد. |
| **تبلت عمودی و افقی** | `768px` (`md`), `1024px` (`lg`) | `خوب در 768px` / `ریسک تراکم در 1024px` | در `768px` ناوبری دسکتاپ فعال می‌شود و کامپوننت‌های سنگین (`EngineeringAccordion` و `TeamScrollGallery`) همچنان در نمای موبایل/تبلت تمیز باقی می‌مانند (`lg:hidden`). در `1024px` ناگهان پنل‌های افقی آکاردئون ۶فصلی (`EngineeringAccordion.tsx:59` با `h-[470px]`) فعال می‌شوند که عرض هر ستون بسته به `~107px` و ستون باز به `~364px` محدود می‌شود و برای متون بلندتر هلندی فضای عمودی/افقی تنگی دارد. |
| **لپ‌تاپ و دسکتاپ عریض** | `1280px`, `1440px`, `1920px` | `عالی و متعادل` | کانتینرهای محتوا با `max-w-[1200px]` خطوط متن خوانا (`max-w-xl`/`max-w-2xl`) را حفظ می‌کنند، در حالی که Heroها، نوار `KinematicMarquee`، صحنه 3D (`h-[calc(100svh-4rem)]`) و پس‌زمینه `TeamScrollGallery` تمام عرض `1920px` را به‌خوبی پر می‌کنند. |

---

### ۲. وضعیت تفکیکی هر صفحه در موبایل، تبلت و دسکتاپ

#### ۲.۱. المان‌های مشترک (`Header`, `Footer`, `EyeTrackingLoader`, `KinematicMarquee`)
- **موبایل (`320px–430px`):**
  - هدر ثابت `h-16` (`Header.tsx:64-71`) شامل لوگو و دکمه همبرگر `40×40px` است و با اسکرول از شفاف به سفید تغییر می‌کند.
  - منوی کشویی موبایل (`Header.tsx:217-290`) با `Escape` و کلیک پس‌زمینه بسته می‌شود، اما **نقص‌های ریسپانسیو دارد**: (۱) اسکرول بدنه (`body`) هنگام باز بودن منو قفل نمی‌شود؛ (۲) خود منو فاقد `max-h-[calc(100svh-4rem)] overflow-y-auto` است، بنابراین در حالت افقی موبایل (`landscape` با ارتفاع `~360px`) بخش انتخابگر زبان پایین منو ممکن است از صفحه بیرون بماند؛ (۳) دکمه‌های `EN`/`NL` داخل منو (`py-1`) ارتفاعی حدود `26px` دارند (کمتر از استاندارد لمسی `44px`).
  - فوتر (`Footer.tsx:36-76`): لینک‌های صفحه به صورت `<button>` بدون padding عمودی (`~20px` ارتفاع) پیاده شده‌اند که لمس دقیق آن‌ها در موبایل دشوار است و در `320px` فاصله افقی لمسی کمی دارند.
  - لودر (`EyeTrackingLoader.tsx:28,44`): کادر هاله نوری `w-[420px] h-[420px]` درون والد `overflow-hidden` قرار گرفته که مانع ایجاد اسکرول افقی می‌شود؛ اما متن و نوار پیشرفت `max-w-xs` در `320px` به‌خوبی جا می‌گیرند.
- **تبلت (`768px`, `1024px`):** در `768px` (`md`) نوار ناوبری دسکتاپ (`Home`, `Product`, `About Us` + سوئیچر `EN`/`NL`) بدون شکستن خط (`whitespace-nowrap`) و با فضای کافی رندر می‌شود.
- **دسکتاپ (`1280px–1920px`):** هدر تک‌خطی سه‌قسمتی تمیز و ثابت تا عرض `1200px` وسط‌چین می‌شود؛ خط پیشرفت اسکرول ۲پیکسلی (`Header.tsx:204-213`) در کل عرض ویوپورت بدون overflow اجرا می‌گردد.

#### ۲.۲. صفحه خانه (`HomePage.tsx` + `HeroInteractiveEye.tsx` + `EyeTrackerScene.tsx` + `OpticalAsciiTiles.tsx` + `EngineeringAccordion.tsx`)
- **موبایل (`320px–430px`):**
  - **Hero (`HomePage.tsx:81-155`):** از `min-h-[100svh]` استفاده شده (جلوگیری از بریده‌شدن روی مرورگرهای مدرن موبایل) و `HeroInteractiveEye` با عرض `max-w-[330px]` و SVG `250×195px` زیر دکمه‌های CTA می‌آید. **نکته:** `HomePage.tsx:79` فاقد `overflow-x-clip` است و در نمایشگرهای کوتاه قدیمی (`iPhone SE 320×568`) مجموع متن + CTA + باکس دوربین `2D` از یک صفحه بلندتر می‌شود و کاربر برای دیدن دوربین باید کمی اسکرول کند. همچنین در `HeroInteractiveEye.tsx:240-241` واکنش hover فقط مخصوص ماوس است و در موبایل با ضربه کار می‌کند اما راهنمای `scroll_down` فقط با اسکرول فعال می‌شود.
  - **صحنه سه‌بعدی (`EyeTrackerScene.tsx:3264-3736`):** ارتفاع بوم در موبایل `h-[calc(100svh-8rem)] min-h-[480px]` است؛ به‌صورت پیش‌فرض قفل است تا اسکرول عمودی صفحه با تک‌انگشت روان انجام شود و با دابل‌تپ وارد حالت چرخش/زوم می‌شود (`touchAction: 'pan-y'` -> `'none'`). **نقص لمسی:** دکمه‌های Pause/Settings، دکمه‌های حالت حرکت (`3513`)، سبک نشانگر (`3577`) و ۲۷ دکمه فید مانیتورها (`3717`) همه ارتفاع `~26px–32px` دارند (زیر حد `44px`)، و هنگام باز کردن پنل تنظیمات ارتفاع بخش به بیش از `1100px` می‌رسد.
  - **کارت‌های ۳ ستونی و `OpticalAsciiTiles.tsx:243-305`:** کارت‌های `pillars` و `tips` به‌درستی `grid-cols-1` می‌شوند. اما در `OpticalAsciiTiles.tsx:274,289` نوار دکمه‌های `Reticle Field` / `Iris Matrix` / `Beam Vectors` با `p-7` و `whitespace-nowrap` بدون `flex-wrap` در `320px` از کادر بیرون زده و انتهای آن توسط `overflow-hidden` بریده می‌شود (`مشکل قطعی`).
  - **آکاردئون مهندسی (`EngineeringAccordion.tsx:169-229`):** نمای موبایل تمیز، تک‌ستونه و بازشو است، اما عنوان فصل روی خط هدر دارای `truncate` است (`خط 191`) که در `320px` باعث بریدگی انتهای عناوین طولانی می‌شود.
  - **فرم خبرنامه (`HomePage.tsx:280-335`):** ورودی ایمیل و دکمه `PrecisionButton` با `flex-col sm:flex-row` زیر هم چیده می‌شوند و تمام عرض را می‌گیرند (خوانا و بدون سرریز).
- **تبلت (`768px`, `1024px`):**
  - در `768px` (`md`): کارت‌های `pillars` و `tips` وارد `md:grid-cols-3` می‌شوند (`~224px` عرض هر کارت که برای ۲-۳ خط متن خواناست)، `OpticalAsciiTiles` فضای کافی دارد و `EngineeringAccordion` همچنان در حالت ردیفی ایمن موبایل است.
  - در `1024px` (`lg`): Hero دو ستونه (`7/5`) و صحنه 3D (`calc(100svh-4rem)`) فعال می‌شوند؛ **اما** آکاردئون افقی `EngineeringAccordion.tsx:59` با ۶ پنل و ارتفاع ثابت `h-[470px]` باز می‌شود که در عرض `960px` مفید، پنل‌های بسته `~107px` عرض دارند و متون بازشده روی ارتفاع `470px` در زبان هلندی فشرده می‌شوند.
- **دسکتاپ (`1280px–1920px`):** چیدمان کامل و متوازن با فونت تیتر `clamp(2.1rem, 4.1vw, 3.6rem)`، صحنه تمام‌عرض `EyeTrackerScene`، آکاردئون ۶ستونه جادار و دسترسی راحت به کل کنترل‌ها با `OrbitControls` و ماوس.

#### ۲.۳. صفحه محصول (`ProductPage.tsx` + `ProductDofBento.tsx` + `HardwareLoupeShowcase.tsx` + `ProductSpecMatrix.tsx` + `ProductReleaseDossierCard.tsx`)
- **موبایل (`320px–430px`):**
  - **Hero (`ProductPage.tsx:38-149`):** عنوان با `clamp(1.95rem, 4vw, 3.55rem)` در موبایل `~31px` خواناست و ۴ کارت آماری در `grid-cols-2 gap-2` با `min-w-0` و `truncate` مرتب هستند (اگرچه مقادیر خیلی بلند ممکن است کوتاه شوند). **نقص قطعی در `320px`:** دکمه `PrecisionButton` با `whitespace-nowrap` (`Explore Interactive 3D on Home` / `Bekijk interactieve 3D op Home` در `خط 102-108`) در عرض `288px` داخلی `320px` سرریز یا فشار عرضی ایجاد می‌کند (اگرچه `overflow-x-clip` روی ریشه صفحه `خط 36` از ایجاد اسکرول کل صفحه جلوگیری می‌کند، خود دکمه از کادر می‌زند بیرون).
  - **ویجت‌های `ProductDofBento.tsx:129-216`:** اسلایدر محور X (`touch-none` با ورودی range شفاف روی کل عرض `h-11 = 44px`) و پد گیمبال ۲محوره (`touch-none` + `onPointerDown/Move`) در لمس کار می‌کنند؛ البته چون `touch-none` فعال است لمس روی کادر مشکی صفحه را اسکرول نمی‌کند (قابل قبول برای کنترل تعاملی کوچک).
  - **ماتریس مشخصات (`ProductSpecMatrix.tsx:246-306`):** به‌جای `<table>` عریض از گرید ریسپانسیو `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4` استفاده شده که صفر ریسک سرریز جدول در موبایل دارد! اما تعامل `Move cursor across ASCII field` (`خط 238`) در موبایل کاربرد ندارد و کادر بالای کارت (`188`) فقط در تپ کار می‌کند.
  - **`HardwareLoupeShowcase.tsx` و `ProductReleaseDossierCard.tsx`:** به‌دلیل حذف تصویر/ذره بین و حذف `<form>`، بخش‌های اصلی محصول در همه عرض‌ها ناقص‌اند (توضیح‌داده‌شده در فاز ۲).
- **تبلت (`768px`, `1024px`):** در `768px` کارت‌های گیمبال/ریل ۲ستونه (`md:grid-cols-2`) و کارت‌های مشخصات ۲ستونه (`sm:grid-cols-2`) هستند که تناسب خوبی دارند. در `1024px` ستون توضیحات سمت چپ `ProductDofBento` کنار ۲ کارت (`lg:col-span-4` / `lg:col-span-8`) و ۴ کارت مشخصات (`lg:grid-cols-4`) به‌طور تمیز قرار می‌گیرند.
- **دسکتاپ (`1280px–1920px`):** هدر با پارالاکس ماوس (`ProductPage.tsx:39-63` — روی دسکتاپ فعال است ولی روی موبایل عملاً بی‌اثر است)، بنچمارک سه‌ستونه و ۴ کارت مشخصات با حداکثر عرض `1200px` بدون شکستگی رندر می‌شوند.

#### ۲.۴. صفحه درباره ما (`AboutPage.tsx` + `TeamScrollGallery.tsx` + `InteractiveLocationCard.tsx`)
- **موبایل (`320px–430px`):**
  - **Hero (`AboutPage.tsx:84-91`):** دکمه اسکرول به پایین (`ChevronDown`) با کلاس `hidden sm:inline-flex` در تمام عرض‌های موبایل (`< 640px`) **مخفی شده** در حالی که در صفحات Home و Product نمایش داده می‌شود (`ناهمخوانی تجربه موبایل`).
  - **گالری تیم (`TeamScrollGallery.tsx:353-436`):** در موبایل نمای `lg:hidden` به‌درستی فعال می‌شود و یک کارت بزرگ بالای ۴ تصویر بندانگشتی (`grid-cols-4`) قرار می‌دهد؛ نام‌های کوتاه در `320px` (`~66px` عرض هر تامبنیل) با `truncate` جا می‌گیرند و دکمه‌های قبلی/بعدی بالا `44×44px` (`w-11 h-11`) اندازه لمسی ایده‌آل دارند.
  - **نقشه و فرم تماس (`AboutPage.tsx:204-363` & `InteractiveLocationCard.tsx`):** نقشه با دکمه‌های `Studio Map` / `HQ Building` و کپی آدرس `flex-wrap` دارد (بدون سرریز افقی، هرچند دکمه‌های `py-1` کوچک هستند) و فرم ۳فیلدی به‌صورت تک‌ستونه خوانا است. صفحه `AboutPage.tsx:46` فاقد `overflow-x-clip` است.
- **تبلت (`768px`, `1024px`):** در `768px` آمار شرکت (`sm:grid-cols-3`) و اصول طراحی (`md:grid-cols-3`) ۳ستونه می‌شوند و `TeamScrollGallery` همچنان در نمای کارت + داک ۴تایی باقی می‌ماند (با تصویر `aspect-[16/10]`). در `1024px` گالری عمودی ۴پنلی تیم (`lg:flex h-[500px]`) و شبکه ۲ستونه تماس/فرم (`lg:col-span-5` / `lg:col-span-7`) فعال می‌شوند.
- **دسکتاپ (`1280px–1920px`):** چیدمان کامل داستان شرکت + تصاویر HQ و استودیو (`7/5`)، گالری ۴ستونه بازشو تیم (`h-[530px]` در `xl`) با نشانگر نوری ماوس، و فرم ۲ستونه با تناسب مناسب در `max-w-[1200px]`.

---

### ۳. جمع‌بندی چک‌لیست ۱۲گانه Responsive و موبایل

1. **Horizontal Overflow:** ریسک سرریز و برش در `320px` درون `OpticalAsciiTiles.tsx:274` (نوار دکمه‌های بدون wrap) و `ProductPage.tsx:102-108` (`PrecisionButton` با `whitespace-nowrap`)؛ نبود `overflow-x-clip` در `HomePage.tsx:79` و `AboutPage.tsx:46`.
2. **شکستن Layout و Grid:** گریدها تا `375px` به‌خوبی تک‌ستونه می‌شوند؛ تنها در `320px` (۲ستونه دوربین در `EyeTrackerScene.tsx:3447`) و `1024px` (۶ستون افقی `EngineeringAccordion.tsx:59`) تراکم عرضی وجود دارد.
3. **اندازه و فاصله عناصر تعاملی:** با وجود دکمه‌های `44px` در Hero و `TeamScrollGallery`، دکمه‌های زبان منوی موبایل (`26px`), لینک‌های فوتر (`~20px`), کنترل‌های `EyeTrackerScene` (`26–32px`), دکمه‌های `OpticalAsciiTiles` (`~30px`) و سوئیچ نقشه (`~24px`) زیر حداقل استاندارد لمسی `44×44px` هستند.
4. **خوانایی متن و اندازه فونت:** استفاده از `clamp(...)` برای تیترهای Hero (`~31–34px` در موبایل تا `57px` در دسکتاپ) عالی است، ولی متون فرعی `text-[10px]` و `text-[11px]` در کارت‌ها، تله‌متری 3D و دکمه‌های مانیتور روی موبایل کوچک ریز هستند (`< 12px`).
5. **Navigation موبایل و منوی همبرگری:** منوی همبرگری پیاده‌سازی شده و `Escape` را می‌بندد، اما فاقد Body Scroll Lock، Focus Trap و `overflow-y-auto` برای حالت افقی موبایل است.
6. **تصاویر و Mediaهای Responsive:** `object-position` در Heroها برای موبایل بهینه شده و `<table>` عریض وجود ندارد؛ ولی `ResilientImage` فاقد `srcSet`/`sizes` است و فایل سنگین دسکتاپ برای موبایل هم ارسال می‌شود.
7. **فرم‌ها و جدول‌های عریض:** فرم‌ها کاملاً تک‌ستونه در موبایل (`w-full`) و بدون اسکرول افقی هستند؛ جدول مشخصات به کارت‌های ریسپانسیو تبدیل شده (مثبت).
8. **Modal، Dropdown، Tooltip و Drawer:** فقط کشوی منوی موبایل، پنل کشویی تنظیمات 3D و لودر تمام‌صفحه وجود دارند؛ هیچ Tooltip وابسته به Hover برای اطلاعات حیاتی صفحه استفاده نشده، به‌جز راهنمای تعاملی `Move cursor across ASCII field` در `ProductSpecMatrix.tsx:238` که در موبایل بی‌معناست.
9. **فاصله از لبه و Safe Area موبایل:** فاصله کناره‌های صفحه (`px-4`/`px-5` = `16px–20px` در موبایل، `sm:px-8` = `32px` در تبلت/دسکتاپ) مناسب است؛ **اما `viewport-fit=cover` و `env(safe-area-inset-*)` برای ناچ و نوار پایین آیفون پیاده‌سازی نشده‌اند**.
10. **رفتار Touch:** قفل هوشمند صحنه 3D با دابل‌تپ و `touchAction: 'pan-y'` (`EyeTrackerScene.tsx:3321-3395`) از تله اسکرول جلوگیری می‌کند و اسلایدر `ProductDofBento` دارای `touch-none` + ارتفاع `44px` است.
11. **تغییر ترتیب یا پنهان شدن ناخواسته محتوا:** دکمه اسکرول Hero در `AboutPage.tsx:87` روی موبایل عمداً با `hidden sm:inline-flex` حذف شده؛ دکمه ۳خطی `OpticalAsciiTiles` روی `320px` بریده می‌شود؛ در `TeamScrollGallery` عنوان/نقش به‌جای ۴ پنل هم‌زمان به ۱ کارت + ۴ تامبنیل تبدیل می‌شود (طراحی آگاهانه و تمیز).
12. **تفاوت تجربه موبایل و دسکتاپ:** پارالاکس موس Hero در `ProductPage`، هاله نشانگر روی کارت‌ها (`SpotlightCard`, `TeamScrollGallery`) و کنترل گیمبال `ProductDofBento` (`onPointerMove`) و `OpticalAsciiTiles` برای اشاره مداوم ماوس طراحی شده‌اند و روی لمس موبایل اثر پویا ندارند (برچسب‌های راهنما همچنان روی موبایل می‌گویند `"Move cursor..."`).

---

## فاز ۸ — ممیزی SEO و دیده‌شدن در موتورهای جست‌وجو

> **صراحت روش‌شناختی (عدم ادعای رتبه یا ایندکس واقعی):** در این ممیزی به ابزارهای زنده مانند Google Search Console، Google Analytics/GA4، لاگ خزنده‌های سرور (Server Crawl Logs) یا داده‌های CrUX/Search واقعی دسترسی وجود ندارد؛ بنابراین **هیچ ادعایی درباره رتبه فعلی گوگل، میزان ترافیک ارگانیک یا وضعیت ایندکس واقعی صفحات در موتورهای جست‌وجو مطرح نمی‌شود**. تمام یافته‌های زیر صرفاً بر پایه بررسی سورس‌کد، خروجی ساخت (`dist/index.html`) و پاسخ‌های HTTP محیط محلی (`http://127.0.0.1:3000`) ثبت شده‌اند.

### ۱) جمع‌بندی وضعیت کلان SEO
اگرچه برخی عناصر پایه در `index.html` قرار داده شده‌اند، وب‌سایت در وضعیت فعلی برای دیده‌شدن ارگانیک در موتورهای جست‌وجو **به‌شدت محدود و غیرآماده** است. استفاده از **Hash Routing** (`#home`، `#product`، `#about`) همراه با رندر تمام‌سمت-کلاینت (`<div id="root"></div>`)، نبود تگ `<a>` برای ناوبری داخلی، نبود `robots.txt` و `sitemap.xml`، نبود `canonical` و `hreflang` برای نسخه هلندی (`nl`)، و پاسخ‌دهی `200 OK` با HTML کامل اپلیکیشن برای مسیرهای ناموجود (Soft-404)، عملاً امکان ایندکس‌شدن مجزا و درستِ صفحات محصول و معرفی شرکت را از خزنده‌ها می‌گیرد.

### ۲) تحلیل جامع ۱۹ محور سئو (با شواهد کد و خروجی)

#### ۱. Title و Meta Description منحصربه‌فرد و مناسب — **[مشکل قطعی]**
- **شواهد:** در `index.html:6-10` و `dist/index.html` تنها یک `<title>WaveloT.tech — Eye-Tracking Optics</title>` و یک `<meta name="description" content="WaveloT.tech — Precision eye-tracking hardware and optical calibration in Wave Blue and Dawn Ash.">` استاتیک تعریف شده است.
- **نقص:** در `src/App.tsx` و هیچ‌یک از صفحات (`HomePage.tsx`، `ProductPage.tsx`، `AboutPage.tsx`) هنگام تغییر صفحه یا تغییر زبان به هلندی (`nl`)، مقدار `document.title` و `<meta name="description">` به‌روزرسانی نمی‌شود. علاوه بر این، عبارت `"in Wave Blue and Dawn Ash"` بیشتر رنگ‌بندی طراحی (Design Palette) را توصیف می‌کند تا ارزش پیشنهادی محصول برای کاربر جست‌وجوگر.

#### ۲. Heading Structure و ترتیب H1 تا H6 — **[مشکل قطعی]**
- **نکات مثبت:** هر سه صفحه دقیقاً یک تگ `<h1>` دارند (`HomePage.tsx:109`، `ProductPage.tsx:90`، `AboutPage.tsx:73`) و در `AboutPage.tsx` سلسله‌مراتب `h1 -> h2 -> h3` رعایت شده است (`73 -> 115 -> 151`, `166 -> 177`, `TeamScrollGallery.tsx:119 -> 293/382`, `208`).
- **نقص سلسله‌مراتب در صفحه اصلی:** در `HomePage.tsx` پس از `<h1>` و ستون‌های `<h2>` (`line 201`)، سکشن بعدی مستقیماً کامپوننت `OpticalAsciiTiles` را رندر می‌کند که بدون داشتن `<h2>` والد، مستقیم با `<h3>` (`OpticalAsciiTiles.tsx:262`) آغاز می‌شود و سپس سکشن‌های بعدی `<h2>` دارند (`HomePage.tsx:231, 254, 282`).
- **نقص سلسله‌مراتب در صفحه محصول:** در `ProductPage.tsx` پس از `<h1>`، `ProductDofBento` دارای `<h2>` (`line 61`) و دو `<h3>` (`lines 109, 174`) است؛ اما `<section>` جداگانه بعدی مستقیماً `HardwareLoupeShowcase` را با `<h3>` (`line 425`) بدون هیچ `<h2>` بالادستی رندر می‌کند و پس از آن `ProductSpecMatrix` (`line 174`) و `ProductReleaseDossierCard` (`line 92`) با `<h2>` می‌آیند.

#### ۳. URLهای خوانا و Canonical — **[مشکل قطعی]**
- **Hash Routing:** مسیریابی در `src/App.tsx:16-23, 89-95` کاملاً متکی بر فرگمنت URL است (`/#home`، `/#product`، `/#about`). موتورهای جست‌وجو بخش پس از `#` را در URL استاندارد نادیده می‌گیرند؛ بنابراین صفحات محصول و درباره ما هیچ URL خوانا و مجزایی مانند `/product`، `/about` یا `/nl/product` ندارند.
- **نبود Canonical:** در `index.html` و کل کد، هیچ تگ `<link rel="canonical" ...>` وجود ندارد که ریسک ایندکس‌شدن پارامترهای مزاحم (مانند `?utm_...` یا تغییر مسیرهای تکراری با و بدون `/`) را بالا می‌برد.

#### ۴. Robots.txt و Sitemap.xml — **[مشکل قطعی]**
- **نبود فایل‌ها:** بررسی `public/` نشان می‌دهد هیچ فایل `robots.txt` و `sitemap.xml` وجود ندارد (`robots.txt` و `sitemap.xml` هنگام درخواست `http://127.0.0.1:3000/robots.txt` و `/sitemap.xml` به‌جای فایل متنی/XML، پاسخ `200 OK` با `text/html` شامل HTML صفحه اصلی را برمی‌گردانند!). این رفتار در محیط تولید برای خزنده‌ها سردرگمی و خطای تجزیه Sitemap ایجاد می‌کند.

#### ۵. Indexability و مشکلات Crawl — **[مشکل قطعی]**
- چون تمام جابه‌جایی‌های صفحات از طریق Hash و تابع کلیک جاوااسکریپتی انجام می‌شود و خود سند `dist/index.html` خالی از متن است، خزنده‌هایی که جاوااسکریپت را کامل اجرا نمی‌کنند یا مسیرهای مجزا را از `<a href>` کشف می‌کنند، فقط صفحه اصلی اولیه را می‌بینند.
- نبود `favicon.ico` / `<link rel="icon">` و `manifest.webmanifest` در `index.html` نیز روی نمایش برند در نتایج جست‌وجو (SERP Site Icon) اثر منفی دارد.

#### ۶. Meta Robots و جلوگیری ناخواسته از Index — **[سالم با ریسک کنترلی]**
- هیچ تگ `<meta name="robots" content="noindex">` یا هدر `X-Robots-Tag: noindex` در کد دیده نمی‌شود؛ بنابراین مانع تعمدی برای ایندکس وجود ندارد، اما در محیط‌های Staging/Preview بدون احراز هویت باید حین استقرار کنترل شود تا نسخه آزمایشی ایندکس نشود.

#### ۷. Open Graph و Twitter/X Cards — **[مشکل قطعی]**
- در `index.html:11-17` تنها `og:title`، `og:description`، `og:type="website"` و `twitter:card="summary_large_image"` وجود دارد.
- **نواقص بحرانی اشتراک‌گذاری:** تگ‌های **`og:image`** (الزامی برای نمایش کارت تصویری)، **`og:url`**، **`og:site_name`**، **`og:locale`** (`en_US` / `nl_NL`)، و تگ‌های **`twitter:title`**، **`twitter:description`** و **`twitter:image`** کاملاً غایب هستند. با وجود `summary_large_image` بدون `twitter:image`/`og:image`، پیش‌نمایش لینک در شبکه‌های اجتماعی بدون تصویر و ناقص نمایش داده می‌شود. همچنین تمام صفحات روی اشتراک‌گذاری متادیتای یکسان دارند.

#### ۸. Structured Data و Schema.org — **[پیشنهاد بهبود / نقص تجاری]**
- هیچ اسکریپت `type="application/ld+json"` در پروژه وجود ندارد.
- برای این کسب‌وکار سخت‌افزار اپتیک مستقر در هلند، افزودن اسکیماهای **`Organization` / `LocalBusiness`** (با نام `Waveiot.tech B.V.`، آدرس ثبتی Tilburg، مختصات `51.5719, 5.0168`، ایمیل/تلفن و شناسه شرکت)، **`Product`** (برای سامانه پایش چشم ۱۰۰۰ هرتز با نرخ نمونه‌برداری، میدان دید و مشخصات فنی) و **`BreadcrumbList`** می‌تواند نمایش غنی (Rich Results) و شناخت موجودیت (Entity Recognition) برند را تقویت کند.

#### ۹. لینک‌سازی داخلی و خارجی — **[مشکل قطعی]**
- **نبود لینک‌های داخلی قابل خزش:** در `Header.tsx:97, 231` و `Footer.tsx:37` و CTAهای صفحات، تمامی دکمه‌های ناوبری به صفحات دیگر با `<button type="button" onClick={...}>` ساخته شده‌اند، نه `<a href="...">`. گوگل به‌صراحت توصیه می‌کند برای کشف ساختار سایت از لینک‌های استاندارد `<a href>` استفاده شود.
- **لینک‌های خارجی:** تنها لینک‌های `<a href>` واقعی در سایت شامل دو لینک Google Maps (`InteractiveLocationCard.tsx:85, 170` دارای `target="_blank"` و `rel="noopener noreferrer"` مناسب)، `mailto:waveiot.tech@gmail.com` (`AboutPage.tsx:233`) و `tel:+31647200179` (`AboutPage.tsx:245`) است.

#### ۱۰. Broken Link و Redirect Chain — **[ریسک بالقوه / دارایی‌های رهاشده]**
- در کد فعال سایت لینک `<a href>` شکسته وجود ندارد و در ناوبری داخلی ریدایرکت تودرتو دیده نمی‌شود.
- **اما:** فایل `index.html:22, 42, 48` مسیرهایی را به `preload` معرفی کرده که در بیلد `dist/index.html` به فایل‌های اشتباه و بلااستفاده اشاره دارند، و در پوشه `public/assets/aistudio/` و `public/models/` ده‌ها فایل بی‌استفاده یا سنگین (مانند ویدئوی MP4 و PNGهای قدیمی و `eye_anatomy.glb`) بدون لینک باقی مانده‌اند.

#### ۱۱. تصاویر، Alt Text و نام فایل‌ها — **[مشکل قطعی]**
- **Alt Text نادرست:** در `AboutPage.tsx:51` برای تصویر Hero شرکت (`hero_about_tilburg.webp`) از `alt={copy.studioImageAlt}` استفاده شده که به‌اشتباه توضیح نمونه‌های سرامیکی و آلومینیومی استودیو را دارد نه تصویر نمای شرکت/دفتر! در `HomePage.tsx:84` نیز از `alt={copy.heroTitle}` استفاده شده که صرفاً تیتر بازاریابی صفحه است نه توصیف بصری صحنه عکس (`eye-tracking optics mounted on curved workstation monitor`).
- **نام فایل‌های نامناسب سئو:** برخی تصاویر فعال در `public/assets/aistudio/` و فایل‌های دیگر دارای نام‌های مبهم و هَش‌شده بدون کلمه کلیدی هستند؛ به‌ویژه `image_bc0b9034.webp` (در `ProductPage.tsx:20`)، `image_10b8988b.webp`، `image_5e7f0dc8.webp`، `images__93__bae0b21d.webp` و نام‌های دارای Timestamp مانند `home_camera_monitor_top_1797095975580.jpg` و `camera_above_curved_monitor_1797095705748.jpg`. در مقابل، فایل‌هایی مانند `hero_about_tilburg.webp` و `company_hq_tilburg.webp` نام‌گذاری توصیفی و مطلوب دارند.

#### ۱۲. محتوای تکراری، کم‌ارزش یا ناقص — **[مشکل قطعی]**
- **نقص جدی در صفحه محصول (`ProductPage`):** بخش تعاملی `HardwareLoupeShowcase.tsx` (معرفی جزئیات سخت‌افزار از ۴ زاویه) بدون رندر تصویر و تب‌های زاویه باقی مانده و تنها کارت متنی خالی نمایش می‌دهد، و `ProductReleaseDossierCard.tsx` فاقد فرم دریافت دوزیه است. این نقص علاوه بر ضربه به تبدیل کاربر (Conversion)، محتوای صفحه محصول را ناقص جلوه می‌دهد.
- **ناهماهنگی نام برند و متادیتا:** وجود هم‌زمان `WaveloT.tech`، `Waveiot.tech B.V.`، `WAVELO` در بخش‌های مختلف و وجود عنوان قدیمی `"Helder — Product Launch"` در `metadata.json` و `"react-example"` در `package.json` به ثبات معنایی برند آسیب می‌زند.

#### ۱۳. صفحات یتیم (Orphan Pages) و عمق دسترسی صفحات — **[مشکل قطعی از دید خزنده]**
- از دید کاربر تعاملی، عمق دسترسی به هر ۳ صفحه برابر با **۱ کلیک** از هدر و فوتر است و صفحه یتیم قابل مشاهده برای انسان وجود ندارد.
- **اما از دید خزنده HTML/لینک‌محور:** به‌دلیل نبود تگ‌های `<a href>` و `sitemap.xml` و اتکا به Hash URL، صفحات `#product` و `#about` عملاً از گراف لینک‌های قابل خزش حذف (یتیم برای خزنده استاندارد) هستند.

#### ۱۴. نسخه‌های زبان مختلف و `hreflang` — **[مشکل قطعی]**
- پروژه دوزبانه (`en` و `nl`) است، اما انتخاب زبان تنها در State کلاینت (`useState('en')` در `src/App.tsx:29`) ذخیره می‌شود و هر دو زبان دقیقاً زیر یک URL مشترک ارائه می‌شوند.
- تگ `<html lang="en">` در `index.html:2` به‌صورت ثابت انگلیسی است و تنها پس از اجرای جاوااسکریپت در مرورگر (`src/App.tsx:34`) تغییر می‌کند؛ بنابراین خزنده در واکشی اولیه همیشه سند را انگلیسی می‌بیند.
- **هیچ تگ `<link rel="alternate" hreflang="en" ...>`، `hreflang="nl"` و `hreflang="x-default"` وجود ندارد.**
- افزون بر این (مطابق فاز ۲)، در نسخه `nl` همچنان رشته‌های انگلیسی ترجمه‌نشده (مانند برخی بخش‌های `EyeTrackerScene`، `OpticalAsciiTiles`، `ProductSpecMatrix`) دیده می‌شود که کیفیت سئوی زبان هلندی را کاهش می‌دهد.

#### ۱۵. SEO محلی (Local SEO) — **[مشکل قطعی / فرصت ازدست‌رفته]**
- **شواهد مثبت (NAP در محتوای UI):** نام قانونی `Waveiot.tech B.V.`، نشانی `Renkumlaan 117, 5035 EC Tilburg, Netherlands`، تلفن `+31647200179`، شماره ثبت اتاق بازرگانی هلند `KvK: 82284148`، کد مالیاتی `BTW: 862410897B01`، مختصات `51.5719° N, 5.0168° E` و لینک Google Maps در `AboutPage.tsx` و `InteractiveLocationCard.tsx` درج شده‌اند.
- **نواقص سئوی محلی:**
  1. این اطلاعات در قالب داده ساخت‌یافته (`LocalBusiness` JSON-LD) وجود ندارند.
  2. نشانی ایمیل رسمی از دامنه عمومی `waveiot.tech@gmail.com` (`AboutPage.tsx:233`) به‌جای ایمیل تحت دامنه برند (مانند `info@wavelot.tech` یا `hello@waveiot.tech`) استفاده می‌کند که اعتماد حرفه‌ای و محلی را کاهش می‌دهد.
  3. نسخه هلندی URL اختصاصی (`/nl/over-ons` یا مشابه) برای هدف‌گیری جست‌وجوهای محلی هلندی ندارد.

#### ۱۶. رندر محتوای قابل ایندکس برای SPA/SSR — **[مشکل قطعی]**
- **شواهد:** بررسی مستقیم `dist/index.html` نشان می‌دهد درون `<body>` فقط `<div id="root"></div>` و یک `<script type="module">` قرار دارد (۱۰۰٪ Client-Side Rendering). هیچ محتوای ازپیش‌رندرشده (Prerender / SSG / SSR) در HTML وجود ندارد.
- اگرچه موتورهایی مانند گوگل توان رندر JS در موج دوم (Two-Wave Indexing) را دارند، اما در این سایت به‌دلیل لودر پوشاننده اولیه (`EyeTrackingLoader` تا `850ms`)، باندل‌های گرافیکی Three.js و فایل‌های سنگین، رندر و ایندکس ممکن است با تأخیر یا رندر ناقص محتوا مواجه شود و برای سایر موتورهای جست‌وجو یا ربات‌های پیش‌نمایش شبکه‌های اجتماعی عملاً صفحه خالی برمی‌گردد.

#### ۱۷. Core Web Vitals و اثر عملکرد بر SEO — **[ریسک بالا / مشکل قطعی]**
*(بر پایه شواهد کد و بیلد؛ بدون اجرای تست آزمایشگاهی Chromium/Lighthouse یا داده‌های CrUX)*
- **اثر منفی بر LCP (Largest Contentful Paint):** لودر تمام‌صفحه اولیه در `App.tsx:73` محتوای اصلی و Hero را تا `850ms` پنهان می‌کند؛ همچنین `index.html:18-49` تصاویر اشتباه Hero را `preload` می‌کند در حالی که تصاویر اصلی صفحه خانه و محصول (`553 KB` و `603 KB`) بدون `preload` مانده‌اند و `assetPreloader` بلافاصله شروع به پیش‌بارگذاری پس‌زمینه (`~15 MB`) می‌کند.
- **اثر منفی بر INP و بار پردازنده (Main-Thread / GPU):** حلقه مداوم `requestAnimationFrame` در `EyeTrackerScene.tsx` حتی خارج از محدوده دید متوقف نمی‌شود و صحنه 3D فایل `4.72 MB` (`operator.glb`) را واکشی می‌کند.
- **اثر مثبت بر CLS (Cumulative Layout Shift):** بخش‌های Hero دارای ارتفاع مشخص (`min-h-[78svh]` / `100svh`) و کانتینر تصاویر اغلب دارای `aspect-[...]` هستند که به پایداری چیدمان کمک می‌کند؛ با این حال لودر اولیه و بازشدن پنل‌ها نیازمند اندازه‌گیری واقعی CLS در مرورگر است.

#### ۱۸. صفحات 404، 301 و 302 — **[مشکل قطعی]**
- هیچ صفحه `404` واقعی با کد وضعیت HTTP `404` و یا Fallback مسیر نامعتبر در سمت کلاینت (`App.tsx:16-23` هر Hash نامعتبر را بی‌صدا به `#home` می‌فرستد) وجود ندارد.
- در بررسی HTTP محلی (`http://127.0.0.1:3000/nonexistent-404`، `/product`، `/about`): سرور به‌جای برگرداندن وضعیت `404` برای مسیرهای نامعتبر یا `301` بین مسیرهای مترادف، برای **همه مسیرها وضعیت `200 OK` و HTML کامل SPA** برمی‌گرداند (**Soft-404**) که یکی از خطاهای رایج و مخرب در خزش سئو است. هیچ قاعده `301`/`302` برای ریدایرکت دامنه‌های قدیمی یا مسیرهای بدون اسلش/با اسلش تعریف نشده است.

#### ۱۹. سازگاری با Google Search Console و ابزارهای تحلیل — **[مورد بررسی‌نشده / بدون شواهد پیاده‌سازی]**
- در کل پروژه هیچ اثری از متاتگ تأیید مالکیت گوگل (`google-site-verification`)، فایل تأیید HTML در `public/`، اسکریپت Google Tag Manager (`googletagmanager.com`), Google Analytics (`gtag.js`)، یا ابزارهای تحلیل حریم‌خصوصی‌محور مانند Plausible / Umami / Matomo یافت نشد.
- سازگاری فنی ابزارهای تحلیل برای اندازه‌گیری دقیق بازدید صفحات در حال حاضر پایین است؛ زیرا با Hash Routing بدون شنودگر `hashchange` یا `popstate` برای ابزار آمار، جابه‌جایی بین `#home`، `#product` و `#about` به‌صورت خودکار به‌عنوان Pageview مجزا ثبت نمی‌شود.

### ۳) موارد بررسی‌نشده در فاز ۸
- امتیاز واقعی Core Web Vitals (LCP، INP، CLS) و Lighthouse SEO Audit در مرورگر واقعی (به‌دلیل نبود باینری Chromium/Playwright).
- وضعیت واقعی Index Coverage، Crawl Stats، Sitemap Errors و Mobile Usability در حساب زنده **Google Search Console**، یا داده‌های رنکینگ، ترافیک ارگانیک و بک‌لینک‌ها.
- رفتار هدرها و کدهای وضعیت HTTP (`301`، `404`، ریدایرکت `www`/`non-www` و `http`/`https`) در سرور یا CDN واقعی تولید.

---

## فاز ۹ — عملکرد و سرعت

> **اصل صحت اندازه‌گیری:** اعداد حجم باندل، زمان Build، اندازه فایل‌ها و هدرهای HTTP زیر به‌طور مستقیم از اجرای واقعی `npm run build` (`vite v8.4.2`)، بررسی فایل‌سیستم (`du`/`ls`) و درخواست HTTP به سرور محلی (`http://127.0.0.1:3000`) استخراج شده‌اند. از آنجا که مرورگر Headless (Chromium/Chrome)، Playwright یا Lighthouse در محیط اجرای فعلی نصب نیست، **هیچ عدد ساختگی برای شاخص‌های ران‌تایم مرورگر (LCP، INP، CLS، Waterfall واقعی یا FPS) گزارش نمی‌شود** و صرفاً گلوگاه‌های قابل اثبات از روی کد و خروجی بیلد مستند شده‌اند.

### ۱) جدول مقادیر واقعی اندازه‌گیری‌شده (Build، باندل و Assetها)

| متریک / فایل اندازه‌گیری‌شده | مقدار واقعی اندازه‌گیری‌شده | حجم Gzip (خروجی Vite) | منبع اندازه‌گیری و وضعیت |
|---|---|---|---|
| **زمان کامل بیلد (`vite build`)** | **`1.35s`** (`2,102` ماژول، کد خروج `0`) | — | اجرای واقعی `npm run build` (دارای ۲ هشدار، ۰ خطای شکست) |
| **حجم کل خروجی بیلد (`dist/`)** | **`33 MiB`** (`assets: 19M`, `models: 9.9M`, `src: 4.1M`) | — | `du -sh dist` (شامل فایل‌های مرده و کپی تکراری `dist/src`) |
| **باندل CSS (`index-*.css`)** | **`72.63 kB`** | **`11.63 kB`** | خروجی `vite build` (فشرده و مناسب با Tailwind v4) |
| **چانک اصلی JS (`index-*.js`)** | **`592.43 kB`** ⚠️ *(بالای سقف 500kB)* | **`169.67 kB`** | شامل هسته App، هر ۳ صفحه و تمام `translations.ts` (`50.1 KB`) |
| **چانک Three.js (`vendor-three-*.js`)** | **`679.60 kB`** ⚠️ *(بالای سقف 500kB)* | **`170.49 kB`** | چانک جداشده کتابخانه 3D |
| **چانک Motion (`vendor-motion-*.js`)** | **`128.68 kB`** | **`42.45 kB`** | چانک انیمیشن صفحه و کشوها |
| **چانک صحنه 3D (`EyeTrackerScene-*.js`)** | **`98.52 kB`** | **`30.51 kB`** | چانک `lazy()` (اما بدون گارد دیدگاه فوراً در خانه لود می‌شود) |
| **چانک آیکون‌ها (`vendor-icons-*.js`)** | **`29.24 kB`** | **`10.84 kB`** | چانک `lucide-react` |
| **چانک Runtime (`rolldown-runtime-*.js`)** | **`1.05 kB`** | **`0.57 kB`** | ران‌تایم ماژول‌های Rollup/Rolldown |
| **جمع کل JavaScript تولیدشده** | **`1,529.52 kB` (`~1.53 MB`)** | **`424.53 kB`** | مجموع ۶ چانک JS خروجی بیلد |
| **مدل 3D فعال (`operator.glb`)** | **`4.6 MiB` (`4,721,528` بایت)** | — | `curl -sI` از `/models/operator.glb` (بدون فشرده‌سازی Draco) |
| **بافت طبیعت 3D (`waterfall` + `alpine`)** | **`1,381.53 kB` + `991.93 kB`** | — | بزرگ‌ترین تصاویر بیلد (`2.37 MB` JPG روی مانیتور کوچک 3D) |
| **دو تصویر Hero فعال (`.jpg`)** | **`565.55 kB` (خانه) + `617.28 kB` (محصول)** | — | فرمت JPG حجیم بدون WebP/AVIF و بدون `srcSet` |

---

### ۲) تحلیل جامع ۱۴ محور عملکرد و سرعت

#### ۱. حجم JavaScript و CSS — **[مشکل قطعی]**
- **CSS سبک و بهینه (`72.63 kB` خام / `11.63 kB` gzip):** تنها یک فایل CSS از Tailwind v4 تولید می‌شود که حجم مناسبی دارد.
- **JavaScript بیش‌ازحد سنگین (`1,529.52 kB` خام / `424.53 kB` gzip):** دو چانک `index-*.js` (`592.43 kB`) و `vendor-three-*.js` (`679.60 kB`) هر دو از آستانه هشدار `500 kB` خود Vite عبور کرده‌اند.
- **علت سنگینی چانک اصلی (`592.43 kB`):** هر سه صفحه (`HomePage`, `ProductPage`, `AboutPage`) به‌صورت ایستا در `App.tsx:6-8` ایمپورت شده‌اند و فایل `50.1 KB` ترجمه (`src/i18n/translations.ts`؛ ۱٬۱۴۴ خط هر دو زبان `en` و `nl`) به‌طور کامل در باندل اولیه قرار دارد.

#### ۲. تعداد و اندازه درخواست‌های شبکه — **[مشکل قطعی]**
- در ریشه `index.html:18-55` علاوه بر CSS اصلی و چانک‌های JS، **۵ `<link rel="preload" as="image">`، ۲ `<link rel="preconnect">` و ۱ CSS فونت Google** قرار دارند.
- بلافاصله هنگام مونت `App.tsx:39`، تابع `warmSiteAssetsInBackground()` (`src/utils/assetPreloader.ts:75-95`) اجرا می‌شود: ابتدا ۵ فایل `CRITICAL_ASSETS` را دانلود و رمزگشایی می‌کند و بلافاصله در پی آن **۱۶ فایل `SECONDARY_ASSETS` را هم‌زمان بدون محدودیت صف (Unbounded Concurrency) + فایل `4.6 MiB` (`4,721,528` بایت) `/models/operator.glb`** را واکشی می‌کند.
- افزون بر این، دانلود موازی `/models/operator.glb` هم از طریق `fetch(..., { cache: 'force-cache' })` در `assetPreloader.ts:90` و هم از طریق `GLTFLoader` در `realisticOperator.ts:212` می‌تواند در ترکیب با هدر `Cache-Control: no-cache` سرور، **درخواست تکراری `4.6 MiB`** را به شبکه تحمیل کند.

#### ۳. تصاویر بزرگ و فرمت‌های نامناسب — **[مشکل قطعی]**
- **بافت‌های فوق‌سنگین در صحنه 3D:** فایل‌های `nature_green_waterfall_1797083578953.jpg` (**1,381.53 kB**) و `nature_alpine_forest_1797083578201.jpg` (**991.93 kB**) بیش از **۲.۳۷ مگابایت** عکس JPG هستند که نهایتاً روی بافت بوم کوچک `640×360` مانیتورهای سه‌بعدی در `eyeTrackerTextures.ts:2-3` رندر می‌شوند!
- **تصاویر Hero به فرمت JPG:** تصاویر اصلی صفحه خانه (`565.55 kB`) و محصول (`617.28 kB`) به‌صورت JPG تک‌سایز ذخیره شده‌اند، در حالی که بقیه تصاویر تیم و فصل‌ها با WebP سبک (`30–85 KB`) بهینه شده‌اند.
- **نبود Responsive Images:** کامپوننت `ResilientImage.tsx` هیچ `srcSet` یا `sizes` برای ارسال نسخه کوچک‌تر به موبایل تولید نمی‌کند.
- **بار مرده `public/assets/aistudio/` (`14 MiB`):** شامل ویدئوی `Eye_Tracking_System_Commercial_Video_80dc45e4.mp4` (`3.3 MB`) و PNGهای `1.4` تا `2.1 MB` بلااستفاده که فضای بیلد و استقرار را افزایش می‌دهند.

#### ۴. Lazy Loading و Preloading — **[مشکل قطعی]**
- **Lazy Loading ناقص کامپوننت و صفر برای تصاویر:**
  - تنها ایمپورت `lazy()` در پروژه برای `EyeTrackerScene` (`HomePage.tsx:19`) است، اما چون مستقیماً بدون `IntersectionObserver` داخل JSX صفحه اول قرار دارد، در همان لحظه بارگذاری `HomePage` دانلود و اجرا می‌شود. صفحات `ProductPage` و `AboutPage` هیچ Lazy Splitting ندارند.
  - در `ResilientImage.tsx:85` و Heroهای صفحات (`HomePage:85`, `ProductPage:53`, `AboutPage:52`) تمام تصاویر روی **`loading="eager"`** تنظیم شده‌اند و حتی یک تصویر با `loading="lazy"` برای بخش‌های پایین صفحه وجود ندارد.
- **Preloading ناهماهنگ در `index.html:18-49`:** فایل `index.html` سه تصویر اشتباه از بیلد قبلی (`hero_home_wavelo_clean-NzvyxtP0.webp`, `hero_product_precision-BdZaFlYo.webp`, `hero_about_tilburg-Dq4ApMYJ.webp`) را `preload` می‌کند (که حتی در صفحات دیگر مصرف می‌شوند یا در صفحه اول استفاده ندارند)، در حالی که تصویر واقعی Hero صفحه اول (`home_camera_monitor_top_1797095975580-*.jpg` — `565.55 kB`) و محصول بدون `<link rel="preload">` هستند.

#### ۵. Code Splitting و Tree Shaking — **[نیاز به بهبود]**
- **نکته مثبت:** پیکربندی `manualChunks` در `vite.config.ts:34-39` کتابخانه‌های بزرگ `three`, `motion` و `lucide-react` را از چانک برنامه جدا کرده و کدهای یتیم `KinematicsExplorer`، `kinematicsSceneHelpers` و `productSceneModels` (چون ایمپورت فعال ندارند) در بیلد نهایی توسط Rollup حذف (`Tree-shaken`) شده‌اند.
- **نقاط ضعف:**
  - کل `50.1 KB` محتوای هر دو زبان `en`/`nl` در باندل اصلی باقی می‌ماند و بر اساس زبان انتخاب‌شده جدا بارگذاری نمی‌شود.
  - بخش عظیم منطق بلااستفاده `HardwareLoupeShowcase.tsx` (بیش از ۴۳۰ خط کد منطق تب/ذره‌بین بدون JSX خروجی) چون توسط `ProductPage.tsx` ایمپورت شده همچنان در باندل باقی مانده است.
  - فایل `EyeTrackerScene.tsx` (`129.9 KB` سورس) و `eyeTrackerTextures.ts` (`60.0 KB` سورس) پس از مینیفای چانک `98.52 kB` را ساخته‌اند که خودِ کاراکتر و محیط بدون تفکیک مرحله‌ای لود می‌شوند.

#### ۶. فونت‌ها و بارگذاری آن‌ها — **[ریسک بالقوه / بهبود]**
- در `index.html:50-55` فونت‌های `DM Sans` و `Plus Jakarta Sans` با `preconnect` به `fonts.gstatic.com` و `display=swap` از CDN گوگل فراخوانی می‌شوند.
- **اثر عملکردی:** درخواست خارجی Render-blocking stylesheet به `fonts.googleapis.com` تاخیر شبکه (`DNS + TLS` و RTT اضافی) ایجاد می‌کند و جایگزینی `display=swap` هنگام رسیدن دیرهنگام فونت وب می‌تواند باعث جابه‌جایی جزئی متن (FOUT / Layout Shift) شود. میزبانی محلی فونت‌های WOFF2 (فقط Subsetهای موردنیاز Latin) و حذف لینک خارجی این تاخیر را حذف می‌کند.

#### ۷. Caching و Cache-Control — **[مشکل قطعی]**
- **هدرهای واقعی سرور محلی (`curl -sI http://127.0.0.1:3000`):** تمام درخواست‌ها شامل `/`, `/models/operator.glb` (`Content-Length: 4721528`) و `/assets/aistudio/wavelo-logo-white.webp` هدر **`Cache-Control: no-cache`** دریافت می‌کنند.
- **نبود سیاست کش تولید و هش‌گذاری ناقص:**
  - برای فایل‌های داخل `public/` (`operator.glb`, لوگوهای `wavelo-logo-*.webp`, تصاویر `public/assets/aistudio/`) هیچ Content Hash در نام فایل تولید نمی‌شود؛ بنابراین تنظیم کش بلندمدت روی آن‌ها خطر Serve فایل قدیمی را دارد و با `no-cache` هر بار نیازمند اعتبارسنجی مجدد (`ETag`) می‌شوند.
  - در مخزن هیچ پیکربندی میزبان استاتیک (`_headers`, `vercel.json`, `netlify.toml`, Nginx) برای اعمال `Cache-Control: public, max-age=31536000, immutable` روی باندل‌های هَش‌شده `dist/assets/*` وجود ندارد.
- **نکته مثبت کلاینت:** `decodedImageCache = new Set<string>()` در `assetPreloader.ts:4` در طول نشست فعال مانع از رمزگشایی مجدد تصاویر از `ResilientImage` می‌شود.

#### ۸. فشرده‌سازی و بهینه‌سازی Assetها — **[مشکل قطعی]**
- **نبود فشرده‌سازی مدل 3D:** فایل `operator.glb` (**4.6 MiB**) فاقد فشرده‌سازی **Draco / Meshopt** و بدون بهینه‌سازی بافت **WebP/KTX2** است (همچنین `GLTFLoader` بدون `DRACOLoader` مقداردهی شده است).
- **کپی مضاعف و حجم مرده در بیلد (`33 MiB`):** پلاگین `copy-unbundled-src-assets` در `vite.config.ts:16-29` کل `4.1 MiB` پوشه `src/assets/` را کنار فایل‌های هَش‌شده داخل `dist/assets/` در مسیر `dist/src/assets/` هم کپی می‌کند. به‌علاوه `dist/models/` شامل `9.9 MiB` است که حدود `5.3 MiB` آن متعلق به `eye_anatomy.glb` و `camera_pod/` بلااستفاده است.
- **فشرده‌سازی HTTP:** آزمایش `curl -sI -H "Accept-Encoding: gzip, br"` روی سرور محلی نشان داد پاسخ استاتیک بدون `Content-Encoding` ارسال می‌شود و هیچ پلاگین پیش‌تولید `.br`/`.gz` در `vite.config.ts` نیست (فشرده‌سازی در محیط واقعی متکی به سرور/Proxy مقصد خواهد بود).

#### ۹. Rendering و Re-renderهای غیرضروری — **[مشکل قطعی]**
- **حلقه `requestAnimationFrame` بدون توقف خارج از دید:**
  - در `EyeTrackerScene.tsx:3086` حلقه `tick()` پیوسته با `requestAnimationFrame` اجرا می‌شود و **فاقد `IntersectionObserver`** است (برخلاف `OpticalAsciiTiles` و `ProductSpecMatrix`). حتی وقتی کاربر صحنه را اسکرول کرده و در پایین صفحه یا فرم خبرنامه است، صحنه 3D به رندر و به‌روزرسانی کامل فیزیک، سایه‌ها و بافت ادامه می‌دهد.
  - در همین حلقه، سه بافت بوم `640×360` مانیتورها به‌صورت نوبتی هر `32ms` (`lines 2745-2803`) و بوم هولوگرام هر `50ms` (`lines 2948-2959`) بازطراحی و به GPU آپلود (`needsUpdate`) می‌شوند. در حالت Software GL نیز `afterDraw` با `fenceSync` و `setTimeout(..., 5)` Polling پیوسته ایجاد می‌کند (`lines 2551-2566`).
- **حلقه `rAF` دوم در Hero:** کامپوننت `HeroInteractiveEye.tsx:190` حلقه `rAF` مستقل خود را روی صفحه اجرا می‌کند و شنودگرهای `pointermove`، `wheel` و `scroll` را روی `window` نگه می‌دارد (با این مزیت که مستقیم DOM SVG را دستکاری کرده و Re-render React ایجاد نمی‌کند).
- **Re-renderهای React در بوت و نبود Memoization:**
  - در `App.tsx:60-73` تایمر بوت با `setInterval` هر `55ms` مقدار `bootProgress` را تغییر داده و کل درخت ریشه (`App`) را بارها در ۸۵۰ میلی‌ثانیه اول Re-render می‌کند.
  - در کل `src/` هیچ استفاده‌ای از `React.memo` نشده و `App.tsx:130` به‌جای نگهداری صحنه ساخته‌شده هنگام تعویض مسیر با `AnimatePresence mode="wait"` تمام صفحه را Unmount و هنگام بازگشت به صفحه خانه دوباره WebGL و صحنه 3D را از صفر می‌سازد.

#### ۱۰. کوئری‌های دیتابیس و Endpointهای کند — **[بی‌اثر / عدم وجود Backend]**
- وب‌سایت تماماً استاتیک و سمت کلاینت است و هیچ دیتابیس، ORM یا API Endpoint سمت سروری ندارد (`0` کوئری، `0` API کند). بنابراین گلوگاه سرعت تنها در باندل کلاینت، Assetهای استاتیک و رندر GPU/CPU مرورگر است.

#### ۱۱. استفاده از CDN — **[مشکل جزئی / یکپارچگی]**
- هیچ‌یک از Assetهای سنگین برنامه (باندل‌ها، تصاویر `dist/assets` و مدل `4.6 MiB` GLB) از CDN اختصاصی با Edge Caching توزیع نمی‌شوند و مستقیم از Origin لود می‌شوند (مگر آنکه Cloud Run/پلتفرم میزبانی پیش‌فرض کشینگ لبه‌ای روی دامنه اعمال کند که در کد مخزن تعریف نشده است).
- تنها CDN خارجی استفاده‌شده `fonts.googleapis.com` / `fonts.gstatic.com` است که از نظر GDPR و وابستگی بیرونی نیز نکته منفی امنیتی دارد.

#### ۱۲. مصرف حافظه و منابع مرورگر — **[ریسک بالا]**
- **نکته مثبت:** در `EyeTrackerScene.tsx:3092-3137` و `realisticOperator.ts:653-668` هنگام Unmount پاک‌سازی دقیق اشیاء WebGL (`geometry.dispose`, `material.dispose`, `texture.dispose`, `envTexture.dispose`, `renderer.dispose`) و سقف `devicePixelRatio` برابر با `Math.min(dpr, 1.5)` (`line 390`) و غیرفعال‌کردن Shadow در Software GL پیاده‌سازی شده است.
- **ریسک‌های حافظه:**
  - `decodedImageCache` در `assetPreloader.ts:4` تمام ۲۱ تصویر کل سایت را پیش‌بارگذاری، در رم کلاینت رمزگشایی (`img.decode()`) و بدون هیچ سقف پاک‌سازی (`LRU`/حد حافظه) نگه می‌دارد؛ این شامل دو عکس ۲.۴ مگابایتی طبیعت و دو Hero سنگین هم می‌شود.
  - صحنه WebGL هم‌زمان یک `PMREM` (`RoomEnvironment`)، `ShadowMap 1024×1024`، بوم‌های بافت `1024×288` و `1024×512` (`eyeTrackerTextures.ts:199,320`)، سه بوم `640×360` مانیتور، بوم هولوگرام و هندسه `4.6 MiB` کاراکتر را در VRAM/GPU حفظ می‌کند که روی گوشی‌های دارای رم محدود فشار حرارتی و مصرف باتری دارد.

#### ۱۳. زمان Build و خطاهای Build — **[موفق با ۲ هشدار]**
- اجرای مستقیم `npm run build` (`vite v8.4.2`) با موفقیت و در زمان بسیار سریع **`1.35s`** (`2,102` ماژول، کد خروج `0`) کامل شد و خطای شکست بیلد وجود ندارد.
- **دو هشدار فعال در خروجی بیلد:**
  1. هشدار ناسازگاری پیکربندی Vite با `configLoader: 'native'` به‌علت استفاده از `__dirname` در `vite.config.ts:22:40` (توصیه به استفاده از `import.meta.dirname`).
  2. هشدار تجاوز اندازه باندل از `500 kB` پس از مینیفای برای دو چانک `index-CvOfw_eL.js` (`592.43 kB`) و `vendor-three-DINtyKTV.js` (`679.60 kB`).

#### ۱۴. شاخص‌های LCP، INP و CLS در صورت امکان اندازه‌گیری واقعی — **[غیرقابل اندازه‌گیری در محیط فعلی]**
- **عدم امکان تست واقعی:** به‌دلیل نبود مرورگر Chromium/Chrome و ابزار Lighthouse/Playwright در محیط، عدد دقیق LCP، INP و CLS قابل استخراج نیست و گزارش نمی‌شود.
- **گلوگاه‌های قابل اثبات از روی کد:**
  - **LCP (تاخیر قابل اثبات):** پوشش تمام‌صفحه لودر بوت تا **`850ms`** (`App.tsx:73`), سه تگ `<link rel="preload">` اشتباه در `index.html` به‌جای Hero واقعی `home_camera_monitor_top` (`565.55 kB`), و رقابت شبکه به‌علت دانلود پس‌زمینه ۲۱ تصویر و مدل `4.6 MiB` در همان ثانیه اول.
  - **INP (ریسک مسدودشدن نخ اصلی):** تداوم حلقه `requestAnimationFrame` سه بعدی خارج از دید + بازطراحی مداوم بوم‌های مانیتور/هولوگرام و بارگذاری هم‌زمان `decodedImageCache` بدون اولویت‌بندی.
  - **CLS (پایداری مناسب با یک ریسک):** ارتفاع ثابت Heroها (`min-h-[78svh]`/`100svh`) و `aspect-[...]` تصاویر از پرش عمودی می‌کاهد، ولی لودر بوت تمام‌صفحه و فونت خارجی `display=swap` نیازمند راستی‌آزمایی در Lighthouse واقعی هستند.

---

## فاز ۱۱ — معماری، کیفیت کد و نگهداشت‌پذیری

### ۱) شاخص‌های کلان کدبیس (اندازه‌گیری مستقیم روی `src/`)
- **حجم کل سورس TypeScript/TSX:** **۱۴٬۹۸۲ خط** در **۲۹ فایل** (`wc -l`).
- **تمرکز بیش‌ازحد حجم در ۴ فایل:** تنها ۴ فایل بالای ۱٬۰۰۰ خط (**`8,517` خط — معادل `56.8٪` کل سورس پروژه**) در `EyeTrackerScene.tsx` (`3,738`), `eyeTrackerTextures.ts` (`1,954`), `KinematicsExplorer.tsx` (`1,681`) و `translations.ts` (`1,144`) متمرکز شده‌اند.
- **حجم کدهای مرده اثبات‌شده:** **`2,648` خط** در ۳ فایل کاملاً بی‌استفاده (`KinematicsExplorer.tsx`, `productSceneModels.ts`, `kinematicsSceneHelpers.ts`) + حدود **`370` خط** منطق بی‌استفاده در `HardwareLoupeShowcase.tsx` + ده‌ها کلید یتیم در `translations.ts` (**بیش از ۲٬۹۰۰ خط کد مرده و یتیم؛ ~۲۰٪ کل سورس**).

---

### ۲) ارزیابی دقیق ۱۵ محور معماری و نگهداشت‌پذیری

#### ۱. اصول SOLID در موارد مرتبط — **[مشکل قطعی]**
- **نقض آشکار اصل تک‌مسئولیتی (SRP):** `EyeTrackerScene.tsx` (`3,738` خط) به‌صورت یک‌جا مسئولیت پیکربندی WebGLRenderer، معماری دفتر و مبلمان سه‌بعدی، ساخت ریل/گیمبال/LED، لود مدل `.glb`، منطق گفت‌وگو و خلق‌وخوی کاراکتر، فیزیک حرکت چشم، بازطراحی سه مانیتور، مدیریت کنترل دوربین (`OrbitControls` + دابل‌کلیک قفل) و پنل UI را بر عهده دارد. `App.tsx` نیز هم‌زمان مسیریابی Hash، مدیریت زبان، تایمر بوت و انیمیشن گذار صفحات را نگهداری می‌کند.
- **نقض اصل باز/بسته (OCP):** افزودن یک صفحه یا زبان جدید مستلزم ویرایش دستی شرط‌های پراکنده در `App.tsx:18-22, 136-152`, `Header.tsx`, `Footer.tsx`, `translations.ts` (`1,144` خط شیء غول‌پیکر یکپارچه) و `assetPreloader.ts` است و زیرساخت Route/Locale Registry ندارد.
- **نکته مثبت در ISP (تفکیک واسط‌ها):** کامپوننت‌های UI کوچکتر (`PrecisionButton`, `SpotlightCard`, `ResilientImage`, `BrandLogo`, `TeamScrollGallery`) دارای Props محدود، صریح و تفکیک‌شده هستند.

#### ۲. Separation of Concerns (جداسازی دغدغه‌ها) — **[مشکل قطعی]**
- **درهم‌تنیدگی معماری صحنه 3D و UI:** منطق Domain (داده‌های شرکت، ترجمه دوزبانه، دیالوگ‌های صحنه)، موتور گرافیکی Three.js، مدیریت انیمیشن `requestAnimationFrame` و اجزای React در هم تنیده‌اند. تنها با یک `useEffect` از خط **`358` تا `3138` (`2,780` خط پیوسته!)** درون `EyeTrackerScene.tsx` کل حیات صحنه کنترل می‌شود.
- **نبود لایه Service / Validation مشترک:** اعتبارسنجی فرم‌ها (`isValidEmail` / state ارسال) در `HomePage.tsx` و `AboutPage.tsx` و منطق نیمه‌کاره `ProductReleaseDossierCard.tsx` به‌صورت محلی درون کامپوننت‌های نمایشی نوشته شده است.

#### ۳. Coupling و Cohesion (وابستگی متقابل و انسجام) — **[مشکل قطعی]**
- **انسجام پایین (Low Cohesion):** `EyeTrackerScene.tsx` و `eyeTrackerTextures.ts` دغدغه‌های غیرمرتبط (ساخت گیاه، قفسه کتاب، فنجان قهوه، مانیتور کد، وب‌سایت نمایشی و کالیبراسیون اپتیک) را کنار هم چیده‌اند.
- **وابستگی محکم (Tight Coupling):**
  - `assetPreloader.ts` مستقیماً نام فایل‌های داخلی صفحات (`hero_about_tilburg.webp`, `team_member_*.webp`, `/models/operator.glb`) و مسیرهای متغیر استاتیک را Hard-code کرده است؛ جابه‌جایی یا حذف هر عکس بدون شکستن تایپ‌اسکریپت لینک معیوب ایجاد می‌کند.
  - بخش `translations.ts` بدون کلیدگذاری ماژولار به ساختار دقیق صفحات گره خورده و داده‌های ثابت شرکت (آدرس Tilburg، KvK، BTW، شماره تلفن، ایمیل، مختصات) به‌جای یک `siteConfig` واحد، میان `translations.ts`، `AboutPage.tsx`، `InteractiveLocationCard.tsx` و `Footer.tsx` تکثیر شده‌اند.

#### ۴. تکرار کد و پیچیدگی غیرضروری — **[مشکل قطعی]**
- **تکرار منطق UI و تعامل:**
  - پیاده‌سازی دکمه تغییر زبان (`EN / NL`) و پیمایش صفحات در `Header.tsx` (`293` خط؛ هم در نوار دسکتاپ و هم در کشوی موبایل) و `Footer.tsx` (`80` خط) تکرار شده است.
  - منطق ردیابی نشانگر موس برای افکت هاله نور در `SpotlightCard.tsx` پیاده‌سازی شده، اما در `TeamScrollGallery.tsx` یا سایر کارت‌ها مجدداً منطق پوینتر/کارت تکرار شده است.
  - الگوی فرم ایمیل در `HomePage.tsx:303` و `ProductReleaseDossierCard.tsx` تکرار شده و ساختار رندر صحنه 3D بین `EyeTrackerScene.tsx` و فایل مرده `KinematicsExplorer.tsx` کپی و نگهداری شده بود.
- **پیچیدگی کنترلی بالا:** حلقه `tick()` در `EyeTrackerScene.tsx` صدها خط شاخه‌بندی متداخل حالت‌های گوناگون (`calibration`, `sweep`, `cursor`, `exploded`, `softwareGl`, `lookAtCamera`) را بدون State Machine صریح مدیریت می‌کند.

#### ۵. فایل‌ها و توابع بیش از حد بزرگ — **[مشکل قطعی]**
- لیست فایل‌های خارج از استاندارد نگه‌داری (`> 400` خط):
  1. `EyeTrackerScene.tsx`: **`3,738` خط** (به همراه یک `useEffect` **`2,780` خطی** و تابع داخلی `tick()` حدود **`520` خطی**)
  2. `eyeTrackerTextures.ts`: **`1,954` خط** (توابع Canvas طولانی تا صدها خط)
  3. `KinematicsExplorer.tsx`: **`1,681` خط** *(مرده)*
  4. `translations.ts`: **`1,144` خط**
  5. `realisticOperator.ts`: **`669` خط**
  6. `productSceneModels.ts`: **`543` خط** *(مرده)*
  7. `HeroInteractiveEye.tsx`: **`511` خط**
  8. `HardwareLoupeShowcase.tsx`: **`455` خط** *(باقی‌مانده خراب و یتیم)*
  9. `TeamScrollGallery.tsx`: **`440` خط**
  10. `kinematicsSceneHelpers.ts`: **`424` خط** *(مرده)*

#### ۶. نام‌گذاری و ساختار پوشه‌ها — **[نیاز به بهبود]**
- **ساختار پوشه‌ها:** `src/` تنها ۴ زیرپوشه مسطح دارد (`pages/`, `components/`, `i18n/`, `utils/`). تمام ۲۲ کامپوننت شامل فایل‌های کمکی خالص Three.js (`eyeTrackerTextures.ts`, `realisticOperator.ts`, `kinematicsSceneHelpers.ts`, `productSceneModels.ts`)، صحنه‌های بزرگ و دکمه‌های ساده در یک پوشه واحد `src/components/` ریخته شده‌اند؛ بدون تفکیک `components/ui/`، `components/scene3d/`، `config/` یا `hooks/`.
- **تضاد نام‌گذاری برند و پروژه:** در کد نام‌های `WaveloT.tech`، `Waveiot.tech B.V.`، `WAVELO` (`eyeTrackerTextures.ts`)، `wavelo-*` (`index.css`, `public/assets/aistudio/`), `Helder` (`metadata.json`) و `react-example` (`package.json`) هم‌زمان وجود دارند. نام برخی فایل‌های رسانه نیز هَش‌محور (`image_bc0b9034.webp`) یا زمان‌دار (`1797095975580.jpg`) است.

#### ۷. Dead Code و وابستگی‌های بلااستفاده — **[مشکل قطعی]**
- **فایل‌های TS/TSX بلااستفاده (۰ ایمپورت فعال):** `KinematicsExplorer.tsx` (`1,681` خط)، `productSceneModels.ts` (`543` خط)، `kinematicsSceneHelpers.ts` (`424` خط).
- **بخش‌های مرده درون فایل‌های فعال:** متغیرها و کامپوننت‌های یتیم در `ProductReleaseDossierCard.tsx` (`9` نماد بلااستفاده)، منطق حذف‌شده `HardwareLoupeShowcase.tsx` (`455` خط با خروجی ناقص)، شاخه `'operator_face'` در `EyeTrackerScene.tsx:3048`، ثابت `WEBSITE_CARDS` در `eyeTrackerTextures.ts:1251`، و کلیدهای یتیم `translations.ts`.
- **دارایی‌های استاتیک بلااستفاده:** `eye_anatomy.glb` (`3.8 MiB`)، `camera_pod/`، و ده‌ها تصویر/ویدئوی MP4 در `public/assets/aistudio/` (`~14 MiB`).
- **وابستگی‌های بلااستفاده در `package.json`:** `express`, `dotenv`, `@google/genai`, `tsx`, `@types/express` و `autoprefixer` (بلااستفاده با Tailwind v4).

#### ۸. مدیریت Configuration — **[مشکل قطعی]**
- تنظیمات بیلد در `vite.config.ts` دارای پلاگین سفارشی `copy-unbundled-src-assets` با `__dirname` (باعث هشدار `configLoader: 'native'` Vite 8)، `allowedHosts: true` بدون محدودسازی، و بدون تفکیک پیکربندی سروری/هدرهای استاتیک است.
- متادیتای برنامه (`metadata.json` و `package.json`) همچنان حاوی پیکربندی قالب اولیه (`Helder`, `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API`, `react-example`) است.
- داده ثابت شرکت و آدرس‌ها درون ترجمه‌ها و چند کامپوننت پخش شده‌اند و `src/config/site.ts` وجود ندارد.
- فایل `Info.md` نیز از نظر معماری با وضعیت فعلی ناهماهنگ است (هنوز صحنه‌های حذف‌شده آناتومی چشم و سینماتیک را شرح می‌دهد و وابستگی‌های بلااستفاده را ذکر نمی‌کند).

#### ۹. مدیریت Environmentهای Development، Staging و Production — **[مشکل قطعی]**
- هیچ جداسازی واقعی میان `development`، `staging` و `production` وجود ندارد (`0` استفاده از `import.meta.env` در کل `src/`، بدون فایل‌های `.env.development` / `.env.staging` / `.env.production`).
- تنها فایل محیطی موجود `.env.example` است که فقط متغیرهای سرور AI Studio (`GEMINI_API_KEY` و `APP_URL`) را تعریف می‌کند و هیچ نقشی در این SPA ندارد.
- در `src/main.tsx` کامپوننت ریشه `<App />` بدون `<StrictMode>` رندر می‌شود که باعث پنهان‌ماندن باگ‌های چرخه عمر (Effect double-invocation leaks) در محیط Development می‌گردد.

#### ۱۰. Type Safety — **[نیاز به سخت‌سازی جدی]**
- **تقلب ساختاری در `tsconfig.json`:** اگرچه `npm run lint` (`tsc --noEmit`) با تنظیمات فعلی خطایی نمی‌دهد و هیچ `: any` یا `@ts-ignore` در کد نیست، اما تنظیمات بسیار آسان‌گیرانه است و فاقد **`"strict": true`**، **`"noUnusedLocals": true`**، **`"noUnusedParameters": true`** و **`"noUncheckedIndexedAccess": true`** بوده و `"allowJs": true` نیز روشن مانده است.
- **اثبات خطاهای پنهان با اجرای واقعی `tsc` سخت‌گیرانه:**
  - اجرای `npx tsc --strict --noUnusedLocals --noUnusedParameters --noEmit` دقیقاً **۱۹ خطای `TS6133`** را برملا کرد (از جمله ۹ متغیر و تابع رهاشده در `ProductReleaseDossierCard.tsx` پس از حذف `<form>`، ثابت `WEBSITE_CARDS` در `eyeTrackerTextures.ts:1251`، و ۹ نماد در `KinematicsExplorer.tsx`).
  - اجرای `npx tsc --strict --noUncheckedIndexedAccess --noEmit` تعداد **۱۱۲ خطای تایپی بالقوه** (دسترسی بررسی‌نشده به آرایه‌ها و اشیاء مثل `bar`، `bMat`، `ring`، `rMat` و رنگ‌ها در `EyeTrackerScene.tsx:882, 972, 1881, 2517, 2905-2921`) را آشکار کرد که در ران‌تایم می‌تواند به `TypeError` منجر شود.
- همچنین در `src/main.tsx:5` از `document.getElementById('root')!` (Non-null assertion) استفاده شده و در چند نقطه Type Assertionهای دستی بدون گارد دیده می‌شود.

#### ۱۱. استانداردهای Lint و Format — **[مشکل قطعی]**
- **نبود کامل Linter و Formatter:** در مخزن هیچ فایل پیکربندی **ESLint** (`eslint.config.*` یا `.eslintrc*`)، **Prettier** (`.prettierrc*`)، `stylelint` یا گیت‌هوک (`husky` / `lint-staged`) وجود ندارد و `npm run lint` در `package.json:11` صرفاً `tsc --noEmit` را اجرا می‌کند.
- **نبود تست خودکار:** هیچ ابزار تست واحد، کامپوننت یا E2E (`vitest`, `jest`, `@testing-library/react`, `playwright`) در پروژه نصب و پیکربندی نشده است (`0` فایل تست).

#### ۱۲. بدهی فنی (Technical Debt) — **[بالا]**
بدهی فنی انباشته پروژه به‌طور مشخص از این موارد ناشی می‌شود:
1. رها شدن کدهای قدیمی و نیمه‌کاره (`KinematicsExplorer`، تکه‌های `HardwareLoupeShowcase` و `ProductReleaseDossierCard`) پس از تغییر طراحی‌های متوالی.
2. فرم‌های ظاهری بدون بک‌اند واقعی (بدهی محصولی و تجاری P0).
3. نبود `ErrorBoundary`، نبود قفل معماری داده‌های برند و چندزبانه‌سازی مبتنی بر یک فایل `1,144` خطی.
4. بیلد `33 MiB` همراه با فایل‌های مرده `14+5 MiB` و `copy-unbundled-src-assets` به‌جای ایمپورت استاندارد ماژول‌ها.
5. فقدان کامل تست خودکار و ESLint برای جلوگیری از بازگشت رگرسیون.

#### ۱۳. قابلیت توسعه و مقیاس‌پذیری — **[پایین تا متوسط]**
- با ساختار فعلی (`App.tsx` بدون روتر واقعی، `translations.ts` یکپارچه برای همه صفحات و همه زبان‌ها، پیش‌بارگذاری لیست دستی کل تصاویر در `assetPreloader.ts` و عدم استفاده از Code-splitting صفحه‌ای)، با افزایش تعداد صفحات یا افزودن زبان سوم/چهارم، باندل اصلی `index-*.js` به‌سرعت از ۶۰۰KB به بالای ۱MB رشد می‌کند و نگهداری فایل ترجمه‌ها و مسیریابی بسیار شکننده خواهد شد.

#### ۱۴. ریسک تغییرات آینده — **[بالا]**
- ویرایش `EyeTrackerScene.tsx` (`3,738` خط با ۶۰+ `ref`/متغیر مشترک در یک `useEffect` غول‌پیکر) یا تغییر در ساختار ترجمه بدون تست‌های خودکار، ESLint و `tsconfig` سخت‌گیرانه دارای **ریسک رگرسیون بسیار بالا** است؛ چنان‌که حذف قبلی بخشی از JSX در `HardwareLoupeShowcase` و `ProductReleaseDossierCard` بدون هیچ هشدار بیلد یا تستی رخ داده و قابلیت‌های صفحه محصول را از کار انداخته است!

#### ۱۵. سازگاری با نسخه‌های زبان و فریم‌ورک — **[مخلوط (به‌روز در Core، دارای ریسک Bleeding-Edge و Lockfile)]**
- **نسخه‌های مشاهده‌شده در محیط و `package.json`:** `Node v22.23.5`، `React ^19.0.1`، `TypeScript ^7.0.2` (`tsc Version 7.0.2`)، `Vite ^8.3.0` (`v8.4.2`)، `@tailwindcss/vite ^4.3.3`، `three ^0.187.0`، `motion ^12.23.24`.
- **نکات سازگاری:**
  1. وجود **`typescript ^7.0.2`** (کامپایلر نسل جدید TypeScript 7) و **Vite `8.4.2`** نشان‌دهنده استفاده از نسخه‌های بسیار جدید و سریع است، اما `vite.config.ts` هنوز با `__dirname` اخطار ناسازگاری `configLoader: 'native'` می‌دهد و `tsconfig.json` گزینه‌های legacy مانند `"useDefineForClassFields": false` را نگه داشته است.
  2. مخزن دارای `bun.lock` است اما `package-lock.json` ندارد؛ در محیط‌های CI/CD مبتنی بر `npm ci` بدون Lockfile سازگار با npm احتمال Drift نسخه وجود دارد.
  3. در سطح API مرورگر، استفاده از `ctx.roundRect` در `eyeTrackerTextures.ts` و `100svh` بدون Fallback برای مرورگرهای قدیمی‌تر (`Firefox < 112` / `Safari < 15.4`) شکاف سازگاری ایجاد کرده است (مستندشده در فاز ۲ و ۶).

---

## نقشه راه جامع اصلاح اولویت‌بندی‌شده (Remediation Roadmap)

| اولویت | مورد اصلاحی | فایل(های) هدف | نوع یافته | اثر / دلیل اولویت | پیچیدگی تخمینی |
|---|---|---|---|---|---|
| **P0** (فوری - بحرانی) | بازگرداندن رندر عکس‌ها، تب‌های ۴ زاویه، پین‌های تعاملی و ذره‌بین در `HardwareLoupeShowcase` (یا همگام‌سازی کامل با پراپ‌های `ProductPage`) | `src/components/HardwareLoupeShowcase.tsx`, `src/pages/ProductPage.tsx` | مشکل قطعی | رفع ازکارافتادگی بخش اصلی معرفی سخت‌افزار در صفحه محصول | متوسط |
| **P0** (فوری - بحرانی) | بازگرداندن تگ `<form>`، ورودی ایمیل، دکمه ارسال و نمایش خطا/موفقیت در `ProductReleaseDossierCard` | `src/components/ProductReleaseDossierCard.tsx` | مشکل قطعی | رفع بن‌بست کامل دعوت‌به‌اقدام دوزیه فنی در صفحه محصول | کم |
| **P0** (فوری - بحرانی) | اتصال واقعی فرم‌های خبرنامه، دوزیه و تماس به یک سرویس دریافت فرم / بک‌اند و دیتابیس واقعی (با جدول `newsletter_subscribers` و `contact_inquiries`، اعتبارسنجی سرور/Zod، محدودیت `maxLength`، پاک‌سازی کاراکترهای کنترلی ایمیل، Rate Limit، ضدربات Turnstile/Honeypot و کلید Idempotency) یا جایگزینی موقت صادقانه با `mailto:` | `src/pages/HomePage.tsx`, `src/pages/AboutPage.tsx`, `src/components/ProductReleaseDossierCard.tsx` | مشکل قطعی | جلوگیری از حذف خاموش و از دست رفتن داده‌ها، سرنخ‌های مشتریان و پیشگیری از اسپم/تزریق هدر ایمیل | متوسط |
| **P1** (بالا) | پاک‌سازی کدهای مرده (`KinematicsExplorer`, `kinematicsSceneHelpers`, `productSceneModels`، کلیدهای یتیم `breakdownStages`, `simulator*`, `camOperatorFace` و شاخه `'operator_face'`) + حذف فایل‌های بلااستفاده (`eye_anatomy.glb`, `camera_pod/`, PNGها و MP4 بلااستفاده در `public/assets/aistudio/`) | `src/components/*`, `src/i18n/translations.ts`, `public/` | مشکل قطعی | کاهش حجم `dist/` از `33 MiB` به زیر `~10 MB` و حذف بیش از ۲٬۹۰۰ خط کد مرده و یتیم | کم تا متوسط |
| **P1** (بالا) | یکدست‌سازی ایمپورت ماژولی تصاویر به جای مسیرهای رشته‌ای `/src/assets/images/...`، اصلاح `preload`های غلط در `index.html`، جایگزینی `__dirname` با `import.meta.dirname` در `vite.config.ts` و حذف کپی مضاعف `copy-unbundled-src-assets` | `index.html`, `vite.config.ts`, `src/pages/AboutPage.tsx`, `src/i18n/translations.ts`, `src/utils/assetPreloader.ts` | مشکل قطعی | حذف دانلود اضافی Heroهای غلط، بهبود LCP/سئو، رفع هشدار بیلد Vite، کش‌باستینگ صحیح و حذف ۴.۱MiB تکرار فایل | متوسط |
| **P1** (بالا) | اصلاح نقص‌های دسترس‌پذیری و سئوی تصاویر: حذف کنترل‌های تودرتو در `EngineeringAccordion` و `TeamScrollGallery`، افزودن کنترل کیبورد به گیمبال `ProductDofBento`، اصلاح `alt` صفحه About و صفحه خانه (`HomePage.tsx:84`)، جایگزینی نام فایل‌های هَش‌شده (`image_bc0b9034.webp` و نام‌های timestamped) و `aria-invalid`/`autoComplete`/`aria-pressed` | `EngineeringAccordion.tsx`, `TeamScrollGallery.tsx`, `ProductDofBento.tsx`, `AboutPage.tsx`, `HomePage.tsx`, `ProductPage.tsx`, `ProductSpecMatrix.tsx` | مشکل قطعی | دستیابی به انطباق WCAG 2.1 Level AA، حذف موانع صفحه‌خوان و بهبود سئوی تصاویر | متوسط |
| **P1** (بالا) | یکپارچه‌سازی برندینگ و منبع واحد داده شرکت (ایجاد `src/config/site.ts` به عنوان Single Source of Truth برای `WaveloT.tech` / `Waveiot.tech B.V.`، اطلاعات تماس/ثبت هلندی، اصلاح تناقض Wave Blue / Signal Orange، جایگزینی ایمیل `@gmail.com` با ایمیل دامنه برند)، تایید اسامی واقعی تیم، اصلاح `package.json` (`react-example`), `metadata.json` (`Helder` / `GEMINI_API`) و `Info.md` و ترجمه رشته‌های جامانده `nl` | `package.json`, `metadata.json`, `Info.md`, `src/config/site.ts`, `src/i18n/translations.ts`, `HomePage.tsx`, `ProductPage.tsx`, `AboutPage.tsx`, `Footer.tsx`, `InteractiveLocationCard.tsx`, `TeamScrollGallery.tsx` | مشکل قطعی | رفع دوگانگی هویت برند، تقویت اعتبار محلی/تجاری، حذف بقایای قالب، و تکمیل بومی‌سازی هلندی | کم |
| **P1** (بالا) | افزودن `ErrorBoundary` سراسری و اطراف `EyeTrackerScene`، پیاده‌سازی Error State و دکمه Retry در صورت شکست بارگذاری `/models/operator.glb`، و حذف تایمر رهاشده `setCopied` در `InteractiveLocationCard` | `src/App.tsx`, `src/pages/HomePage.tsx`, `src/components/realisticOperator.ts`, `src/components/EyeTrackerScene.tsx`, `src/components/InteractiveLocationCard.tsx` | مشکل قطعی | جلوگیری از صفحه سفید (White Screen) در خطای زمان اجرا یا قطع شبکه | متوسط |
| **P1** (بالا) | تعویض `id`های ثابت SVG در `EyeTrackingLoader` با `useId()`، بازنشانی `imgError` در تغییر `variant` در `BrandLogo`، جلوگیری از دانلود موازی دوگانه `operator.glb` و محدودکردن پیش‌بارگذاری تهاجمی `assetPreloader` (با صف محدود و اولویت مسیر؛ حذف بارگذاری فوری ۲۱ تصویر و ۴.۶MiB GLB) | `src/components/EyeTrackingLoader.tsx`, `src/components/BrandLogo.tsx`, `src/utils/assetPreloader.ts` | مشکل قطعی / ریسک | رفع تداخل DOM، جلوگیری از قفل شدن لوگو روی fallback و رفع Over-fetching اولیه و ترافیک موازی | کم |
| **P1** (بالا - Responsive) | رفع سرریز افقی و برش در عرض `320px`: افزودن `flex-wrap` و کاهش padding در `OpticalAsciiTiles`، اجازه wrap یا تنظیم کوتاه‌تر `PrecisionButton` در `ProductPage`، افزودن `overflow-x-clip` به `HomePage`/`AboutPage` و بررسی عرض دکمه‌های `EyeTrackerScene` در `320px` و ارتفاع `EngineeringAccordion` در `1024px` | `OpticalAsciiTiles.tsx`, `PrecisionButton.tsx`, `ProductPage.tsx`, `HomePage.tsx`, `AboutPage.tsx`, `EyeTrackerScene.tsx`, `EngineeringAccordion.tsx` | مشکل قطعی | حذف کلیپ‌شدن دکمه‌ها و کنترل‌های کلیدی در موبایل کوچک (`320px`) و تبلت `1024px` | کم |
| **P2** (متوسط - Responsive) | بهبود تجربه لمسی و موبایل: افزایش ناحیه لمسی دکمه‌ها به حداقل `44px` (`Header` drawer، `Footer`، `EyeTrackerScene`، `InteractiveLocationCard`)، افزودن Body Scroll Lock و `max-h-[calc(100svh-4rem)] overflow-y-auto` به منوی موبایل، افزودن `viewport-fit=cover` و `env(safe-area-inset-*)` و یکسان‌سازی نمایش دکمه اسکرول Hero در `AboutPage` و متن راهنمای لمسی در موبایل | `index.html`, `Header.tsx`, `Footer.tsx`, `AboutPage.tsx`, `EyeTrackerScene.tsx`, `InteractiveLocationCard.tsx`, `ProductSpecMatrix.tsx` | ریسک بالقوه / بهبود | انطباق با استانداردهای لمسی موبایل، جلوگیری از برش منو در Landscape و پشتیبانی از ناچ آیفون | کم تا متوسط |
| **P2** (متوسط - سرعت/عملکرد) | افزودن `IntersectionObserver` به `EyeTrackerScene` (برای تعویق بارگذاری چانک/GLB تا نزدیک‌شدن به دید و توقف حلقه `rAF` و آپلود بافت‌ها در خارج از دید)، رعایت `prefers-reduced-motion`، فشرده‌سازی `operator.glb` (Draco/Meshopt)، تبدیل Heroهای `.jpg` و `nature_*.jpg` (`2.37 MB` به سایز متناسب `640×360` WebP)، Lazy-load کردن `ProductPage`/`AboutPage`، و افزودن `Cache-Control: immutable` + Brotli/Gzip در پیکربندی سرو استاتیک | `src/App.tsx`, `src/pages/HomePage.tsx`, `src/components/EyeTrackerScene.tsx`, `src/pages/ProductPage.tsx`, `public/models/operator.glb`, `src/assets/images/`, پیکربندی میزبان استاتیک | مشکل قطعی / بهبود | کاهش شدید حجم باندل اولیه به زیر ۳۰۰KB، حذف هشدار بیلد، کاهش مصرف باتری/GPU و بهبود LCP/INP | متوسط تا بالا |
| **P2** (متوسط) | افزودن Fallback/Polyfill برای `ctx.roundRect` در `eyeTrackerTextures.ts` و Fallback ارتفاع `min-h-screen` کنار `100svh` برای سازگاری با مرورگرهای قدیمی‌تر + تبدیل `loading="eager"` تصاویر زیرخط چین به `lazy` و افزودن `srcSet`/`sizes` به `ResilientImage` | `src/components/eyeTrackerTextures.ts`, `src/components/ResilientImage.tsx`, `src/pages/*.tsx` | ریسک بالقوه | جلوگیری از Crash مرورگرهای قدیمی‌تر (`Firefox < 112` / `Safari < 15.4`) و کاهش مصرف اینترنت موبایل | کم |
| **P2** (متوسط) | اصلاح سلسله‌مراتب سرفصل‌ها (`h1 -> h2 -> h3` در `HomePage`/`OpticalAsciiTiles` و `ProductPage`/`HardwareLoupeShowcase`)، جایگزینی `key={idx}` با کلید یکتای پایدار و `Date.now()` با شمارنده صعودی، افزودن صفحه 404 واقعی با کد وضعیت مناسب، و نگهداری زبان در URL | `src/App.tsx`, `src/pages/HomePage.tsx`, `src/pages/AboutPage.tsx`, `src/pages/ProductPage.tsx`, `src/components/OpticalAsciiTiles.tsx`, `src/components/HardwareLoupeShowcase.tsx`, `src/components/HeroInteractiveEye.tsx`, `src/components/KinematicMarquee.tsx` | مشکل قطعی | ساختار DOM و سئوی معنایی صحیح، حذف ریسک تداخل کلید/آیدی و حذف Soft-404 | کم |
| **P2** (متوسط - SEO) | بازطراحی زیرساخت سئو و چندزبانه‌سازی: مهاجرت از Hash به مسیرهای واقعی (`/`, `/product`, `/about` و `/nl/...`) همراه با Prerender/SSR برای خزنده، تبدیل ناوبری از `<button>` به `<a href>`، `<title>` و `<meta description>` اختصاصی برای هر صفحه و زبان، افزودن `og:image`/`og:url`/تگ‌های Twitter کامل، `canonical`، `hreflang` (`en`/`nl`/`x-default`)، `favicon`/`manifest`، فایل‌های واقعی `robots.txt` و `sitemap.xml`، اسکیماهای `JSON-LD` (`Organization`/`LocalBusiness` و `Product`) و رصد صفحه با آنالیتیکس سازگار با GDPR | `src/App.tsx`, `Header.tsx`, `Footer.tsx`, `index.html`, `public/`, پیکربندی بیلد/سرور | مشکل قطعی / بهبود | ایندکس‌پذیری واقعی تمام صفحات به زبان‌های EN و NL، رندر اشتراک‌گذاری صحیح و آماده شدن برای Search Console | متوسط تا بالا |
| **P2** (متوسط) | سخت‌سازی امنیتی و زنجیره تامین: حذف وابستگی‌های بلااستفاده (`express`, `dotenv`, `@google/genai`, `tsx`, `@types/express`, `autoprefixer`) و `.env.example`، یکدست‌سازی Lockfile و مستندسازی محیط‌ها (`dev`/`staging`/`prod`)، افزودن پیکربندی هدرهای امنیتی (`CSP`, `frame-ancestors 'none'`, `X-Content-Type-Options`, `HSTS`, `Referrer-Policy`, `Permissions-Policy`)، بررسی `allowedHosts`، میزبانی محلی فونت‌ها (Self-hosted برای حذف وابستگی CDN و انطباق GDPR)، قوانین ایزوله‌سازی `/api/*`، سرو انحصاری `dist/` در تولید و افزودن صفحه Privacy Policy / سیاست نگهداری داده GDPR | `package.json`, `.env.example`, `vite.config.ts`, `index.html`, `Footer.tsx`, پیکربندی میزبان استاتیک | مشکل قطعی / ریسک | کاهش سطح حمله زنجیره تامین، جلوگیری از Clickjacking و پاسخ `200 text/html` برای `/api/*`، و انطباق کامل با قوانین حریم خصوصی اروپا (AVG) | کم تا متوسط |
| **P3** (بهبود پایدار - معماری و کیفیت) | بازساختاری ماژولار و کنترل کیفیت کد: تفکیک `EyeTrackerScene.tsx` (`3,738` خط)، `eyeTrackerTextures.ts` (`1,954` خط) و `translations.ts` (`1,144` خط به همراه Code-splitting زبان‌های `en`/`nl`) به پوشه‌های تخصصی (`scene3d/`, `ui/`, `hooks/`, `services/`)؛ استخراج کامپوننت مشترک تعویض زبان و فرم ایمیل؛ افزودن `React.memo` و حذف تایمر ۵۵ms بوت؛ فعال‌سازی `<StrictMode>` در `main.tsx`؛ فعال‌سازی `strict: true`، `noUnusedLocals`، `noUnusedParameters` و `noUncheckedIndexedAccess` در `tsconfig.json` و رفع ۱۹+۱۱۲ خطای تایپی پنهان؛ راه‌اندازی ESLint + Prettier + تست‌های Vitest + Playwright + Lighthouse CI | `src/main.tsx`, `tsconfig.json`, `package.json`, `src/components/EyeTrackerScene.tsx`, `src/components/eyeTrackerTextures.ts`, `src/i18n/translations.ts`, `src/components/Header.tsx` | مشکل قطعی / پیشنهاد بهبود | رفع بدهی فنی بالا، جلوگیری از بازگشت کد مرده، کشف خطاهای تایپی/چرخه عمر و جلوگیری از رگرسیون بصری و عملکردی در تغییرات آینده | متوسط تا بالا |


