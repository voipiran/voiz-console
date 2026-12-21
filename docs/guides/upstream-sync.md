# راهنمای همگام‌سازی Voiz Console با OpDesk

این راهنما برای توسعه‌دهنده و دستیار هوش مصنوعی است. هدف دریافت تغییرات جدید OpDesk با حفظ نصب اختصاصی ایزابل و فارسی ویپ ایران است.

## محدوده و مخزن‌ها

- مخزن عمومی: `https://github.com/voipiran/voiz-console`
- مسیر محلی عمومی: `D:\Development\CallcenterPanel\ContactCenter\voipiran-ContactCenter`
- پروژهٔ اصلی: `https://github.com/Ibrahimgamal99/OpDesk`، شاخهٔ `main`
- در مخزن عمومی، `origin` به ویپ ایران و `upstream` به OpDesk اشاره می‌کند. ابتدا آدرس‌ها را با `git remote -v` بررسی کنید.
- نسخهٔ خصوصی `D:\Development\CallcenterPanel\console` و CONNECT در `voipiran-8` خارج از محدودهٔ این همگام‌سازی‌اند. بدون درخواست مستقل آن‌ها را تغییر ندهید.

## مواردی که باید حفظ شوند

فایل‌های زیر را با نسخهٔ عمومی پیش از همگام‌سازی به‌صورت Git blob مقایسه کنید. محتوای آن‌ها باید عیناً بماند.

- `README.md`، راهنمای اختصاصی ویپ ایران، باید عیناً حفظ شود.
- `install-console.sh` و `install.sh`
- `start.sh` و کل `voipiran-patch/`
- `scripts/prepare-offline-assets.sh`
- `.gitattributes` برای پایان خط LF اسکریپت‌های شل
- `.github/workflows/prepare-el8-offline-bundle.yml`
- `contactcenter.sh.bak` اگر در نسخهٔ عمومی وجود دارد

پوشهٔ `offline-assets/` متعلق به بستهٔ نصب ایزابل ۵ روی EL8 x86_64 است. آن را از نسخهٔ عمومی حفظ کنید. اگر وابستگی‌های برنامه تغییر کرده‌اند، فقط دارایی‌های لازم را با آزمون و checksum سازگار به‌روز کنید. فایل نصب را برای دور زدن مشکل کش تغییر ندهید.

نصب اصلی از `install-console.sh` و سپس `voipiran-patch/apply.sh` استفاده می‌کند. فرانت‌اند روی سرور تولید ساخته نمی‌شود و `frontend/dist/` باید از قبل آماده و در Git ثبت شده باشد. `start.sh` اختصاصی نیز از ساخت مجدد فرانت‌اند هنگام شروع سرویس جلوگیری می‌کند.

## فارسی و RTL

- ترجمه‌های موجود در `frontend/src/i18n/locales/fa/translation.json` را برای کلیدهای دارای معنای یکسان حفظ کنید. کلیدهای جدید را از OpDesk بگیرید و کیفیت ترجمه را بررسی کنید.
- متن انگلیسی و جای‌گذارهایی مانند `{{brand}}` و `{{files}}` را مقایسه کنید. ترجمهٔ قدیمی نباید جای‌گذار مورد نیاز نسخهٔ جدید را حذف کند.
- `frontend/src/i18n/index.ts` باید فارسی را برای کاربر بدون انتخاب ذخیره‌شده پیش‌فرض قرار دهد و برای فارسی و عربی جهت RTL را فعال کند. سایر زبان‌ها و پشتیبانی نام تجاری OpDesk را حفظ کنید.
- CSS و مؤلفه‌های جدید را با RTL بررسی کنید. کل فایل‌های CSS یا مؤلفه‌های قدیمی را روی نسخهٔ جدید کپی نکنید. به‌ویژه ترتیب صفحه‌کلید شماره‌گیر باید LTR بماند.
- راهنمای نصب `README.md` را از نسخهٔ عمومی پیش از همگام‌سازی عیناً حفظ کنید. آن را با README پروژهٔ OpDesk جایگزین یا بازنویسی نکنید. تغییر محتوای آن فقط با درخواست مالک انجام شود.

## مراحل کار

### ۱. آماده‌سازی

در PowerShell از ریشهٔ مخزن عمومی اجرا کنید.

~~~powershell
git status --short --branch
git remote -v
git fetch origin
git fetch upstream
git log -5 --oneline origin/main
git log -5 --oneline upstream/main
git rev-list --left-right --count origin/main...upstream/main
~~~

اگر تغییر محلی یا شاخهٔ جلوتر وجود دارد، آن را بررسی کنید و فایل کاربر را پاک نکنید. سپس از آخرین `origin/main` یک شاخهٔ پشتیبان و یک شاخهٔ همگام‌سازی بسازید. نام تاریخ را برای هر نوبت عوض کنید.

~~~powershell
git switch main
git merge --ff-only origin/main
git branch backup/pre-opdesk-YYYYMMDD
git switch -c sync/opdesk-YYYYMMDD
git rev-parse HEAD
git rev-parse upstream/main
~~~

شناسهٔ مرحلهٔ قبل را به‌عنوان `BASE` یادداشت کنید. در دستورات بعدی به‌جای `BASE` شناسهٔ واقعی را قرار دهید.

### ۲. بررسی و ادغام

~~~powershell
git diff --stat BASE upstream/main
git diff --name-status BASE upstream/main
git merge --no-ff --no-commit upstream/main
git status
~~~

اگر Git اعلام کرد همه‌چیز به‌روز است، ادغام جدیدی برای ثبت وجود ندارد. در صورت تداخل، هر فایل را بررسی کنید. کد قابلیت‌ها را با نسخهٔ جدید OpDesk هماهنگ کنید و تغییرات اختصاصی شناخته‌شده را حفظ کنید. سایر تغییرات محلی را پیش از کنار گذاشتن بررسی کنید. از `reset --hard`، force push و انتخاب دسته‌جمعی `ours` یا `theirs` خودداری کنید.

برای بازگرداندن فایل‌های نصب محافظت‌شده از نسخهٔ پیشین، فقط مسیرهای موجود را از `BASE` بازیابی کنید.

~~~powershell
git restore --source=BASE --staged --worktree -- README.md install-console.sh install.sh start.sh voipiran-patch scripts/prepare-offline-assets.sh .gitattributes
git diff --cached BASE -- README.md install-console.sh install.sh start.sh voipiran-patch scripts/prepare-offline-assets.sh .gitattributes
~~~

فایل‌های محافظت‌شدهٔ دیگر و دارایی‌های آفلاین را نیز جداگانه بررسی کنید. تفاوت مجاز دارایی‌ها باید توضیح‌پذیر و آزمایش‌شده باشد. اگر ادغام نیازمند تغییر اسکریپت نصب است، توقف کنید و موضوع را با مالک پروژه مطرح کنید.

ادغام قبلی در کامیت `ca14f09` تاریخچهٔ هر دو پروژه را حفظ کرده است. ساخت درختی از OpDesk و بازگرداندن فایل‌های اختصاصی در نوبت گذشته انجام شد. اگر این روش را دوباره انتخاب می‌کنید، پیش از جایگزینی درخت، همهٔ تغییرات عمومی پس از نقطهٔ مشترک را بررسی کنید. روش جایگزینی کامل می‌تواند تغییرات اختصاصی جدید را از بین ببرد.

### ۳. خروجی و وابستگی‌های آفلاین

در پوشه‌های `frontend` و `backend` با نسخهٔ Node و npm مطابق بستهٔ نصب آزمایش کنید. در آخرین نوبت، Node 24.22.2 و npm 11 استفاده شد.

~~~powershell
cd frontend
npm ci --no-audit --no-fund
npm run build
cd ../backend
npm ci --no-audit --no-fund
npm run build
npm test -- --runInBand
cd ..
~~~

اگر `npm ci` به ناسازگاری فایل قفل خطا داد، در یک شاخهٔ آزمایشی فایل قفل را با npm سازگار اصلاح کنید و دوباره `npm ci` را اجرا کنید. تغییر وابستگی‌های مستقیم نیازمند بررسی جداگانه است.

خروجی جدید `frontend/dist/` را بررسی کنید. این مسیر ممکن است در Git نادیده گرفته شود و برای ثبت آن به `git add -f -- frontend/dist` نیاز باشد. خروجی قدیمی با هش متفاوت نباید همراه خروجی جدید باقی بماند.

اگر lockfile بک‌اند تغییر کرده است، کش npm آفلاین را با Node 24 و npm سازگار روی Linux x86_64 / EL8 بازسازی کنید. اسکریپت `scripts/prepare-offline-assets.sh` و workflow به نام **Prepare EL8 offline bundle** مسیر استاندارد آماده‌سازی‌اند. بستهٔ ساخته‌شده را پیش از انتشار بررسی کنید. هنگام بسته‌بندی کش، پوشه‌های tar باید برای مالک قابل نوشتن باشند. checksum فایل `npm-cache-linux-x64.tar.gz` را در `offline-assets/el8-x86_64/contactcenter-runtime/SHA256SUMS` به‌روز کنید. سایر checksumها باید با فایل‌های واقعی برابر بمانند.

در لینوکس کش آرشیوشده را در پوشهٔ موقت استخراج کنید و از ریشهٔ `backend` دستور `npm ci --offline --cache <cache-directory>` و سپس ساخت را اجرا کنید. آزمون آنلاین به‌تنهایی کافی نیست. فایل‌های محرمانه، `.env`، کلیدها، `node_modules` و لاگ‌ها را ثبت نکنید.

### ۴. اعتبارسنجی و انتشار

- `bash -n` را برای تک‌تک اسکریپت‌های نصب و راه‌اندازی اجرا کنید.
- `sha256sum -c SHA256SUMS` را در پوشه‌های دارایی آفلاین اجرا کنید.
- ساخت فرانت‌اند، ساخت بک‌اند و تست‌های بک‌اند را روی Linux اجرا کنید. آزمون روی Windows ممکن است در symlink و مسیرهای لینوکس شکست بخورد.
- RTL، شماره‌گیر، ورود و ترجمه‌های جدید را در رابط کاربری بررسی کنید.
- نصب واقعی و به‌روزرسانی را در محیط آزمایشی Issabel 5 بررسی کنید. اجرای نصب روی PBX تولید می‌تواند سرویس‌ها، nginx و پایگاه داده را تغییر دهد. بدون مجوز جداگانه روی سرور تولید اجرا نکنید.
- با `git diff --cached BASE` و `git diff --check` تغییرات را بازبینی کنید. فقط فایل‌های موردنظر را stage کنید.
- شاخهٔ آزمایشی را push کنید و نتیجهٔ CI را بررسی کنید. انتقال به `main` و انتشار عمومی به مجوز کاربر نیاز دارد. تاریخچه را بازنویسی نکنید.
- پس از انتشار، نسخهٔ محلی عمومی را با `git fetch origin` و `git merge --ff-only --no-overwrite-ignore origin/main` به‌روز کنید. اگر فایل محلی مانع است، آن را حفظ و گزارش کنید.

## سابقهٔ مبنا

در همگام‌سازی ۲۰۲۶-۱۲-۲۱، OpDesk در `75974bd` بررسی شد. ادغام `ca14f09` تاریخچهٔ عمومی و upstream را نگه داشت. اصلاح مجوز آرشیو کش در `81535c5` و اصلاح راهنمای نصب در `570322d` انجام شد.

آزمون GitHub Actions روی شاخهٔ `test/opdesk-sync-2026-12-21` با Node 24، ساخت فرانت‌اند، نصب آفلاین و ساخت بک‌اند، بررسی نحو اسکریپت‌ها و ۱۳۲۷ تست بک‌اند را با موفقیت گذراند. نصب واقعی روی PBX آزمایش نشده بود. برای نوبت بعد نتایج تازه را ثبت کنید.
