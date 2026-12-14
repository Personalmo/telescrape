# bug.md — TeleScrape (نسخه‌ی ۲ فشرده — ۲۰۲۶-۱۱-۲۸)

فهرست باگ‌ها + قواعد ایجنت‌ها — فارسی، UTF-8.
این فایل در کامیت f235be8 (۲۰۲۶-۱۰-۲۸ ۱۲:۰۱) عمداً خالی شد تا پس از بسته‌شدن
همه‌ی مواردِ قبلی (NB-1…NB-22) از نو شروع شود. شماره‌گذاری ادامه دارد (NB-23 به بعد).

## قواعد ایجنت‌ها (پیش از هر تغییری بخوانید)
- پوش فقط به main؛ هر فیکس یک کامیت جدا با پیام `fix: NB-xx — …` (فارسی، سبک موجود).
- قبل از پوش `ast.parse`، بعد از هر فیکس `python telescrape.py --selftest` (هر دو سوئیت).
  در محیط بدون پایتون: مرور دستی + fetch-back بایت‌دقیق (blob SHA) و ذکر صادقانه.
- هر پیام رابط کاربر جدید دوزبانه fa/en.
- هیچ سکریتی در ریپو/API/لاگ. ریلیز/تگ فقط با دستور صریح کاربر.
- PROJECT_HANDOFF.txt هرگز حذف نمی‌شود؛ در پایان هر جلسه گزارش جلسه به آن اضافه می‌شود.
- فایل بزرگ (>۶۴KB) را تکه‌تکه بخوانید؛ نسخه‌ی محلی را قبل از ویرایش از ریموت بگیرید.

---

## 📜 بایگانی تیک‌شده (نسخه‌ی ۲ فشرده — ۲۰۲۶-۱۱-۲۸)

این فایل در کامیت `15d64dfe` (NB-52) و بعد یک‌بار در ۲۰۲۶-۱۱-۲۸ فشرده شد: bug.md
به ۱۰۴,۵۲۸ بایت رسیده بود — بالای سقفِ امنِ ~۶۴KB ابزار پوش (درس NB-52/ NB-59
ریپوی WhisperSub: پوشِ فایل بزرگ بی‌صدا truncate می‌شود). شرح کامل + روش فیکس +
تست هر آیتم در تاریخچهٔ git همین فایل (نسخه‌های پیش از فشرده‌سازی) محفوظ است؛
اینجا فقط شناسه + تیتر + هش فیکس می‌ماند. هیچ آیتمی باز نیست.

- **NB-23** 🟠 بلوک تکراری «شمارش→هدر→پرسش» در start_chat (مسیر CLI) — فیکس `3bc7596`
- **NB-24** 🟠 drive.mount بی‌قید در پروسه‌ی فرزند وب (App.__init__) — فیکس `5ce2562`
- **NB-25** 🟡 نشت آمار اسکرپ قبلی در صفحه‌ی پیشرفت — فیکس `e8b6f77`
- **NB-26** 🟠 _connect_and_flow داخل LOCK در api_login_start (فریز کل UI) — فیکس `1b7a7ec`
- **NB-27** 🟡 FloodWait روی send_code فاز را need_code می‌کرد بدون ارسال کد — فیکس `f27bdbb`
- **NB-28** 🟡 tg_call: FloodWait سهمیه‌ی تلاش را می‌سوزاند — فیکس `7d0c4cc`
- **NB-29** 🟡 فرانت هیچ‌گاه job.error را نشان نمی‌داد — فیکس `a8436bc`
- **NB-30** 🟠 قطع کلاینت مرده داخل LOCK در api_login_start — فیکس `6fe0ad6`
- **NB-31** 🟠 شکست/ردِ restore بکاپ سشن در مسیر وب هرگز به UI نمی‌رسید — فیکس `6682a12`
- **NB-32** 🟡 خطای شبکه در چند عملیات فرانت کاملاً بی‌صدا بود — فیکس `04e1ce6`
- **NB-33** 🔵 زیپ نیمه‌ساختهٔ .tmp در لیست «زیپ‌های قبلی» و قابل دانلود بود — فیکس `16f5d9d`
- **NB-34** 🟡 تنها promise بی‌سرپرست فرانت در showMain — فیکس `0bc01a2`
- **NB-35** 🔵 فرم 2FA بدون گارد busy — فیکس `5c9b970`
- **NB-36** 🔵 شمارش معکوسِ FloodWait لاگین هرگز رسم نمی‌شد — فیکس `9419ab6`
- **NB-37** 🔵 عدد کهنِ «موتور ۴۶ تست» در نوت‌بوک/COLAB.md (واقعی: ۵۱) — فیکس `852c144`
- **NB-38** 🟡 state.json جلوتر از بافر متن می‌رفت — فیکس `18fbb8e`
- **NB-39** 🟡 بن‌بست لاگین وب: get_me بعد از ورودِ موفق fail شود — فیکس `df4f11e`
- **NB-40** 🔵 دکمهٔ 📤 انتقال زیپ بدون گارد busy — فیکس `0ef74dc`
- **NB-41** 🟡 return زودهنگامِ «مقصد خالی» در moveZip، دکمه را برای همیشه قفل می‌کرد — فیکس `a1da797`
- **NB-42** 🔵 لایهٔ وب `ts.USE_DRIVE=True` می‌گذاشت و `--cli` آن را به ارث می‌برد — فیکس `f26360b`
- **NB-43** 🟡 preview.html کهنه بود (فاقد فیکس‌های NB-25…NB-41) — فیکس `dea95b1`
- **NB-44** 🔵 بستن دیالوگ‌ها بدون گارد در مرورگرهای بدون showModal — فیکس `e1cc4dc`
- **NB-45** 🟠 مرگِ دائمی «گزارش زنده» پس از ریستارت سرور (lastSeq صعودی) — فیکس `50e2643`
- **NB-46** 🔵 پیام غلط «کد نامعتبر است» وقتی resend شکست می‌خورد — فیکس `50e2643`
- **NB-47** 🟡 نبودِ رمز بکاپ در مسیر وب بی‌صدا بود و UI «بکاپ فعال» نشان می‌داد — فیکس `0e961cb`
- **NB-48** 🟡 شکست make_session_backup در مسیر وب، لاگین را با 500 می‌شکست — فیکس `fd831ef`
- **NB-49** 🔴 سه دکمه با GET به endpointهای POST-ONLY می‌رفتند (405) — فیکس `f357404`
- **NB-50** 🔵 رکورد فیکس سلول ۱ نوت‌بوک (PR #2) ثبت نشده بود — ثبت `47c277e` (PR #2)
- **NB-51** 🔵 docstring و COLAB.md الگوی سه‌خطی قدیمی را آموزش می‌دادند — فیکس `47e73a08` + `1491acc9`
- **NB-52** 🔴 bug.md روی main در وسط رکورد ۲۰۲۶-۱۱-۰۵ بریده بود — بازیابی `15d64dfe`

## بسته‌شده‌ها (خلاصه)
- NB-1 … NB-22: همه بسته شدند (آخرین‌ها: NB-20/21 تایید کاربر ۲۰۲۶-۱۰-۲۸؛
  NB-22 با کامیت 0e44c20 — ایزوله‌سازی تست‌های gate). جزئیات در PROJECT_HANDOFF.txt.

## باز نیست
- چرخهٔ ۲۰۲۶-۱۲-۱۴ (چرخهٔ ۴۷ — بیست‌وششمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `d1870598` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵؛ bug.md = ۵۸,۴۶۵ بایت، blob `4c5a36e0`).
  شواهد بی‌تغییری: git-blob-sha محلی telescrape.py (هدر `blob 243880\0` + محتوا) دقیقاً `dffbaf3a…` = blob ریموت — بی‌تغییری بایت‌به‌بایت ریاضی تأیید شد؛
  blob محلی bug.md هم `4c5a36e0…` = ریموت (یعنی فایل پیش از این کامیت، حالت چرخهٔ ۴۶ است).
  بازخوانی متمرکز این چرخه: هستهٔ فایل/انتخاب (sanitize/load_json/save_json اتمیک/.tmp، _rm/_chmod،
  build_link با fallback t.me/c و resolve_id، _write_sidecar، SAFE_EXTS/safe_ext/NB-15، classify/Other،
  make_zip/NB-07 (رد .part/.tmp/state.json + رد symlink + ZIP_DEFLATED فقط TEXT_EXT)، folder_for/P4-6)؛
  لایهٔ انتخاب CLI (make_item/load_dialogs با FloodWait/RETRY و nap، _match، item_row با LRM،
  pick_from_list با صفحه‌بندی/جست‌وجو/ID خام و note، TME_RE/USERNAME_RE/_get_entity با ۳ تلاش،
  resolve شامل مسیر t.me/c با PeerChannel خام و fallback resolve_id، export_list با chmod 0o600)؛
  گاردهای وب (_zip_path با realpath+basename+symlink/WEB-04/06/08، _safe_dest با /content و پرهیز از session_dir/UIUX-2،
  _bad_token)؛ api_zip_move (بازنویسی هم‌نام — الگوی پروژه، رد شده در چرخهٔ ۴۲)؛
  api_settings_post/WB-04 (mutation اتمیک پس از اعتبارسنجی همهٔ فیلدها؛ bool() روی بولی؛
  max_mb با translate ارقام) و api_logout/WB-03/NB-11/NB-13 (توقف تمیز job تا ۳۰ثانیه، log_out False، حذف بکاپ).
  وارسی‌های ماشینی: اسکن except لخت / eval-exec-pickle-os.system / U+FFFD / TODO بی‌یافته
  (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic).
  کاندید جدیدی تأیید نشد؛ کاندیدهای ردشدهٔ چرخه‌های قبل پابرجاست.
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
  تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛ محیط پایتون ندارد — `--selftest` اجرا نشد؛
  وارسی مرور دستی + fetch-back بایت‌دقیق بود. PROJECT_HANDOFF.txt دست‌نخورده؛ بدون ریلیز (CI ندارد).
  ⚠️ درس فرایندی این چرخه (کلاس NB-52): پوش اول bug.md بریده شد (۶۴,۰۰۰ کاراکتر از base64ِ ۷۹,۴۰۴
  کاراکتری — ابزار خواندن فایل sandbox در ۶۴K برش می‌زند) و پوش دوم متن base64 را به‌جای محتوای
  واقعی نوشت؛ هر دو در همان جلسه با کامیت‌های `180492fa` → `7608fbf7` → `dfe0d80c` اصلاح شدند و
  fetch-back نهایی بایت‌دقیق است (blob `67baf46d` = محلی، ۵۹,۵۵۲ بایت). قاعده: bug.md متنِ خام پوش
  شود، نه base64؛ و طولِ ریموت همیشه پس از پوش چک شود.
- چرخهٔ ۲۰۲۶-۱۲-۱۴ (چرخهٔ ۴۶ — بیست‌وچهارمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `758dbc1e` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵؛ bug.md = ۵۹,۶۲۷ بایت، blob `77e5548c`).
  شواهد بی‌تغییری: sha1 محاسبه‌شدهٔ «blob 243880» محلی دقیقاً `dffbaf3a…` = blob ریموت — بی‌تغییری بایت‌به‌بایت ریاضی تأیید شد؛
  sha1 محلی bug.md پس از برچیدن هدر wrapper دقیقاً `77e5548c…` = blob ریموت.
  بازخوانی متمرکز این چرخه: COLAB.md کامل — سلول تک‌خطی دانلود (rm -f + curl -fsSL + cache-bust، فیکس‌های NB-21/51)،
  سلول لانچر (pkill دوگانهٔ الگوی [t]elescrape/[c]loudflared، probe پورت و /api/state با APP_TOKEN، TS_WEB_CHILD/NB-21)،
  راهنمای pkill داخل سلول پایتون، بخش تونل‌ها (localtunnel با هشدار قفل‌نبودن APP_TOKEN / ngrok با NGROK_TOKEN) و رفع اشکال —
  همگی با کد مطابقت دارد: colab_launch (خط ۲۴۹۲)، _port_free (۲۴۲۹)، pkillها (۲۴۶۶/۲۵۵۰)، probe (۲۵۷۳–۲۵۷۸)؛
  telescrape.ipynb = JSON معتبر (۱۰ سلول، blob `53205f83` = ریموت، صفر U+FFFD)؛
  هم‌گامی preview.html با PAGE با diff واقعی خط‌دقیق (تنها هدر + شیم + ترمیناتور `"""` — SYNC_OK)؛
  اسکن‌های ماشینی (except لخت / eval-exec-pickle / mutable-defaults / نشت سکرت / TODO / U+FFFD) بی‌یافته (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست)؛
  eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱.
  کاندید جدیدی تأیید نشد؛ کاندیدهای ردشدهٔ چرخه‌های قبل پابرجاست.
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
  نگهداری انجام شد: رکوردهای پرحجم چرخه‌های ۴۲/۴۳ به یک‌خطی فشرده شدند (طبق یادداشت چرخهٔ ۴۵) — bug.md پس از این کامیت 58465 بایت، دور از سقف ~۶۰KB.
  PROJECT_HANDOFF.txt دست‌نخورده؛ بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
- چرخهٔ ۲۰۲۶-۱۲-۱۳ (چرخهٔ ۴۵ — بیست‌وسومین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `ff65bae3` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵؛ bug.md = ۵۷,۶۱۵ بایت).
  بازخوانی متمرکز: Throttle/`tg_call` (NB-28)، ماژول کامل بکاپ رمزنگاری NB-12 (PBKDF2/AES-GCM/AAD، اتمیک، chmod)،
  make_zip/NB-07، folder_for/P4-6، سه endpoint زیپ (گارد _zip_path/NB-33/WB-10) و هلپرهای وب.
  وارسی‌های ماشینی: اسکن‌های استاندارد بی‌یافته؛ eq = موتور ۵۱ + وب ۸۱؛ نوت‌بوک JSON معتبر؛ هم‌گامی preview.html با PAGE (SYNC_OK)؛
  blob-sha محاسبه‌شدهٔ محلی دقیقاً `dffbaf3a…` = ریموت — بی‌تغییری بایت‌به‌بایت ریاضی تأیید شد.
  کاندید جدیدی تأیید نشد؛ کاندیدهای ردشدهٔ چرخه‌های قبل پابرجاست.
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۱۲ (چرخهٔ ۴۴ — بیست‌ودومین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `b852623f` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵؛ bug.md = ۵۵,۹۰۷ بایت).
  بازخوانی متمرکز: هدر/کانفیگ/PROFILES، download کامل/NB-06، دروازهٔ TUN (_check_token، _access_gate، کوکی HttpOnly، 404/500 بدون leak) و _selftest وب.
  وارسی‌های ماشینی: اسکن‌های استاندارد بی‌یافته؛ eq = موتور ۵۱ + وب ۸۱؛ نوت‌بوک JSON معتبر؛ هم‌گامی preview.html با PAGE؛ blob-sha ریاضی تأیید شد.
  کاندیدهای ردشدهٔ این چرخه: کوکی ts_key بدون Secure (سرور HTTP تونل‌شده؛ Secure کوکی را می‌شکند)، پشتیبان `?t=` در _check_token (طراحی WB-09)،
  برش ۱۲۸بایتی compare_digest (هر دو طرف برش می‌خورند؛ درست)، `if r and os.path.exists(r)` برای ۰بایتی (path همیشه truthy — رد پابرجای ۴۱/۴۳).
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۰۹ (چرخهٔ ۴۳ — بیست‌ویکمین چرخهٔ متوالی): بدون باگ جدید (HEAD `02894e07`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). بازخوانی متمرکز: هستهٔ اسکرپ کامل (download/NB-06، scrape/resume/NB-38/NB-08)، منو/لاگین CLI، main/لانچر وب، _finish_login، _connect_and_flow. کاندیدهای ردشدهٔ ثبت‌شده: return False در download برای None، بلعیدن Exception در count_msgs، `if r and os.path.exists(r)` برای فایل ۰بایتی. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۸ (چرخهٔ ۴۲ — بیستمین چرخهٔ متوالی): بدون باگ جدید (HEAD `10ec32f0`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). بازخوانی متمرکز: لایهٔ فرانت‌اند PAGE کامل (فرم‌های setup/login/2fa با NB-35/49/WB-15، poll با WB-05/45/12/29/18، showResult/WB-09/10، loadZips/moveZip با NB-40/41، showSettings/WB-13، askConfirm، applyTheme)، هلپرهای وب (STATE، _detect_secrets، _net_error، _bg_call، _zip_path/WEB-08، _safe_dest)، لایهٔ امنیت WEB-06/TUN (_check_token، _access_gate، _access_remember کوکی HttpOnly)، Throttle/tg_call/NB-28، api_zips/api_zip_move/NB-33. کاندیدهای ردشدهٔ ثبت‌شده: setErr("resolve"/"max") بدون FIELD_GROUPS، catch بی‌صدای loadZips، بازنویسی مقصد هم‌نام در api_zip_move با os.remove. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۷ (چرخهٔ ۴۱ — نوزدهمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `4b403fef` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵؛ bug.md = ۵۰,۸۲۹ بایت).
  بازخوانی متمرکز این چرخه: هستهٔ اسکرپ (handle/author_of/kind/size-guards/NB-03، progress و state.json
  هر پیام طبق NB-38، milestone ۲۵٪، zip_partial و مسیرهای interrupt)، download (NB-06، .part اتمیک،
  0-byte file)، count_msgs، report/offer_download، settings_screen/NB-11/NB-13، login و _login_wait/NB-36،
  make_client/app_main (بکاپ/legacy-import NB-12/NB-14)، colab_launch و main (NB-20/NB-21/پورت-پروب/WB-02)،
  ماشین حالت لاگین وب (api_login_start/code/resend/2fa + NB-26/NB-30/NB-27/NB-46/NB-47/NB-48)،
  تمام endpointهای WEB-04 (dialogs/resolve/chat/start/stop/progress/zip/zips/move/settings/logout)
  و _selftest هر دو سوئیت. وارسی‌های ماشینی: اسکن except لخت / eval-exec-pickle / U+FFFD / TODO بی‌یافته؛
  شمارش eq = ۱۳۴ خام منهای ۲ تعریف def eq = دقیقاً موتور ۵۱ + وب ۸۱؛ telescrape.ipynb = JSON معتبر
  (۱۰ سلول، لانچر سلول ۱ با set -e + rm -f + cache-bust پابرجا)؛ هم‌گامی preview.html با PAGE با diff
  واقعی تأیید (تنها هدر ۳ خطی + شیم mock-fetch + `"""` پایانی و خطوط خالی پس از آن). کاندید بررسی‌شده و
  ردشدهٔ این چرخه: گارد `if r and os.path.exists(r)` در download برای فایل ۰بایتی (download_media حتی برای
  فایل خالی path برمی‌گرداند؛ رشتهٔ path همیشه truthy است؛ کامنت درجا هم همین را می‌گوید؛ رد). کاندیدهای
  ردشدهٔ چرخه‌های قبل همگی پابرجا هستند. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
  PROJECT_HANDOFF.txt دست‌نخورده؛ بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
- چرخهٔ ۲۰۲۶-۱۲-۰۶ (چرخهٔ ۴۰ — هجدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `418aded8`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). کاندید ردشدهٔ ثبت‌شده: کوکی ts_key بدون Secure flag (سرور HTTP تونل‌شده؛ سِت Secure کوکی را در http می‌شکند). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۶ (چرخهٔ ۳۹ — هفدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `6a00c81e`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). کاندیدهای ردشدهٔ ثبت‌شده: `sorted(...)[0]` در folder_for (رفتار مستند P4-6)، `base = os.path.dirname(folder)` در make_zip، chmod فقط روی session_dir، phone اختیاری در get_creds (طراحی NB-12). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۴ (چرخهٔ ۳۷ — پانزدهمین چرخهٔ متوالی): بدون باگ جدید.
- چرخهٔ ۲۰۲۶-۱۲-۰۵ (چرخهٔ ۳۸ — شانزدهمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `5179ce64` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵).
  بازخوانی متمرکز این چرخه: Throttle (jitter/rests/mult سقف ۴ و decay 0.95) و tg_call/NB-28
  (سقف مستقل floods=6، attempt فقط با خطای واقعی)، crypto بکاپ NB-12 (bk_encrypt/bk_decrypt با AAD،
  make_session_backup با snapshot اتمیک و chmod 0o600، restore_session_backup با جایگزینی اتمیک
  و حفظ بکاپ در شکست، _session_ok هدر SQLite، backup_active گاردهای سه‌گانه)،
  download/NB-06 (.part اتمیک، DiskLow/ENOSPC-EDQUOT، STALL، cancel در finally) و سرآغاز scrape/resume/state.
  وارسی‌های ماشینی: اسکن except لخت / mutable defaults / نشت سکرت / U+FFFD / TODO /
  os.system / pickle.load / verify=False بی‌یافته (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic)؛
  شمارش eq = ۱۳۴ خام منهای ۲ تعریف def eq = دقیقاً موتور ۵۱ + وب ۸۱ (سازگار با COLAB.md و نوت‌بوک)؛
  JSON نوت‌بوک معتبر (۱۰ سلول)؛ هم‌گامی preview.html با PAGE با diff واقعی تأیید (تنها هدر کامنت +
  شیم mock-fetch + newline پایانی). کاندیدهای ردشدهٔ این چرخه: fallback مرئی _ask_pwd_hidden وقتی
  getpass در دسترس نیست (عمدی و مستند NB-12 — رد)؛ except Exception گشاد در count_msgs با بازگشت None
  (fallback محترمانهٔ طراحی — رد)؛ break پس از floods>=6 و سپس raise last (پس از ۶ صبر FloodWait
  ادامهٔ بیهوده است — رد). **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
  PROJECT_HANDOFF.txt دست‌نخورده؛ بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
  بازبینی عمیق روی HEAD `aa8f8596` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵).
  بازخوانی متمرکز این چرخه: download/NB-06 (تلاش/FloodWait جدا، .part اتمیک، DiskLow، STALL)،
  _check_token/WB-11 (compare_digest + کوتاه‌سازی ۱۲۸ بایتی، پشتیبان ?t=) و PAGE_401/TUN،
  export_list/sanitize، چیدمان chmod سشن/بکاپ (0o600/0o700) و لانچر/app_token.
  وارسی‌های ماشینی: اسکن except لخت / mutable defaults / نشت سکرت / U+FFFD / TODO /
  os.system / pickle.load / verify=False بی‌یافته (تنها «XXXX2» = منفی‌ساز عمدی خودتست bk.badmagic)؛
  شمارش eq = دقیقاً موتور ۵۱ + وب ۸۱ (سازگار با COLAB.md و نوت‌بوک)؛ JSON نوت‌بوک معتبر (۱۰ سلول)؛
  هم‌گامی preview.html با PAGE با diff واقعی تأیید (تنها هدر کامنت + شیم mock-fetch + newline پایانی؛
  هر ۲۲ خط diff در همین سه دسته). کاندیدهای ردشدهٔ این چرخه: چاپ «?key=» + app_token در کنسول لانچر
  (لینک خصوصیِ صاحب ابزار، طراحی TUN — رد)؛ short_err(e) در پیام ln_no_app_token (جزئیات خطا فقط
  کنسول محلی خود کاربر — رد)؛ status با size // MB در size=0 (نمایشی؛ ردِ پابرجای چرخه‌های ۳۴/۳۵/۳۶).
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».** PROJECT_HANDOFF.txt دست‌نخورده؛
  بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛ محیط پایتون ندارد — `--selftest`
  اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
- چرخهٔ ۲۰۲۶-۱۲-۰۳ (شامگاهی — چرخهٔ ۳۶ چهاردهمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `fd065b21` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵).
  بازخوانی متمرکز این چرخه: download/NB-06، scrape/resume/NB-38/state، Throttle/tg_call/NB-28، crypto بکاپ NB-12
  (bk_encrypt/decrypt/make/restore/_session_ok)، get_creds/NB-12، login/_login_wait/NB-36، App/NB-24/NB-14،
  لانچر NB-21/TUN (_read_kernel_secrets/_port_free/_start_cloudflared/colab_launch)، ماشین حالت لاگین WB-14
  (api_login_start/code/resend/2fa + _finish_login + _connect_and_flow)، APIهای WEB-04 (dialogs/resolve/chat/
  start/stop/progress/zip/zips/move/settings/logout)، access gate + _access_remember + errorhandlerها،
  PAGE_401، CLI/cli_main. اسکن‌های خودکار (except لخت، mutable defaults، نشت سکرت، U+FFFD، TODO/XXX) بی‌یافته
  (تنها «XXXX2» = منفی‌ساز عمدی خودتست bk.badmagic). شمارش ماشینی eq = ۱۳۲ فراخوانی خام (۲ تعریفِ `def eq`
  کنار گذاشته شد) = دقیقاً موتور ۵۱ + وب ۸۱ — سازگار با نوت‌بوک/COLAB.md. JSON نوت‌بوک معتبر (۱۰ سلول).
  هم‌گامی preview.html با PAGE با diff واقعی تأیید (تنها هدر + شیم mock-fetch + newline پایانی؛ بدنه ۱,۲۶۰ خط یکسان).
  کاندیدهای ردشدهٔ این چرخه: شمارش اولیهٔ eq=۱۳۴ (اثر شمارشِ دو تعریف eq — باگ نیست)، `size // MB` در پیام skip
  با size=0 (نمایشی، گارد NB-08)، finallyِ download پس از os.replace (no-op سالم)، `old` بیرون از LOCK در
  api_login_start (اتمیک و عمدی — NB-30)، hoisting fmtSize/loadZips در فرانت، escapeHtml در attributeها.
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».** PROJECT_HANDOFF.txt دست‌نخورده؛
  بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛ محیط پایتون ندارد — `--selftest`
  اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
- چرخهٔ ۲۰۲۶-۱۲-۰۱ (شامگاهی — چرخهٔ ۳۵ سیزدهمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `fc7e3da8` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵).
  کل فایل خط‌به‌خط خوانده شد (فرم/strings، UI helpers، bg loop/run/nap، Throttle/tg_call/NB-28، فایل‌هلپرها/sanitize/safe_ext/make_zip/folder_for،
  secrets/NB-15، crypto بکاپ NB-12، App/NB-24/NB-14، dialogs/resolve/NB-17، download/NB-06، scrape/resume/NB-38/state، login/_login_wait/NB-36،
  CLI، لایهٔ وب کامل، لانچر NB-21/TUN، ماشین حالت لاگین WB-14، APIهای WEB-04، PAGE فرانت، access gate، _selftest موتور ۵۱ + وب ۸۱).
  وارسی‌های ماشینی: اسکن except لخت / آرگومان پیش‌فرض mutable / U+FFFD / TODO / الگوهای ناامن — بی‌یافته (تنها «XXXX2» خط ۲۰۰۲، منفی‌ساز عمدی خودتست bk.badmagic)؛
  شمارش eq = ۱۳۲ خام = دقیقاً موتور ۵۱ + وب ۸۱ (سازگار با COLAB.md و نوت‌بوک)؛ JSON نوت‌بوک معتبر (۱۰ سلول)؛ bug.md سالم (۳۷,۳۱۰ بایت، tail حاضر)؛
  هم‌گامی preview.html با PAGE با diff واقعی تأیید شد (تنها تفاوت: هدر کامنت + شیم mock-fetch — بدنه ۱,۲۵۷ خط یکسان).
  کاندیدهای بررسی‌شده و ردشده در این چرخه: `status(f"...{size // MB}MB")` با size=0 (فقط نمایش، بی‌اثر)؛ pct/min(99) با total=max(1,·) گارد NB-08 (سالم)؛
  finallyِ download پس از os.replace سشنِ .part را حذف می‌کند (فایل دیگر وجود ندارد، no-op)؛ `old` بیرون از LOCK در api_login_start (متغیر محلی، بی‌خطر)؛
  api_logout با api_id ست‌شده در login_start (فاز ready بدون api_id ناممکن است)؛ escapeHtml در value/data-mv attributes (quoteها اسکیپ می‌شوند)؛
  فراخوانی fmtSize/loadZips پیش از تعریف در poll (hoisting اعلان تابع)؛ state.json پیش از بافر متن در هر پیام (همان NB-38، سالم).
  **Zero new confirmed bugs → مطابق قاعدهٔ «حدس = باگ نیست» هیچ تغییر کدی.**
  یادداشت صادقانه: محیط ایجنت پایتون ندارد — `--selftest` و `ast.parse` اجرا نشد؛ تست واقعی در Colab با خود کاربر است.
  تسک زمان‌بندی‌شده بدون دسترسی به رایانهٔ کاربر اجرا شد. PROJECT_HANDOFF.txt دست‌نخورده ماند؛ بدون ریلیز (CI ندارد).
- چرخهٔ ۲۰۲۶-۱۲-۰۱ (چرخهٔ ۳۴ — دوازدهمین چرخهٔ متوالی بدون باگ جدید + فشرده‌سازی دوم): بازبینی عمیق
  روی HEAD `b5a35a91` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵
  تا ۱۱-۳۰). بازخوانی متمرکز این چرخه: مسیر download/NB-06 (تلاش/FloodWait جدا، .part اتمیک، DiskLow)،
  scrape/resume/state.json/NB-38، api_login_start/NB-12/NB-30/NB-31 (ترتیب restore→client→disconnect،
  LOCK discipline)، api_login_code/resend/2fa (NB-46، WB-07) و _check_token/_access_gate (WB-09/TUN:
  compare_digest با کوتاه‌سازی ۱۲۸ بایتی، کوکی HttpOnly). وارسی‌های ماشینی: اسکن‌های except لخت /
  آرگومان پیش‌فرض mutable / نشت سکرت / U+FFFD / TODO بی‌یافته؛ شمارش تست‌ها ماشینی: ۵۱ eq موتور +
  ۸۱ eq وب (سازگار با COLAB.md و نوت‌بوک)؛ JSON نوت‌بوک معتبر (۱۰ سلول)؛ هم‌گامی preview.html
  با PAGE با diff واقعی تأیید شد (تنها تفاوت‌ها: هدر کامنت، شیم mock-fetch، مرز `</html>` — بدنه یکسان).
  Zero new confirmed bugs → مطابق قاعدهٔ «حدس = باگ نیست» هیچ تغییر کدی. کار دوم این چرخه:
  فشرده‌سازی دوم bug.md — رکوردهای چرخه‌های ۲۰۲۶-۱۱-۱۴ و قدیمی‌تر به یک‌خطی تبدیل شدند
  (۵۸,۰۸۴ → ~۳۷KB؛ پیش از رسیدن به سقف امن پوش ~۶۴KB — همان قاعدهٔ NB-52/NB-59)؛ شرح کامل
  کاندیدهای ردشدهٔ آن چرخه‌ها در تاریخچهٔ git همین فایل محفوظ است. یادداشت صادقانه: محیط ایجنت
  پایتون ندارد — `--selftest` و `ast.parse` اجرا نشد؛ تست واقعی در Colab با خود کاربر است.
  تسک زمان‌بندی‌شده بدون دسترسی به رایانهٔ کاربر اجرا شد. PROJECT_HANDOFF.txt دست‌نخورده ماند؛
  بدون ریلیز (CI ندارد).
- چرخهٔ ۲۰۲۶-۱۱-۳۰ (چرخهٔ ۳۳ — یازدهمین چرخهٔ متوالی بدون باگ جدید): بازبینی عمیق
  روی HEAD `92ed45a5` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` —
  بی‌تغییر از ۱۱-۲۵ تا ۱۱-۲۸). بازخوانی خط‌به‌خط کامل + بازخوانی متمرکز سکشن‌های
  حساس این چرخه (crypto بکاپ NB-12: bk_encrypt/bk_decrypt/restore_session_backup/
  backup_active، secrets/NB-15، download/NB-06، scrape/NB-38/resume/زیپ partial،
  settings_screen/NB-11/NB-13، رشته‌های دوزبانهٔ وب، STATE/_net_error/_zip_path/
  _safe_dest/_check_token، _selftest موتور ۵۱ + وب ۸۱). وارسی‌های ماشینی: JSON
  نوت‌بوک معتبر (۱۰ سلول)؛ COLAB.md هم‌گام (موتور ۵۱ + وب ۸۱؛ بدون cryptography
  موتور ۳۷)؛ هم‌گامی preview.html با PAGE با diff واقعی تأیید شد (تنها تفاوت‌ها:
  هدر کامنت، شیم mock-fetch، خط خالی بعد از <head> — بدنه تا `</html>` یکسان)؛
  اسکن‌های خودکار (except لخت، آرگومان پیش‌فرض mutable، نشت سکرت، U+FFFD) بی‌یافته.
  کاندیدهای بررسی‌شده و ردشده در این چرخه: resume بدون پیام جدید → first_id=None →
  بدون زیپ (درست — چیزی برای زیپ‌کردن نیست)؛ فیلتر .part/.tmp/state.json در make_zip
  (NB-07 پابرجا)؛ bug.md پس از فشرده‌سازی سالم (۵۵,۸۷۱ بایت، تیک/بایگانی کامل).
  **Zero new confirmed bugs → مطابق قاعدهٔ «حدس = باگ نیست» هیچ تغییر کدی — فقط
  همین رکورد.** یادداشت صادقانه: محیط ایجنت پایتون ندارد — `--selftest` و
  `ast.parse` اجرا نشد؛ تست واقعی در Colab با خود کاربر است. تسک زمان‌بندی‌شده
  بدون دسترسی به رایانهٔ کاربر اجرا شد. PROJECT_HANDOFF.txt دست‌نخورده ماند؛
  بدون ریلیز (CI ندارد).
- چرخهٔ ۲۰۲۶-۱۱-۲۸ (چرخهٔ ۳۲ — دهمین چرخهٔ متوالی بدون باگ جدید + فشرده‌سازی bug.md):
  بازبینی عمیق روی HEAD `601cbb4e` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت،
  blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵/۱۱-۲۶/۱۱-۲۷). کل فایل خط‌به‌خط خوانده شد
  (strings/fa+en، UI helpers، bg loop/run، Throttle/tg_call، file helpers/sanitize/safe_ext/
  make_zip/folder_for، secrets/NB-15، crypto بکاپ NB-12، App/NB-24/NB-14، dialogs/resolve/
  NB-17، download/NB-06، scrape/NB-38/resume، CLI، لایهٔ وب کامل، لانچر NB-21/TUN،
  ماشین حالت لاگین WB-14، APIهای WEB-04، PAGE فرانت، access gate، _selftest موتور ۵۱ +
  وب ۸۱). وارسی‌های ماشینی: هم‌گامی preview.html با PAGE با مقایسهٔ کاراکتری کامل
  (تنها تفاوت‌ها: هدر کامنت، شیم mock-fetch، یک خط خالی بعد از <head> و دو newline
  انتهایی — بدنه یکسان)؛ JSON نوت‌بوک معتبر (۱۰ سلول)؛ COLAB.md هم‌گام (۵۱/۸۱؛
  بدون cryptography موتور ۳۷)؛ اسکن‌های خودکار (except لخت، آرگومان پیش‌فرض mutable،
  نشت سکرت، U+FFFD، os.system/popen، pickle.load، verify=False، TODO) بی‌یافته.
  کاندیدهای بررسی‌شده و ردشده در این چرخه: شمارش «۵۱ + وب ۸۱» نوت‌بوک/COLAB.md در
  ظاهر ناسازگار با شمارش خام eq=۱۳۴ — بررسی شد: ۲ مورد اضافه، خطوط `def eq` بودند؛
  شمارش واقعی دقیقاً ۵۱/۸۱ (رد)؛ `resolve` برای t.me/c با PeerChannel خام (بدون
  -100) — `utils.get_peer_id` خودش نرمال می‌کند و مسیر آیتم‌لیست هم fallback دارد (رد)؛
  `cdTimer` جدیدِ countdown، callback «after» تایمر قبلی را رها می‌کند (دو countdown
  هم‌زمان عملاً رخ نمی‌دهد؛ رد)؛ `_access_gate` بازگرداندن tuple از before_request
  (الگوی مجاز Flask؛ رد). **Zero new confirmed bugs → مطابق قاعدهٔ «حدس = باگ نیست»
  هیچ تغییر کدی.** تنها کار این چرخه: فشرده‌سازی bug.md (۱۰۴,۵۲۸ → ~۵۳KB بایت) —
  آیتم‌های تیک‌خوردهٔ NB-23…NB-52 به یک‌خطی با هش فیکس تبدیل شدند (بخش 📜 بایگانی
  تیک‌شده)؛ شرح کامل هر آیتم در تاریخچهٔ git همین فایل محفوظ است؛ رکورد چرخه‌های
  قبلی و فهرست کاندیدهای ردشده دست‌نخورده ماند (قاعدهٔ NB-52/NB-59: پس از هر پوش،
  مقایسهٔ بایت‌شمار remote با local + چک tail). یادداشت صادقانه: محیط ایجنت پایتون
  ندارد — `--selftest` و `ast.parse` اجرا نشد؛ تست واقعی در Colab با خود کاربر است.
  تسک زمان‌بندی‌شده بدون دسترسی به رایانهٔ کاربر اجرا شد. PROJECT_HANDOFF.txt
  دست‌نخورده ماند؛ بدون ریلیز (CI ندارد).
- **موردی باز نیست** — همه‌ی یافته‌های ثبت‌شده (NB-23…NB-52) بسته شده‌اند.
- چرخهٔ ۲۰۲۶-۱۱-۲۷: بازبینی عمیق روی HEAD c306de03 (۵,۰۴۲ خط؛ telescrape.py =
  ۲۴۳,۸۸۰ بایت، blob dffbaf3a — بی‌تغییر از ۱۱-۲۵/۱۱-۲۶) — **نهمین چرخهٔ متوالی
  بدون باگ جدید؛ فیکسی لازم نبود و هیچ کامیت کدی انجام نشد.** کل فایل خط‌به‌خط
  خوانده شد (موتور/Throttle/tg_call/download، crypto بکاپ NB-12، App/scrape/resume/NB-38،
  login/_login_wait/NB-36، CLI، لایهٔ وب کامل، ماشین حالت لاگین WB-14، PAGE فرانت،
  access gate/TUN، _selftest موتور ۵۱ + وب ۸۱). وارسی‌های ماشینی این چرخه: هم‌گامی
  preview.html با PAGE با diff خط‌به‌خط تأیید شد (تنها تفاوت‌ها: هدرِ کامنت پیش‌نمایش،
  شیمِ mock-fetch و DOCTYPE — بدنه تا `</html>` یکسان)؛ شمارش eq = موتور ۵۱ (منها ۱۴
  داخل HAS_CRYPTO = ۳۷) و وب ۸۱ — سازگار با telescrape.ipynb و COLAB.md؛ JSON
  نوت‌بوک معتبر (۱۰ سلول)؛ bug.md کامل و سالم (۱۰۱,۷۵۱ بایت — tail/رکورد NB-52
  حاضر)؛ اسکن‌های خودکار (except لخت، آرگومان پیش‌فرض mutable، نشت سکرت، U+FFFD)
  بی‌یافته. کاندیدهای بررسی‌شده و ردشده در این چرخه: `PROG["milestone"] = pct` به‌جای
  کفِ ۲۵٪ (شرط `pct // 25 > milestone // 25` درست کار می‌کند؛ رد)؛ مقداردهی اولیهٔ
  `dlgTotal` با «؟» برای total=None (طراحی عمدی NB-17؛ رد)؛ race دو درخواست هم‌زمانِ
  `/api/progress` روی `_drain_msgs` (popleft اتمیک است و seq مونوتون باقی می‌ماند؛ رد)؛
  GETهای بدون token روی /api/state,/api/dialogs,/api/progress,/api/zips,/api/settings
  (خواندنی‌های بی‌حساس؛ دادهٔ حساس فقط با token — طرح موجود WB-09/WEB-06، رد)؛
  بازنویسی web.log با هر اجرای لانچر (مستند در NB-18، رد). کاندیدهای ردشدهٔ چرخه‌های
  قبل همگی پابرجا هستند. مطابق قاعدهٔ «حدس = باگ نیست» بدون تغییر کد — فقط همین
  رکورد. یادداشت صادقانه: محیط ایجنت پایتون ندارد — `--selftest` و `ast.parse`
  اجرا نشد؛ اجرای واقعی در Colab باقی است. تسک زمان‌بندی‌شده بدون دسترسی به رایانهٔ
  کاربر اجرا شد (تست تعاملی گوشی/Colab با خود اوست). PROJECT_HANDOFF.txt
  دست‌نخورده ماند.
- چرخهٔ ۲۰۲۶-۱۱-۲۶: بازبینی عمیق روی HEAD 9318e032 (۵,۰۴۳ خط؛ telescrape.py =
  ۲۴۳,۸۸۰ بایت، blob dffbaf3a — بی‌تغییر از چرخهٔ ۱۱-۲۵ شامگاهی) — **هیچ یافتهٔ
  جدید قابل‌اثباتی پیدا نشد؛ فیکسی لازم نبود و هیچ کامیت کدی انجام نشد.** کل فایل
  خط‌به‌خط خوانده و تحلیل شد (موتور، Throttle/tg_call/download، crypto بکاپ NB-12،
  App/scrape/resume/NB-38، login/_login_wait/NB-36، CLI، لایهٔ وب کامل، ماشین حالت
  لاگین WB-14، PAGE فرانت، access gate/TUN، _selftest موتور + وب). فیکس‌های اخیر
  NB-47/48 (کلیدهای bk_no_pw_create/bk_create_fail در fa/en + گارد در _finish_login)
  و NB-49 (بدنهٔ {} سه دکمهٔ POST در PAGE) و NB-50/51/52 وارسی شدند. وارسی‌های ماشینی
  این چرخه: preview.html با PAGE diff خط‌به‌خط شد — تنها تفاوت‌ها هدرِ کامنت
  پیش‌نمایش، شیمِ mock-fetch و دو خط خالی انتهایی‌اند (هم‌گامی کامل، کلاس NB-43)؛
  شمارش eq = موتور ۵۱ (منها ۱۴ داخل HAS_CRYPTO = ۳۷) و وب ۸۱ — سازگار با
  telescrape.ipynb و COLAB.md؛ JSON نوت‌بوک معتبر؛ COLAB.md (راه ۱/۲، سلول ۱
  یک‌خطی set -e + curl -fsSL، عیب‌یابی NB-51) هم‌گام. اسکن‌های خودکار (except لخت،
  آرگومان پیش‌فرض mutable، نشت سکرت در print/لاگ) بی‌یافته. کاندیدهای بررسی‌شده و
  ردشده در این چرخه: نوشتن STATE["phase"]="need_2fa" در api_login_code بیرون از LOCK
  (تخصیص تک‌عابراتی اتمیک — هم‌کلاس ردِ چرخهٔ ۱۱-۰۲)؛ رخداد _job_done پس از
  STATE["job"]=None در api_logout (پنجرهٔ بسیار باریک بین پایان job و پاک‌سازی
  STATE؛ هم‌کلاس ردِ چرخهٔ ۱۱-۰۹)؛ پویش مجدد buf در _start_cloudflared (چند ده خط
  stderr — ناچیز، رد چرخه‌های قبل)؛ norm_phone روی «+0» (ورودی آشغال؛ اعتبارسنجی
  بالادستی رد می‌کند). کاندیدهای ردشدهٔ چرخه‌های قبل همگی پابرجا هستند. مطابق
  قاعدهٔ «حدس = باگ نیست» بدون تغییر کد — فقط همین رکورد. یادداشت صادقانه: محیط
  ایجنت پایتون ندارد — `--selftest` و `ast.parse` اجرا نشد؛ اجرای واقعی سلول ۱ در
  Colab باقی است. PROJECT_HANDOFF.txt دست‌نخورده ماند.
- چرخهٔ ۲۰۲۶-۱۱-۲۵ (اجرأ دوم، شامگاهی): بازبینی عمیق روی HEAD 15d64dfe (پس از
  NB-50/51/52) — بدون باگ جدید. telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت (blob
  dffbaf3a)؛ تنها تغییر نسبت به بازبینی صبحِ همان روز، docstring بود (فیکس NB-51).
  فیکس‌های NB-47/48/49 خط‌به‌خط وارسی شدند: کلید bk_create_fail در هر دو جدول
  fa/en با placeholder {e} سازگار با wt() (format) حاضر است، mutation بکاپ داخل
  LOCK است و شکست make_session_backup دیگر مسیر لاگین را 500 نمی‌کند؛ در فرانت
  بدنهٔ {} سه دکمهٔ توقف/خروج/ارسال‌دوباره (POST) در هر دو PAGE و preview.html
  حاضر است. هم‌گامی نوت‌بوک/COLAB.md (انتظار موتور ۵۱ + وب ۸۱، الگوی یک‌خطی
  set -e + curl -fsSL) و preview.html با PAGE تأیید شد. شمارش eq = ۱۳۴.
  اسکن‌های خودکار (bare except / mutable default / سکرت در print/لاگ / U+FFFD /
  tab مخلوط) تمیز؛ سکرت‌ها هیچ‌کجا روی دیسک نوشته نمی‌شوند (chmod 600 سشن/بکاپ
  پابرجا). مطابق قاعدهٔ «حدس = باگ نیست» بدون تغییر کد — فقط همین رکورد.
  یادداشت صادقانه: محیط ایجنت پایتون ندارد — `--selftest` و `ast.parse` اجرا و
  نشد؛ اجرای واقعی سلول ۱ و تست کلیک سه دکمه در Colab باقی است.
  PROJECT_HANDOFF.txt دست‌نخورده ماند.
- چرخهٔ ۲۰۲۶-۱۱-۲۵ (صبح): بازبینی عمیق روی HEAD 26ed2e25 — سه یافتهٔ NB-50 (فقط ثبت
  رکورد) و NB-51 (همگام‌سازی docstring و COLAB.md؛ کامیت‌های 47e73a08 و
  1491acc9) و NB-52 (بازیابی tail بریدهٔ bug.md از تاریخ git؛ همین کامیت).
  شمارش eq تغییری نکرد (موتور ۵۱ + وب ۸۱) — فیکس‌ها فقط مستندات/docstring‌اند.
  کشف فرایندی: بریدگی tail از چرخه‌های قبل مخفی مانده بود چون مقایسهٔ
  fetch-back با لوکالِ بریده انجام می‌شد (NB-52). تست واقعی `--selftest` در
  Colab همچنان لازم است. PROJECT_HANDOFF.txt دست‌نخورده ماند.
- چرخهٔ ۲۰۲۶-۱۱-۲۳: بازبینی عمیق مستقل روی HEAD 8b740144 (کد از ۲۰۲۶-۱۱-۱۶
  بی‌تغییر: telescrape.py = ۲۴۱,۷۱۹ بایت، blob 09fb3d01) — **سه یافتهٔ جدید
  قابل‌اثبات: NB-47 و NB-48 در `_finish_login` مسیر بکاپ وب، و NB-49 در فرانت
  (سه دکمه با GET به endpointهای POST-ONLY).** خواندن خط‌به‌خط کامل دوباره انجام
  شد؛ هم‌گامی preview.html با PAGE وارسی شد؛ شمارش eq (موتور ۵۱ / وب ۸۱) و
  اسکن‌های خودکار (bare except / mutable default / کاراکتر U+FFFD) همگی تمیز.
  **ریسک فرایندی این چرخه:** پوشِ میانی 06bc92f به‌دلیل محدودیتِ ابزار خواندنِ
  sandbox، فایل `telescrape.py` را قطع‌شده (۶۳,۸۹۷ بایت) نوشت — بلافاصله در کامیت
  بعدی 0e961cb با فایل کامل و fetch-back بایت‌دقیق اصلاح شد؛ تاریخ وب‌هوکِ ریپو
  این دو کامیت متوالی را نشان می‌دهد و حالت فعلی سالم است. کاندیدهای بررسی‌شده و
  ردشده (باگ نیستند): ساخت jsonify داخل LOCK سریع و بی‌شبکه است؛
  `del _MSGS[:-200]` همیشه کوتاه‌تر از حد است؛ `size // MB` برای size=0 بی‌خطر
  است؛ translate روی api_hash تغییر رفتار نمی‌دهد. تست‌های خودکار: بدون پایتون در
  sandbox — نه `--selftest` و نه `ast.parse` اجرا شد؛ به‌جای آن بازبینی دستی +
  diff بایت‌دقیق + fetch-back بعد از هر پوش انجام شد؛ اجرای `--selftest` در Colab
  همچنان لازم است. شمارش eq تغییر نکرد (۵۱/۸۱؛ تست جدید اضافه نشد — سابقهٔ NB-46).
  `PROJECT_HANDOFF.txt` طبق قاعدهٔ مأموریت دست نخورد. فیکس‌های NB-47/48 سمت‌سرورند
  و در preview نیستند (درست)؛ نشانگر NB-49 هم در telescrape.py و هم در preview.html = ۳.
- چرخهٔ ۲۰۲۶-۱۱-۲۰: بازبینی عمیق مستقل روی HEAD bb9b901c (۵,۰۲۵ خط؛ telescrape.py =
  ۲۴۱,۷۱۹ بایت، blob 09fb3d01 — بی‌تغییر از چرخهٔ ۱۱-۱۹) — **هیچ یافتهٔ جدید
  قابل‌اثباتی پیدا نشد؛ فیکسی لازم نبود و هیچ کامیت کدی انجام نشد.** این‌بار
  خواندن خط‌به‌خط روی نیمهٔ دوم فایل (خط ۳۲۰۱ تا ۵,۰۲۵: ادامهٔ api_zip_move،
  api_settings با فیکس WB-04، api_logout با فیکس‌های WB-03/NB-11/NB-13/NB-31،
  PAGE فرانت کامل، access gate/TUN، errorhandlerها و _selftest وب) تکمیل شد و
  چرخهٔ ۱۱-۱۹ روی نیمهٔ اول بود — با این دو، کل فایل دو چرخهٔ متوالی پوشش کامل دارد.
  فیکس‌های NB-39 (بن‌بست get_me)، NB-22 (کلاینت تازهٔ gate)، WB-05 (بافر seq)
  و WB-13 (تنظیمات تمام‌صفحه) در کد وارسی شدند. اسکن‌های خودکار: bare except /
  آرگومان پیش‌فرض mutable / الگوی سکرت — همگی صفر. شمارش eq دقیقاً مطابق
  انتظار: موتور ۵۱ (منها ۱۴ در شاخهٔ HAS_CRYPTO = ۳۷ بدون cryptography) و وب ۸۱.
  هم‌گامی preview.html با PAGE وارسی شد — نشانگرهای NB-44/40/41/25/45 در هر دو
  حاضرند؛ NB-46 فیکس سمت‌سرور است و در پیش‌نمایش نیست (درست). ادعای «موتور ۵۱ +
  وب ۸۱» در COLAB.md و telescrape.ipynb با شمارش واقعی هم‌خوان است.
- چرخهٔ ۲۰۲۶-۱۱-۱۹: بازبینی عمیق مستقل روی HEAD fd3375f7 (۵,۰۲۶ خط؛ telescrape.py =
  ۲۴۱,۷۱۹ بایت، blob 09fb3d01 — بی‌تغییر نسبت به چرخهٔ ۱۱-۱۷) — **هیچ یافتهٔ جدید
  قابل‌اثباتی پیدا نشد؛ فیکسی لازم نبود و هیچ کامیت کدی انجام نشد.** کل فایل خط‌به‌خط
  خوانده و تحلیل شد (موتور/Throttle/tg_call+download/NB-28، crypto بکاپ NB-12،
  App/scrape/resume/NB-38، login/_login_wait/NB-36، CLI، لایهٔ وب کامل، ماشین حالت
  لاگین/WB-14، PAGE فرانت، access gate، _selftest). فیکس‌های NB-45 (ریست lastSeq) و
  NB-46 (resend_fail) در کد وارسی شدند (`d.last_seq < lastSeq` + شمارش resend_fail = ۳:
  دو رشته fa/en + یک مصرف). هم‌گامی preview.html با PAGE (کلاس NB-43) وارسی شد —
  نشانگرهای NB-44/40/41/25/45/46 در هر دو حاضرند؛ تنها تفاوت، هدرِ mock پیش‌نمایش است.
  شمارش ماشینی تست‌ها دوباره تأیید شد (eq = ۱۳۴: خط ۸۲ تعریفِ موتور یعنی ۵۱ تست —
  منها ۱۴ داخل HAS_CRYPTO = ۳۷ — و خط ۴۶۵۶ تعریفِ وب یعنی ۸۱ تست) و با
  نوت‌بوک/COLAB.md سازگار است. سلامت telescrape.ipynb وارسی شد (سلول‌ها و ادعای
  «موتور ۵۱ + وب ۸۱ پاس»). اسکن‌های خودکار (except لخت، آرگومان پیش‌فرض mutable،
  نشت سکرت) بی‌یافته بود. PROJECT_HANDOFF.txt طبق قاعدهٔ تسک دست‌نخورده ماند.
  یادداشت صادقانه: محیط ایجنت پایتون ندارد — `--selftest` در این چرخه اجرا نشد؛
  وارسی مرور دستی + fetch-back بایت‌دقیق است؛ اجرای آن در Colab لازم است.
  کاندیدهای بررسی‌شده و ردشده در این چرخه: orphaned client در مسیر خطای میانیِ
  api_login_start (STATE["client"] قبل از _connect_and_flow صفر می‌شود؛ اگر
  make_client/App وسط راه fail کند کلاینت قدیمی قطع نمی‌ماند — اما make_client فقط
  سازندهٔ حافظه‌ای Telethon بدون اتصال است و عملاً خطا نمی‌دهد؛ مسیر غیرواقعی، رد).
  کاندیدهای ردشدهٔ چرخه‌های قبل همگی بازبینی و پابرجا هستند.
- چرخهٔ ۲۰۲۶-۱۱-۱۷: بازبینی عمیق مستقل روی HEAD 3ad5f095 (۵,۰۲۶ خط؛ telescrape.py =
  ۲۴۱,۷۱۹ بایت، blob 09fb3d01 — بی‌تغییر نسبت به جلسهٔ دوم چرخهٔ ۱۱-۱۶) — **هیچ یافتهٔ
  جدید قابل‌اثباتی پیدا نشد؛ فیکسی لازم نبود و هیچ کامیت کدی انجام نشد.** کل فایل خط‌به‌خط
  خوانده و تحلیل شد (موتور/Throttle/tg_call+download/NB-28 quotaها، crypto بکاپ NB-12،
  App/session/legacy، dialogs/resolve/safe_ext/sanitize، scrape/resume/NB-38 flush،
  login/_login_wait/NB-36، CLI، لایهٔ وب کامل، ماشین حالت لاگین/WB-14، access gate/TUN،
  _selftest موتور ۵۱ + وب ۸۱). هم‌گامی preview.html با PAGE (کلاس NB-43) وارسی شد:
  نشانگرهای NB-45 (ریست lastSeq) و NB-46 (resend_fail) و بدنهٔ فرانت در هر دو حاضرند و
  انتهای سالم `</html>` در هر دو حفظ شده است. اسکن‌های خودکار (except لخت، آرگومان پیش‌فرض mutable،
  نشت توکن/سکرت در لاگ و f-string) بی‌یافته بود — توکن فقط در پاسخ /api/state (طراحی CSRF)
  و مقایسهٔ compare_digest می‌آید. کاندیدهای بررسی‌شده و ردشده در این چرخه: GET/POST
  /api/settings بدون _require_ready (بدون سکرت/مدارک؛ در فاز setup هم فقط DEFAULTS/فایل
  تنظیمات — بی‌ضرر، طرح موجود)؛ بلعیده‌شدن متن پیام‌های kind=Other در فایل txt جداگانه
  (متن در all_texts.md می‌ماند؛ مرزبندی عمدی کلاس‌بندی)؛ رشد نامحدود buf تونل
  cloudflared (چند ده خط stderr — ناچیز)؛ translate ارقام فارسی روی api_hash در get_creds
  (روی ورودی hex ۳۲کاراکتری بی‌اثر). کاندیدهای ردشدهٔ چرخه‌های قبل همگی بازبینی و پابرجا
  هستند. یادداشت صادقانه: محیط ایجنت پایتون ندارد — `--selftest` در این چرخه اجرا نشد؛
  وارسی مرور دستی + fetch-back بایت‌دقیق است.
- چرخهٔ ۲۰۲۶-۱۱-۱۶ (جلسهٔ دوم): بازبینی عمیق مستقل روی HEAD f9bc1de1 (۵,۰۲۶ خط؛
  telescrape.py = ۲۴۱,۷۱۹ بایت، blob 09fb3d01) — **هیچ یافتهٔ جدید قابل‌اثباتی پیدا
  نشد؛ فیکسی لازم نبود و هیچ کامیت کدی انجام نشد.** کل فایل دوباره خط‌به‌خط خوانده و
  تحلیل شد (موتور، Throttle، tg_call/download، crypto بکاپ NB-12، App/scrape/resume،
  login/_login_wait، CLI، لایهٔ وب، ماشین حالت لاگین، PAGE فرانت، access gate،
  _selftest). فیکس‌های تازهٔ NB-45 (ریست lastSeq پس از ریستارت سرور) و NB-46
  (پیام resend_fail) در کد وارسی و سالم اعلام شدند؛ هم‌گامی preview.html با PAGE
  (کلاس NB-43) مجدداً تأیید شد — نشانگر NB-45 در هر دو حاضر است. شمارش ماشینی
  تست‌ها دوباره تأیید شد (موتور ۵۱ eq — منها ۱۴ داخل HAS_CRYPTO = ۳۷؛ وب ۸۱ eq).
  اسکن‌های خودکار (except لخت، آرگومان پیش‌فرض mutable، نشت سکرت) بدون یافته.
  PROJECT_HANDOFF.txt طبق قاعدهٔ تسک دست‌نخورده ماند. یادداشت صادقانه: محیط ایجنت
  پایتون ندارد — `--selftest` در این چرخه اجرا نشد؛ وارسی مرور دستی + fetch-back
  بایت‌دقیق است؛ اجرای `--selftest` در Colab لازم است. کاندیدهای بررسی‌شده و
  ردشده در این چرخه: بازگشت `True` از colab_launch وقتی هیچ سکرتی خوانده نشده
  (vacuous truth — سازگار با docstring و پیام ln_none_passed؛ رد)؛ بلعیده‌شدن
  Stopped در `except Exception` بیرونیِ resolve (در عمل unreachable — resolve
  هرگز با stoppable اجرا نمی‌شود و STOP در آن مسیرها ست نمی‌شود؛ رد)؛
  `except Exception: return None` در count_msgs (Stopped از napِ شاخهٔ
  FloodWait از خودِ هندلر بلند می‌شود و بلعیده نمی‌شود؛ رد)؛ به‌تعویق‌افتادنِ
  یک سیکل poll در ریست lastSeq وقتی بافر پس از ریستارت هنوز خالی است
  (last_seq=since برمی‌گردد؛ با اولین پیام جدید last_seq کوچک‌تر می‌شود و
  lastSeq صفر می‌شود — خودترمیم، رد)؛ ناهم‌اندازه‌ی پاک‌سازی خط در _ui_end
  نسبت به _ui_tick (عرض بیشتر پاک می‌شود، بی‌ضرر؛ رد). کاندیدهای ردشدهٔ
  چرخه‌های قبل همگی بازبینی و پابرجا هستند.
- چرخهٔ ۲۰۲۶-۱۱-۱۶: بازبینی عمیق روی HEAD 987c7245 (۵,۰۱۸ خط؛ telescrape.py =
  ۲۴۰,۹۳۲ بایت، blob 43a88676) — دو یافته: NB-45 (بسته، کامیت 50e2643) و NB-46
  (بسته، همان کامیت؛ هر دو فیکس در یک کامیت چون هر دو کوچک‌اند و preview.html
  هم‌گام شد). پیش از فیکس، anchorها (خط `lastSeq = Math.max` و بلوک exceptِ
  resend) یگانه بودند؛ پس از پوش، fetch-back هر دو فایل بایت‌دقیق تأیید شد
  (pyIdentical/prevIdentical = true). شمارش تست‌ها تغییری نکرد (موتور ۵۱ + وب ۸۱؛
  هر دو فیکس فرانتی/پیام‌اند) — telescrape.ipynb و COLAB.md به‌روزرسانی لازم
  نداشتند. PROJECT_HANDOFF.txt طبق قاعدهٔ تسک دست‌نخورده ماند. یادداشت صادقانه:
  محیط ایجنت پایتون ندارد — `--selftest` در این چرخه اجرا نشد؛ وارسی مرور دستی +
  fetch-back بایت‌دقیق است؛ اجرای `--selftest` و تست دستی NB-45 (ریستارت سرور
  وسط اسکرپ) در Colab لازم است. کاندیدهای بررسی‌شده و ردشده در این چرخه:
  `_ensure` بدون ارتقای نسخه (رد چرخه‌های قبل، پابرجا)؛ `_detect_secrets`
  بیرون از LOCK در api_state (اتمیک، پابرجا)؛ بلعیدن load_dialogs در
  _finish_login (empty-state retry دارد، پابرجا)؛ استفادهٔ دوباره از
  `dataset.old` بعد از busy(false) (رفتار درست)؛ edge در `_login_wait` با
  KBD بیرون از sleep (مرزی، بی‌ضرر)؛ ریست‌نشدن lastSeq پس از ریستارت سرور
  (همین چرخه تأیید و به‌عنوان NB-45 فیکس شد)؛ پیام غلط resend-fail (همین چرخه
  به‌عنوان NB-46 فیکس شد). کاندیدهای ردشدهٔ چرخه‌های قبل همگی پابرجا هستند.
- چرخهٔ ۲۰۲۶-۱۱-۱۴: بدون باگ جدید (HEAD 57afcc3c؛ blob 43a88676) — هم‌گامی preview/PAGE و شمارش تست ۵۱/۸۱ ماشینی تأیید شد؛ شرح کامل کاندیدهای ردشده در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۱۳ (دو جلسه): بدون باگ جدید (HEAD 2ae8936a / e52ff1c5) — نشانگرهای NB-44/40/41/25 و PHASE_FA/bk_msg در preview و PAGE هر دو حاضر.
- چرخهٔ ۲۰۲۶-۱۱-۱۱: بدون باگ جدید (HEAD 4b95bb97).
- چرخهٔ ۲۰۲۶-۱۱-۱۰: بدون باگ جدید (HEAD 4bb71c38).
- چرخهٔ ۲۰۲۶-۱۱-۰۹ (دو جلسه): بدون باگ جدید (HEAD ee97652 / 508709d).
- چرخهٔ ۲۰۲۶-۱۱-۰۷: NB-44 (بسته، فیکس e1cc4dc؛ preview.html در همان کامیت بازسازی شد) (HEAD a166603).
- چرخهٔ ۲۰۲۶-۱۱-۰۶: NB-41 (بسته، فیکس a1da797 — کامیت اول 894d0218 truncate شده بود)، NB-42 (f26360b)، NB-43 (dea95b1) (HEAD e998edc).
- چرخهٔ ۲۰۲۶-۱۱-۰۵ (سابقه): بازبینی کامل (HEAD — رکورد کامل در تاریخچهٔ git؛ NB-40 بسته شد).
- چرخهٔ ۲۰۲۶-۱۱-۰۴ (سابقه): NB-38 فیکس 18fbb8e، NB-39 باز شد (بعداً df4f11e بسته شد) (HEAD 33a4f43).
- چرخهٔ ۲۰۲۶-۱۱-۰۲ (سابقه): NB-37 فیکس 852c144 (HEAD 7f2516e)؛ ۱۱-۰۱: NB-36 فیکس 9419ab6؛ ۱۰-۳۰: NB-31/32/33؛ ۱۰-۲۹: NB-26…NB-30. (بازیابی NB-52: ادامهٔ رکوردهای قدیمی در هیچ snapshot موجود نیست — قربانی بریدگی تاریخی فایل.)

