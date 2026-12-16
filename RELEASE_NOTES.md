# LMG OS 2.0 — Release notes / یادداشت انتشار

**Minesword Team · Repair, Customize & Gaming**

## English
LMG OS 2.0 is the biggest update so far.

**What is new**
- **Repair:** if the system cannot start it opens a repair screen by itself (terminal, restore a backup, continue booting, repair). Repair replaces damaged system files with healthy ones from the ISO copy kept on your disk; your files stay untouched. "LMG OS Repair Options" is in the boot menu.
- **Backup and Accounts** in the Control Panel (create and manage users).
- **LMG Customize:** colours, boot and shutdown screens, cursor, start button, icons, start menu and desktop layout. The name "LMG OS" always stays.
- **New sidebar** with widgets you choose, its side and its width.
- **LMG Game Center:** native, Wine and Steam games in one place, launch animation, lighter system while playing, FPS / CPU / GPU / temperature overlay, games started from anywhere are noticed, many Wine fixes.
- **New Task Manager** and **new Package Manager**; LMG Store installs are more reliable with a truthful progress bar.
- **LMG Driver:** drivers (gaming drivers too) install without a restart where the hardware allows it; printers are set up by themselves.
- **LMG Connector** problems fixed. **MineSword Office** and **MineCoder** are included.
- **New boot animation**, a shutdown animation that always plays fully, smoother animations; many reported bugs fixed (white file dialogs, blue console screen at boot, installing downloaded drivers).

**Upgrading:** from 1.x open Control Panel → LMG Update, or boot the 2.0 ISO and choose **Upgrade**. Your files, settings and programs are kept; back up important data first and keep at least 5 GB free.

**Files in this release:** `LMG-OS-2.0-amd64.iso` and its `.sha256`. Check it with `sha256sum -c LMG-OS-2.0-amd64.iso.sha256`.

**Known limitations:** still a beta; report bugs to minesword.team.iran@gmail.com with your computer model and a photo of the error.

## فارسی
LMG OS 2.0 بزرگ‌ترین به‌روزرسانی تا امروز است.

**تازه‌ها**
- **تعمیر (Repair):** اگر سیستم روشن نشود خودش به صفحهٔ تعمیر می‌رود (ترمینال، بازگردانی بکاپ، ادامهٔ بوت، تعمیر). تعمیر فایل‌های خراب را با فایل‌های سالم نسخهٔ ISO روی دیسک عوض می‌کند و فایل‌های شما دست نمی‌خورد. گزینهٔ «LMG OS Repair Options» در منوی بوت هست.
- **بکاپ و مدیریت حساب‌ها** در پنل کنترل.
- **LMG Customize:** رنگ‌ها، صفحهٔ بوت و خاموشی، ماوس، دکمهٔ شروع، آیکن‌ها، منوی شروع و چیدمان دسکتاپ. نام «LMG OS» همیشه می‌ماند.
- **سایدبار جدید** با ویجت‌های انتخابی، جا و عرض قابل تنظیم.
- **LMG Game Center:** بازی‌های بومی، Wine و Steam در یک جا، انیمیشن شروع، سیستم سبک‌تر هنگام بازی، نمایش FPS و پردازنده و گرافیک و دما، شناسایی بازی‌هایی که از هرجا باز می‌شوند، اصلاحات زیاد Wine.
- **تسک‌منیجر جدید** و **پکیج‌منیجر جدید**؛ نصب از LMG Store مطمئن‌تر شد و نوار پیشرفت واقعی است.
- **LMG Driver:** درایورها (حتی درایور بازی) تا جایی که سخت‌افزار اجازه بدهد بدون ریستارت نصب می‌شوند؛ چاپگرها خودکار راه‌اندازی می‌شوند.
- مشکلات **LMG Connector** رفع شد. **MineSword Office** و **MineCoder** همراه سیستم است.
- **انیمیشن بوت جدید**، انیمیشن خاموشی که همیشه کامل پخش می‌شود، انیمیشن‌های روان‌تر؛ باگ‌های زیادی رفع شد (پنجره‌های سفید انتخاب فایل، صفحهٔ آبی کنسول هنگام بوت، نصب درایورهای دانلودشده).

**آپگرید:** از 1.x در پنل کنترل ← LMG Update، یا ISO نسخهٔ 2.0 را بوت و در نصاب **Upgrade** را انتخاب کنید. فایل‌ها، تنظیمات و برنامه‌ها می‌مانند؛ قبلش از داده‌های مهم بکاپ بگیرید و دست‌کم ۵ گیگابایت فضای آزاد داشته باشید.

**فایل‌های این ریلیز:** `LMG-OS-2.0-amd64.iso` و `.sha256` آن. با `sha256sum -c LMG-OS-2.0-amd64.iso.sha256` بررسی کنید.

**محدودیت‌های شناخته‌شده:** هنوز بتا است؛ باگ‌ها را با مدل کامپیوتر و عکس خطا به minesword.team.iran@gmail.com بفرستید.

---

# LMG OS 1.2 — Release notes / یادداشت انتشار

**Minesword Team · November 19, 2026 / ۲۸ آبان ۱۴۰۵**

## English
LMG OS 1.2 is the latest version: security, Windows gaming and a new look.

**What is new**
- **Ultimate Security (Alt+F3):** a cancellable 5-second countdown, then the computer is cut off from the world (internet, Wi-Fi, Bluetooth, location; network, camera and USB-storage drivers unloaded and blocked). Alt+F3 again (admin password) or a restart turns it off.
- **USB Guard:** a USB device is checked before you get access (BadUSB detection, file-system check and repair, malware-pattern scan).
- **Quiet security hardening:** safer kernel and network defaults that do not change how you work; Wine, games, VPNs and developer tools keep working.
- **LMG Driver:** finds the drivers, firmware and gaming tools that fit this computer and installs them after a restart.
- **Windows gaming:** Windows Gaming card, DXVK set up automatically for Wine programs, FPS fallback, Wine drive mapping (C:, D:… show your real folders and drives).
- **LMG Connector:** control the computer from an Android phone over Wi-Fi, LAN cable or hotspot, and send files and text both ways. Android app 1.2 is included.
- **"Program not responding" window** after 10 seconds (Wine programs and games are ignored); **better laptop battery** with TLP.
- **New look:** neon window frame, new shutdown and restart animation, sidebar that fits the screen, LMG wallpaper.
- **Online installer:** a small ISO (about 250 MB) that downloads the newest LMG OS while installing; it shows no version number.
- Sturdier system: health report in System Test, repaired package-database trigger problem, Korean font.

**Upgrading:** from 1.0 or 1.1 open Control Panel → LMG Update, or boot the 1.2 ISO and choose **Upgrade** in the installer. Your files, settings and programs are kept; back up important data first.

**Files in this release:** `LMG-OS-1.2-amd64.iso` and its `.sha256` (no GPG signature for 1.2 yet; the 1.1 file is signed). Check it with `sha256sum -c LMG-OS-1.2-amd64.iso.sha256`. Write it to a USB drive with Rufus (DD mode), balenaEtcher or `dd`. The online installer is `LMG-OS-online-amd64.iso`.

**Known limitations**
- Still a beta: report bugs to minesword.team.iran@gmail.com with your computer model and a photo of the error.
- Bluetooth, fast boot and Windows programs through Wine depend on your hardware and may not work everywhere.

## فارسی
LMG OS 1.2 آخرین نسخه است: امنیت، بازی ویندوزی و ظاهر جدید.

**تازه‌ها**
- **امنیت نهایی (Alt+F3):** شمارش معکوس ۵ ثانیه‌ای (قابل لغو) و بعد کامپیوتر از دنیای بیرون جدا می‌شود (اینترنت، وای‌فای، بلوتوث، مکان؛ درایورهای شبکه، دوربین و حافظهٔ USB خارج و مسدود می‌شوند). با Alt+F3 دوباره (با رمز مدیر) یا ریستارت خاموش می‌شود.
- **نگهبان USB:** هر دستگاه USB پیش از دسترسی شما بررسی می‌شود (تشخیص BadUSB، بررسی و تعمیر سیستم فایل، اسکن الگوهای بدافزار).
- **سخت‌سازی بی‌صدای امنیت:** پیش‌فرض‌های امن‌تر هسته و شبکه بدون تغییر در روش کار؛ Wine، بازی‌ها، VPN و ابزارهای برنامه‌نویسی کار می‌کنند.
- **LMG Driver:** درایورها، فریمور و ابزارهای بازی مناسب این کامپیوتر را پیدا می‌کند و بعد از ریستارت نصب می‌کند.
- **بازی ویندوزی:** کارت بازی ویندوزی، راه‌اندازی خودکار DXVK برای Wine، نمایش FPS جایگزین و نگاشت درایوهای Wine (C:، D:… پوشه‌ها و درایوهای واقعی شما).
- **LMG Connector:** کنترل کامپیوتر از گوشی اندروید با وای‌فای، کابل شبکه یا هات‌اسپات و ارسال فایل و متن در دو جهت. برنامهٔ اندروید 1.2 همراه ISO است.
- **پنجرهٔ «برنامه پاسخ نمی‌دهد»** بعد از ۱۰ ثانیه (برنامه‌های Wine و بازی‌ها نادیده گرفته می‌شوند)؛ **باتری بهتر لپ‌تاپ** با TLP.
- **ظاهر جدید:** قاب نئونی پنجره، انیمیشن جدید خاموش و ریستارت، نوار کناری سازگار با صفحه، والپیپر LMG.
- **نصب‌کنندهٔ آنلاین:** ISO کوچک (حدود ۲۵۰ مگابایت) که هنگام نصب جدیدترین LMG OS را دانلود می‌کند؛ شماره نسخه نشان نمی‌دهد.
- سیستم محکم‌تر: گزارش سلامت در تست سیستم، تعمیر مشکل trigger پایگاه بسته‌ها، فونت کره‌ای.

**ارتقا:** از 1.0 یا 1.1 در پنل کنترل ← LMG Update، یا ISO نسخهٔ 1.2 را بوت کنید و در نصب‌کننده **Upgrade** را بزنید. فایل‌ها، تنظیمات و برنامه‌هایتان می‌مانند؛ قبلش از داده‌های مهم پشتیبان بگیرید.

**فایل‌های این انتشار:** `LMG-OS-1.2-amd64.iso` و `.sha256` آن (برای 1.2 هنوز امضای GPG نداریم؛ فایل 1.1 امضا شده است). با `sha256sum -c LMG-OS-1.2-amd64.iso.sha256` بررسی کنید. با Rufus (حالت DD)، balenaEtcher یا `dd` روی فلش بنویسید. نصب‌کنندهٔ آنلاین `LMG-OS-online-amd64.iso` است.

**محدودیت‌های شناخته‌شده**
- هنوز بتا است: اشکال‌ها را با مدل کامپیوتر و عکس خطا به minesword.team.iran@gmail.com بفرستید.
- بلوتوث، Fast boot و برنامه‌های ویندوز با Wine به سخت‌افزار شما بستگی دارند و ممکن است همه‌جا کار نکنند.

---

# LMG OS 1.1 — Release notes / یادداشت انتشار

**Minesword Team · November 5, 2026 / ۱۴ آبان ۱۴۰۵**

## English
LMG OS 1.1 is a big update to 1.0: a fully Persian system option, a graphical Package Manager, in-place upgrades that keep your files, a new first-run Welcome and many fixes.

**What is new**
- **Persian for the whole system:** pick Persian from the taskbar language button and the desktop, menus and apps switch language, keyboard layouts (US + Persian, Alt+Shift) and Persian Firefox are set up, and Persian text no longer mixes up with English words in the middle of a sentence
- **Upgrade without losing your data:** the installer finds an older LMG OS and offers an upgrade that keeps your files, settings and programs; upgrades can also be downloaded and applied from the Control Panel with an animated upgrade screen
- **Package Manager (graphical):** search, install and remove programs; the packages that make up LMG OS are locked and can never be removed by mistake
- **New first-run Welcome:** after a fresh install or an upgrade it greets you in 24 languages, then walks you through language, rules, customization, safety and a guided tutorial
- **Android-style desktop folders:** drop an app on another app to make a folder; folders open in the middle of the screen with an animation and a neon-blue edge. Two folders come ready: **LMG Apps** and **Minesword Apps**
- **Customization:** wallpaper gallery with 9 wallpapers, a "Fancy animations" switch, a neon frame around the taskbar, the sidebar can be switched off, Settings is its own app
- **LMG Connector:** link an Android phone to the computer
- **More Gaming Mode**, a new Control Panel logo, a Task Manager icon, Bluetooth enabled out of the box
- **Update screen:** the restore-previous-version animation now starts correctly and Alt+F4 can no longer close it halfway
- All LMG apps are in the Start menu favorites and on the desktop; the calculator has a proper name

**Upgrading from 1.0:** boot this ISO, choose **Upgrade** in the installer when it finds LMG OS 1.0 (or **Install** for a clean install). Back up your data first.

**Files in this release:** `LMG-OS-1.1-amd64.iso` and its `.sha256`. Check it with `sha256sum -c LMG-OS-1.1-amd64.iso.sha256`. Write it to a USB drive with Rufus (DD mode), balenaEtcher or `dd`.

**Known limitations**
- Still a beta: please report bugs to minesword.team.iran@gmail.com with your computer model and a photo of the error.
- Not every menu is translated: parts of XFCE that have no Persian translation stay in English. A Persian (Jalali) calendar is not included yet.
- The first-run tutorial and the LMG apps are in English and Persian; the greeting is in 24 languages.
- Bluetooth, fast boot and Windows programs through Wine depend on your hardware and may not work everywhere.

## فارسی
LMG OS 1.1 یک به‌روزرسانی بزرگ نسبت به 1.0 است: امکان فارسی‌شدن کل سیستم، مدیر بسته‌ی گرافیکی، ارتقا بدون از دست رفتن فایل‌ها، صفحه‌ی خوش‌آمد جدید و اصلاح‌های زیاد.

**تازه‌ها**
- **فارسی برای کل سیستم:** از دکمه‌ی زبان در نوار وظیفه فارسی را انتخاب کنید؛ دسکتاپ، منوها و برنامه‌ها فارسی می‌شوند، چیدمان کیبورد (انگلیسی + فارسی با Alt+Shift) و Firefox فارسی تنظیم می‌شود و متن فارسی دیگر با کلمه‌های انگلیسی وسط جمله قاطی نمی‌شود
- **ارتقا بدون از دست دادن داده:** نصب‌کننده LMG OS قدیمی را پیدا می‌کند و ارتقایی پیشنهاد می‌دهد که فایل‌ها، تنظیمات و برنامه‌هایتان را نگه می‌دارد؛ ارتقا را از پنل کنترل هم می‌شود دانلود و اجرا کرد، با صفحه‌ی انیمیشن ارتقا
- **مدیر بسته (گرافیکی):** جست‌وجو، نصب و حذف برنامه؛ بسته‌های اصلی LMG OS قفل هستند و به‌اشتباه حذف نمی‌شوند
- **صفحه‌ی خوش‌آمد جدید:** بعد از نصب تازه یا ارتقا با ۲۴ زبان به شما خوش‌آمد می‌گوید و بعد زبان، قوانین، شخصی‌سازی، امنیت و آموزش گام‌به‌گام را نشان می‌دهد
- **پوشه‌های دسکتاپ به سبک اندروید:** یک برنامه را روی برنامه‌ی دیگر بیندازید تا پوشه ساخته شود؛ پوشه با انیمیشن در وسط صفحه و با لبه‌ی آبی نئونی باز می‌شود. دو پوشه آماده است: **LMG Apps** و **Minesword Apps**
- **شخصی‌سازی:** گالری ۹ والپیپر، کلید «انیمیشن‌های فانتزی»، قاب نئونی دور نوار وظیفه، امکان خاموش کردن نوار کناری، تنظیمات به‌صورت برنامه‌ی جدا
- **LMG Connector:** اتصال گوشی اندروید به کامپیوتر
- حالت گیمینگ کامل‌تر، لوگوی جدید پنل کنترل، آیکن مدیر وظایف، بلوتوث فعال از ابتدا
- **صفحه‌ی آپدیت:** انیمیشن برگرداندن نسخه‌ی قبلی درست شروع می‌شود و Alt+F4 دیگر آن را نیمه‌کاره نمی‌بندد
- همه‌ی برنامه‌های LMG در علاقه‌مندی‌های منوی شروع و روی دسکتاپ هستند؛ ماشین‌حساب نام درست دارد

**ارتقا از 1.0:** این ISO را بوت کنید و وقتی نصب‌کننده LMG OS 1.0 را پیدا کرد **Upgrade** را بزنید (یا برای نصب تمیز **Install**). قبلش از اطلاعاتتان پشتیبان بگیرید.

**فایل‌های این انتشار:** `LMG-OS-1.1-amd64.iso` و فایل `.sha256` آن. با `sha256sum -c LMG-OS-1.1-amd64.iso.sha256` بررسی کنید. با Rufus (حالت DD)، balenaEtcher یا `dd` روی فلش بنویسید.

**محدودیت‌های شناخته‌شده**
- هنوز بتا است: لطفاً اشکال‌ها را با مدل کامپیوتر و عکس خطا به minesword.team.iran@gmail.com بفرستید.
- همه‌ی منوها ترجمه نشده‌اند: بخش‌هایی از XFCE که ترجمه‌ی فارسی ندارند انگلیسی می‌مانند. تقویم شمسی هنوز نیست.
- آموزش اولیه و برنامه‌های LMG انگلیسی و فارسی هستند؛ خوش‌آمدگویی به ۲۴ زبان است.
- بلوتوث، Fast boot و برنامه‌های ویندوز با Wine به سخت‌افزار شما بستگی دارند و ممکن است همه‌جا کار نکنند.

---

# LMG OS 1.0 — Release notes / یادداشت انتشار

**Minesword Team · October 30, 2026 / ۸ آبان ۱۴۰۵**

## English
LMG OS 1.0 is the first public release: a new Linux based on Debian 13 + XFCE with a black and neon-blue look.

**What is new**
- Neon theme, boot splash, Welcome and Shutting-down screens, taskbar, slide-in sidebar, smooth window animations
- LMG OS Control Panel and an interactive Tutorial
- Update system: downloads first, installs before the desktop starts, **restore previous version**
- Gaming Mode and Light mode; system sounds
- USB scanner (optional, off by default) with drive check and repair
- Auto-login switch in Settings (off by default); the installed system asks for the password at start
- Windows programs through Wine / Bottles
- Installer without password strength rules (you choose your own password)

**Files in this release:** the ISO (possibly in parts), its `.sha256`, `MANUAL.en.md`, `MANUAL.fa.md`.

**Known limitations**
- Beta: please report bugs to minesword.team.iran@gmail.com with your computer model and a photo of the error.
- Control Panel and Tutorial are in English and Persian only.
- Fast boot is experimental. Not every Windows program works with Wine.
- The USB scanner cannot find every malicious device or file.

## فارسی
LMG OS 1.0 اولین انتشار عمومی است: یک لینوکس جدید بر پایه‌ی Debian 13 و XFCE با ظاهر مشکی و آبی نئونی.

**تازه‌ها**
- تم نئونی، صفحه‌ی بوت، صفحه‌های خوش‌آمد و خاموشی، نوار وظیفه، نوار کناری کشویی، انیمیشن نرم پنجره‌ها
- پنل کنترل LMG OS و آموزش تعاملی
- سیستم آپدیت: اول دانلود، نصب پیش از بالا آمدن دسکتاپ، **برگرداندن نسخه‌ی قبلی**
- حالت گیمینگ و حالت Light؛ صداهای سیستم
- اسکنر USB (اختیاری، پیش‌فرض خاموش) با بررسی و تعمیر فلش
- کلید ورود خودکار در تنظیمات (پیش‌فرض خاموش)؛ سیستم نصب‌شده هنگام روشن شدن رمز می‌پرسد
- برنامه‌های ویندوز با Wine / Bottles
- نصب‌کننده بدون محدودیت سختی رمز (رمز را خودتان انتخاب می‌کنید)

**فایل‌های این انتشار:** ISO (شاید در چند بخش)، فایل `.sha256`، `MANUAL.en.md` و `MANUAL.fa.md`.

**محدودیت‌های شناخته‌شده**
- بتا: لطفاً اشکال‌ها را با مدل کامپیوتر و عکس خطا به minesword.team.iran@gmail.com بفرستید.
- پنل کنترل و آموزش فقط انگلیسی و فارسی هستند.
- Fast boot آزمایشی است. همه‌ی برنامه‌های ویندوز با Wine کار نمی‌کنند.
- اسکنر USB نمی‌تواند هر دستگاه یا فایل مخربی را پیدا کند.
