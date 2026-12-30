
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
- چرخهٔ ۲۰۲۶-۱۲-۲۸ (چرخهٔ ۶۰ — دوازدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `5c6cc53c`؛ blob `dffbaf3a` — فایل کد از چرخهٔ ۳۳ تغییر نکرده). بازخوانی کامل خط‌به‌خط موتور (UI helpers، Throttle/tg_call، crypto بکاپ NB-12، secrets/NB-15، download/scrape، login، لانچر NB-21، ماشین حالت وب WB-14، همهٔ endpointها، gate/TUN، selftestها) + اسکن فرانت (fetch/token/escapeHtml/localStorage). کاندیدهای ردشده: دوباره‌نویسی مقصدِ هم‌نام در api_zip_move (عمدی، الگوی پروژه)، _rm(tmp_enc) پس از os.replace موفق در make_session_backup (بی‌ضرر)، رقابت دو api_progress روی _drain_msgs (هر پیام یک‌بار پاپ می‌شود)، _finish_login بدون گارد STATE["app"] (api_login_start همیشه پیش از آن _get_app می‌زند)، --selftest در cli_main (مسیر مرده؛ main خودش هندل می‌کند)، برش sent به ۱۲۸ بایت در _check_token (توکن ۴۸ نویسه‌ای است). تست اجرایی در این محیط ممکن نشد (بدون پایتون/شبکه)؛ آخرین وارسی ماشینی ۵۱/۸۱ در چرخهٔ ۱۱-۱۴ و blob از آن پس ثابت است.
- چرخهٔ ۲۰۲۶-۱۲-۲۹ (چرخهٔ ۶۱ — چهلمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `81083db7` (docs چرخهٔ ۶۰)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۴۰,۲۴۲ بایت، blob `4b04d6af` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43`، COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر (git-blob-sha محلی هر شش فایل با sha1sum در bash دقیقاً = ریموت).
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۷–۶۰): `report`/`offer_download`/`start_chat` (مسیر NB-23)، `export_list`/`count_msgs`، هلپرهای وب `_detect_secrets`/`_client_alive`/`_net_error`/`_bg_call`/`_to_int`/`_valid_api_id`/`_valid_hash`/`_zip_path` (WEB-08)، `_job_payload`/`_res_payload`/`_job_done` (WB-14)، دروازهٔ دسترسی موج TUN کامل (`_check_token` با پشتیبان ?t=، PAGE_401، `_access_gate`، `_access_remember` کوکی HttpOnly، هندلرهای 404/500 بدون leak) و آغاز خودتست وب (NB-15/NB-19/NB-21) — همگی سالم.
  اسکن‌های ماشینی بی‌یافته (except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر، نشانهٔ سکرت صفر)؛ S strings fa/en = ۸۹/۸۹ (S_PARITY_OK)، W = ۵۶/۵۶ (W_PARITY_OK)؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل.
  هم‌گامی preview.html با PAGE با diff واقعی (هدر ۳ خطی + شیم ۱۸ خطی + ترمیناتور — SYNC_OK؛ روش: PAGE خط ۳۳۲۵ تا `</html>"""`، preview = خط ۴–۶ + شیم + ۲۵ به بعد).
  کاندیدهای ردشده (پابرجای ۴۰/۴۳/۵۲): کوکی ts_key بدون Secure (سرور HTTP تونل‌شده؛ Secure کوکی را می‌شکند)، پشتیبان ?t= در _check_token (طراحی WB-09)، برش ۱۲۸بایتی compare_digest (هر دو طرف برش می‌خورند)، ترجمهٔ ارقام فارسی روی api_hash در _valid_hash (بی‌اثر روی hex)، بازگشت None در count_msgs پس از FloodWait سه‌گانه (طراحی عمدی).
  تست اجرایی در این محیط ممکن نشد (بدون پایتون/شبکه)؛ آخرین وارسی ماشینی ۵۱/۸۱ در چرخهٔ ۱۱-۱۴ و blob از آن پس ثابت است. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۳۰ (چرخهٔ ۶۲ — چهل‌ویکمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `22c34fb2` (docs چرخهٔ ۶۱)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵ — git-blob-sha محلی با printf header + sha1sum دقیقاً = ریموت)؛ bug.md = ۴۲,۸۸۸ بایت، blob `c7ba36d5` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43`، COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر (خروجی فهرست ریموت).
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۷–۶۱): سوئیت کامل خودتست موتور خط ۱۹۰۰–۲۰۳۶ (sanitize/safe_ext/norm_phone/Throttle/is_disk_full/ui_slice/say/folder_for/json/بلوک NB-12 بکاپ)، مسیر انتخاب CLI (load_dialogs/make_item/_match/item_row/pick_from_list)، resolve کامل (TME_RE/USERNAME_RE/_get_entity/t.me/c با PeerChannel signed)، export_list، آغاز scrape (resume/state.json/NB-08/gardهای پروگرس) و هر سه endpoint زیپ (api_zip/api_zips/api_zip_move با گارد _zip_path/_safe_dest و رد .tmp/.part) — همگی سالم.
  اسکن‌های ماشینی بی‌یافته (except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر در همهٔ فایل‌ها؛ تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic)؛ S strings fa/en = ۸۹/۸۹، W = ۵۶/۵۶؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل؛ JSON نوت‌بوک معتبر (۱۰ سلول).
  هم‌گامی preview.html با PAGE با diff واقعی تأیید (تنها تفاوت: هدر ۳ خطی + شیم ۱۸ خطی + ترمیناتور newline — SYNC_OK).
  کاندیدهای ردشده (پابرجای چرخه‌های ۴۳/۴۷): «س» در raise last در load_dialogs پس از سه تلاش ناموفق (متغیر همیشه ست می‌شود)، فیلتر عددی pick_from_list روی items به‌جای view (عمدی — آیدی دقیق همیشه کار کند)، بازنویسی مقصد هم‌نام در api_zip_move با os.remove (الگوی مستند پروژه)، دسترسی به item["username"] در _match بدون کلید (make_item همیشه مقدار می‌دهد حتی None).
  تست اجرایی در این محیط ممکن نشد (بدون پایتون/شبکه)؛ آخرین وارسی ماشینی ۵۱/۸۱ در چرخهٔ ۱۱-۱۴ و blob از آن پس ثابت است. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۶ (چرخهٔ ۵۹ — سی‌ونهمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `6cc626b2` (docs چرخهٔ ۵۸)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۳۶,۸۳۶ بایت، blob `b8f64e36` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43` و COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر (git-blob-sha محلی هر شش فایل دقیقاً = ریموت).
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۶–۵۸): هستهٔ انتخاب/CLI موتور — load_dialogs (۳تلاش/timeout ۶۰۰/FloodWait-nap)، _match/item_row/pick_from_list (صفحه‌بندی/جست‌وجو/انتخاب با آیدی منفی)، TME_RE/USERNAME_RE/_get_entity و resolve کامل (t.me/c با PeerChannel/برچسب invite-لینک/آیدی مثبت-منفی با resolve_id)، export_list با chmod 0o600؛ به‌همراه هدر/کانفیگ/PROFILES، سکشن کامل strings S (fa/en — تساوی کلیدها ماشینی، تنها اختلافِ استخراج = خط نشانگر «fa» خودش)، Throttle کامل (jitter/rest/cap 4x/decay)، tg_call/NB-28 و download/NB-06 (DiskLow، STALL، سقف مستقل floods، os.replace پس از ۰بایتی) — همگی سالم.
  اسکن‌های ماشینی بی‌یافته: except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر، نشانهٔ سکرت صفر (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic)؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل.
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود. کاندیدهای ردشدهٔ قبلی پابرجاست. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۶ (چرخهٔ ۵۸ — سی‌وهشتمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `8e78d7fa` (docs چرخهٔ ۵۷)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۳۴,۶۱۵ بایت، blob `cc94b6b7` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43` و COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر (git-blob-sha محلی هر شش فایل دقیقاً = ریموت).
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۵–۵۷): ماشین کامل لاگین وب (_finish_login با NB-09/NB-39/NB-47/NB-48/WB-14، _connect_and_flow با NB-27، api_login_start با NB-12/NB-26/NB-30/NB-31، api_login_code با NB-46، api_login_resend، api_login_2fa با WB-07، _require_ready) + _selftest وب (هلپرهای _to_int/_read_kernel_secrets/gate از خط ۴۶۵۸) + COLAB.md کامل (سلول‌های ۱/۲ب/۳ب/۴، نوت NB-51، تذکر cryptography→موتور ۳۷) + نوت‌بوک (سلول‌ها و جدول سکرت‌ها هم‌گام با COLAB.md) + هم‌گامی preview.html با PAGE با diff واقعی (هدر + شیم + ترمیناتور — PAGE_PREVIEW_SYNC_OK).
  اسکن‌های ماشینی بی‌یافته: except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر، نشانهٔ سکرت صفر (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic)؛ S strings fa/en = ۸۹/۸۹ (S_PARITY_OK)، W = ۵۶/۵۶ (W_PARITY_OK)؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل؛ ۱۸ endpoint ثبت‌شده.
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود. کاندیدهای ردشدهٔ قبلی (نوشتن phase بیرون از LOCK = انتساب اتمیک، ۴۰/۴۳ و غیره) پابرجاست. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۵ (چرخهٔ ۵۷ — سی‌وهفتمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `c7b39f01` (docs چرخهٔ ۵۶)؛ telescrape.py = ۵,۰۴۳ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۳۲,۴۵۸ بایت، blob `e3ba66f3` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43` و COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر (هر پنج blob با sha1 محلی دقیقاً = ریموت).
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۴–۵۶): لایهٔ کامل endpointهای زیپ و پیشرفت (_zip_path/WEB-08، _safe_dest/UIUX-2، _bad_token/WB-09، api_chat/NB-17، api_start (قفل job/STOP/PROG reset/NB-25)/api_stop/api_progress (بافر seq‌دار _drain_msgs/WB-05، ۲۰۰ پیام)، api_zip/api_zips/NB-33، api_zip_move با بازنویسی مقصد هم‌نام) + api_state (NB-15/NB-21/NB-31/WB-13/UIUX-2) + سازنده‌های خروجی export_list/_chmod و report/offer_download + start_chat/NB-23 و settings_screen — همگی سالم و منطبق بر فیکس‌های ثبت‌شده.
  اسکن‌های ماشینی بی‌یافته: except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر، نشانهٔ سکرت صفر (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست)؛ S strings fa/en = ۸۹/۸۹ (S_PARITY_OK)، W = ۵۶/۵۶ (W_PARITY_OK)، همهٔ کلیدهای مصرفی t() (۸۰ کلید) و wt() (۵۴ کلید) موجود (تنها «sp_» پیشوند داینامیک)؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل.
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود. کاندیدهای ردشدهٔ قبلی (۴۰/۴۳ و غیره) پابرجاست. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۳ (چرخهٔ ۵۶ — سی‌وششمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `131b8f53` (docs چرخهٔ ۵۵)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۳۰,۶۲۳ بایت، blob `37e1cc7a` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43` و COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر.
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۳–۵۵): سکشن‌های کامل strings fa/en (هم‌ارزی کلیدها ماشینی ۸۹/۸۹ — STRINGS_PARITY_OK) و پیام‌های دوزبانهٔ وب W (۵۶/۵۶ — W_PARITY_OK)، bg loop/run (stoppable/STOP/finally) + nap + Throttle کامل + tg_call/NB-28 + is_disk_full، هلپرهای فایل (sanitize/load_json/save_json اتمیک/_rm/_chmod/build_link/fmt_date/_write_sidecar/safe_ext/NB-15/classify/make_zip/NB-07/folder_for/P4-6) — همگی سالم. هم‌گامی preview.html با PAGE با diff واقعی خط‌دقیق (هدر + شیم + ترمیناتور — PAGE_PREVIEW_SYNC_OK).
  اسکن‌های ماشینی بی‌یافته: except لخت صفر، U+FFFD صفر، سکرت هاردکد صفر؛ eq = ۱۳۴ خام («eq(») − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل.
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود. کاندیدهای ردشدهٔ ثبت‌شدهٔ قبلی (۴۰/۴۳ و غیره) پابرجاست. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۳ (چرخهٔ ۵۵ — سی‌وچهارمین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `4dce86c2` (docs چرخهٔ ۵۴)؛ telescrape.py = ۵,۰۴۳ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۲۸,۶۵۸ بایت، blob `210a66fe` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت؛ preview `59ee3c43` و COLAB.md `32d5cd38` و PROJECT_HANDOFF.txt `a6dffaa2` بی‌تغییر.
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۵۳–۵۴): لایهٔ کامل api_logout (NB-11/WB-03/NB-13/NB-31) و کل فرانت‌اند PAGE خط‌به‌خط (سکشن‌های setup/login/main/progress/result/settings/account، دیالوگ‌ها، ماشین poll با WB-05/12/45/18/NB-29/25/34/32/40/41/49، escapeHtml/NB-16، dlgClose/NB-44، loadZips/moveZip با WB-10 و ts_mv_dest، buildSpeedSeg/mbToggle/WB-13، applyTheme و matchMedia، و فرم‌های setupForm/codeForm/twoFaForm/resendBtn/setForm با گاردهای busy/NB-35). همگی سالم و منطبق بر فیکس‌های ثبت‌شده.
  اسکن‌های ماشینی بی‌یافته: except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر، نشانهٔ سکرت صفر (سه needle بررسی‌شده: STATE.update خط ۲۸۱۸، کلمهٔ OSError خط ۱۲۴۵، خودتست bk.restore خط ۲۰۲۸ — همگی بی‌خطر)؛ eq = ۱۳۴ خام («eq(») − ۲ تعریف = موتور ۵۱ + وب ۸۱ — دقیقاً همان چرخه‌های قبل.
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود. کاندیدهای ردشدهٔ قبلی (۴۰/۴۳ و غیره) پابرجاست. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۱ (چرخهٔ ۵۴ — سی‌وسومین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `cf60130b` (docs چرخهٔ ۵۳)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۲۶,۲۵۲ بایت، blob `8356329a` = ریموت؛ نوت‌بوک = ۷,۰۳۸ بایت، blob `53205f83` = ریموت. git-blob-sha محلی هر سه فایل دقیقاً = blob ریموت — بی‌تغییری بایت‌به‌بایت ریاضی تأیید شد.
  بازخوانی متمرکز این چرخه (نواحی متفاوت از ۴۹–۵۳): سوئیت کامل خودتست موتور (خطوط ۱۹۰۲–۲۰۳۶: eq و آمار ok/fail، sanitize (specials/traversal/blank/limit)، safe_ext، norm_phone شامل ارقام فارسی و ورودی‌های نامرتب، Throttle (mult/cap 4x/decay/pause)، is_disk_full، ui_slice (نشانهٔ ترکیبی)، say/wrap، folder_for (rename/fresh)، roundtrip json، و کل بلوک NB-12 بکاپ (bk.roundtrip/wrongpass/badmagic/shortheader، _session_ok روی سشن سالم/غایب/۰بایتی، make_session_backup بدون فایل موقت لخت، restore سالم/غایب)) و بلوک ۲۰۳۸–۲۶۲۵ (dispatch --selftest/--selftest-engine، WEB-07: سوئیت موتور قبل از وب در فایل یکپارچه). همگی سالم و منطبق بر فیکس‌های ثبت‌شده.
  اسکن‌های ماشینی بی‌یافته: except لخت صفر، eval/exec/pickle صفر، U+FFFD صفر، نشانهٔ سکرت صفر (تنها «XXXX» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic)؛ eq = ۱۳۲ فراخوانی («    eq(») + ۲ تعریف = ۱۳۴ خام — دقیقاً همان موتور ۵۱ + وب ۸۱ چرخه‌های قبل؛ blobهای preview `59ee3c43` و COLAB.md `32d5cd38` بی‌تغییر (هم‌گامی preview/PAGE به‌صورت ریاضی پابرجا)؛ PROJECT_HANDOFF.txt دست‌نخورده. محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود. کاندیدهای ردشدهٔ قبلی (۴۰/۴۳ و غیره) پابرجاست. **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۲۱ (چرخهٔ ۵۳ — سی‌ودومین چرخهٔ متوالی): بدون باگ جدید.
  شواهد بی‌تغییری ریاضی: HEAD `b89a3a02` (docs چرخهٔ ۵۲)؛ telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` (بی‌تغییر از ۱۱-۲۵)؛ bug.md = ۲۴,۲۴۰ بایت، blob `e358407e`؛ git-blob-sha محلی هر دو فایل دقیقاً = blob ریموت. بازخوانی متمرکز این چرخه (نواحی متفاوت از ۴۹–۵۲): ماژول کامل بکاپ رمزنگاری NB-12 (bk_encrypt/decrypt با salt/nonce تازه و AAD=BK_MAGIC، _session_ok، get_backup_password، make_session_backup اتمیک با finally، restore با پش‌نویسی os.replace و گارد SQLite، backup_active)، make_client/_disconnect/_get_me/NB-09، _cleanup_previous_session، سیم‌کشی بکاپ در app_main (NB-12/NB-14)، لانچر COLAB کامل (_port_free/NB-21، _start_cloudflared/TUN، _read_kernel_secrets، probe /api/state با key، تایید سرتاسری سکرت‌ها، proxyPort)، دروازهٔ دسترسی TUN (_check_token/WB-09، _access_gate، _access_remember کوکی HttpOnly) و آغاز _selftest وب. اسکن‌های ماشینی بی‌یافته (تنها «XXXX2» = منفی‌ساز عمدی خودتست)؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱؛ blobهای نوت‌بوک `53205f83`، preview `59ee3c43` و COLAB.md `32d5cd38` بی‌تغییر؛ PROJECT_HANDOFF.txt دست‌نخورده. کاندیدهای ردشده (پابرجای ۴۰/۴۳): برش ۱۲۸بایتی compare_digest (هر دو طرف برش می‌خورند)، کوکی ts_key بدون Secure (سرور HTTP تونل‌شده)، پشتیبان ?t= (طراحی WB-09)، items=[]/resolve_cache={} در STATE.update (آبجکت literal، نه آرگومان پیش‌فرض). **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
- چرخهٔ ۲۰۲۶-۱۲-۱۹ (چرخهٔ ۵۲ — سی‌ویکمین چرخهٔ متوالی): بدون باگ جدید.
  بازبینی عمیق روی HEAD `aae77dcc` (telescrape.py = ۵,۰۴۲ خط / ۲۴۳,۸۸۰ بایت، blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵؛ bug.md = ۵۷,۶۲۰ بایت، blob `554d83e2` = ریموت).
  شواهد بی‌تغییری: git-blob-sha محلی هر دو فایل دقیقاً = blob ریموت — بی‌تغییری بایت‌به‌بایت ریاضی تأیید شد.
  بازخوانی متمرکز این چرخه: سکشن strings کامل fa/en (تساوی کلیدها ماشینی: ۸۹/۸۹ — KEYS_PARITY_OK)، پیام‌های دوزبانهٔ وب W (۵۶/۵۶ — W_PARITY_OK) و وجود همهٔ کلیدهای مصرفی t()/wt() (تنها «sp_» = پیشوند داینامیک sp_gentle/normal/fast)، bg loop/run/nap، Throttle کامل، tg_call/NB-28، فایل‌هلپرها (sanitize/load_json/save_json اتمیک/safe_ext/NB-15/make_zip/NB-07/folder_for/P4-6)، classify — همگی سالم.
  وارسی‌های ماشینی: اسکن except لخت / eval-exec-pickle / U+FFFD / نشانه‌های سکرت بی‌یافته (تنها «XXXX2» خط ۲۰۰۲ = منفی‌ساز عمدی خودتست bk.badmagic)؛ eq = ۱۳۴ خام − ۲ تعریف = موتور ۵۱ + وب ۸۱؛ blobهای نوت‌بوک `53205f83` و preview `59ee3c43` و COLAB.md `32d5cd38` بی‌تغییر؛ هم‌گامی preview.html با PAGE با diff واقعی (هدر + شیم + ترمیناتور — SYNC_OK).
  کاندید جدیدی تأیید نشد؛ کاندیدهای ردشدهٔ چرخه‌های قبل پابرجاست.
  **Zero new confirmed bugs → NO code changes per «حدس = باگ نیست».**
  نگهداری: رکوردهای پرحجم ۳۵–۵۱ و رکوردهای ۱۱-۱۶ تا ۱۱-۲۷ به یک‌خطی فشرده شدند (bug.md نزدیک سقف ~۶۰KB بود)؛ شرح کامل کاندیدهای ردشدهٔ آن چرخه‌ها در تاریخچهٔ git محفوظ است.
  PROJECT_HANDOFF.txt دست‌نخورده؛ بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
- چرخهٔ ۲۰۲۶-۱۲-۱۸ (چرخهٔ ۵۱ — سی‌امین چرخهٔ متوالی): بدون باگ جدید (HEAD `9a4c510f`؛ blob `dffbaf3a`). بازخوانی فرانت PAGE کامل + کلاس App + ماشین حالت لاگین وب؛ فشرده‌سازی رکوردهای ۴۸/۴۹. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۱۷ (چرخهٔ ۵۰ — بیست‌ونهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `b0e94f24`؛ blob `dffbaf3a`). بازخوانی هستهٔ انتخاب/اسکرپ (pick_from_list تا offer_download) + انتهای خودتست وب + api_logout. جزئیات کامل در تاریخچهٔ git.
  PROJECT_HANDOFF.txt دست‌نخورده؛ بدون ریلیز (CI ندارد). تسک بدون دسترسی به رایانهٔ Maral اجرا شد؛
  محیط پایتون ندارد — `--selftest` اجرا نشد؛ وارسی مرور دستی + fetch-back بایت‌دقیق بود.
- چرخهٔ ۲۰۲۶-۱۲-۱۶ (چرخهٔ ۴۹ — بیست‌وهشتمین چرخهٔ متوالی): بدون باگ جدید (HEAD `63e9f533`؛ blob `dffbaf3a`). بازخوانی بک‌گراند-لوپ/Throttle/منوهای CLI/login؛ فشرده‌سازی رکوردهای ۴۱/۴۴.
- چرخهٔ ۲۰۲۶-۱۲-۱۶ (چرخهٔ ۴۸ — بیست‌وهفتمین چرخهٔ متوالی): بدون باگ جدید (HEAD `30a40c51`؛ blob `dffbaf3a`). بازخوانی بکاپ رمزنگاری NB-12/_finish_login/download؛ فشرده‌سازی رکوردهای ۴۶/۴۷.
- چرخهٔ ۲۰۲۶-۱۲-۱۴ (چرخهٔ ۴۷ — بیست‌وششمین چرخهٔ متوالی): بدون باگ جدید (HEAD `d1870598`؛ blob `dffbaf3a`).
  بازخوانی متمرکز: هستهٔ فایل/انتخاب، لایهٔ انتخاب CLI، گاردهای وب (_zip_path/_safe_dest)، api_zip_move، api_settings_post/WB-04، api_logout/WB-03؛ Zero new bugs.
- چرخهٔ ۲۰۲۶-۱۲-۱۴ (چرخهٔ ۴۷ — بیست‌وششمین چرخهٔ متوالی): بدون باگ جدید (HEAD `d1870598`؛ blob `dffbaf3a`). بازخوانی هستهٔ فایل/انتخاب، لایهٔ انتخاب CLI، گاردهای وب، api_zip_move/settings_post/logout؛ ⚠️ درس فرایندی: پوش bug.md متنِ خام باشد نه base64 (حادثهٔ ۴۷ با کامیت‌های 180492fa→dfe0d80c ترمیم شد). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۱۴ (چرخهٔ ۴۶ — بیست‌وچهارمین چرخهٔ متوالی): بدون باگ جدید (HEAD `758dbc1e`؛ blob `dffbaf3a`). بازخوانی COLAB.md کامل، نوت‌بوک (۱۰ سلول)، هم‌گامی preview (SYNC_OK)؛ رکوردهای ۴۲/۴۳ فشرده شدند. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۱۲ (چرخهٔ ۴۴ — بیست‌ودومین چرخهٔ متوالی): بدون باگ جدید (HEAD `b852623f`؛ blob `dffbaf3a`). بازخوانی متمرکز: هدر/کانفیگ/PROFILES، download/NB-06، دروازهٔ TUN (_check_token/gate/کوکی HttpOnly)، _selftest وب. کاندیدهای ردشدهٔ ثبت‌شده: کوکی ts_key بدون Secure، پشتیبان ?t= (WB-09)، برش ۱۲۸بایتی compare_digest، گارد ۰بایتی download. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۹ (چرخهٔ ۴۳ — بیست‌ویکمین چرخهٔ متوالی): بدون باگ جدید (HEAD `02894e07`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). بازخوانی متمرکز: هستهٔ اسکرپ کامل (download/NB-06، scrape/resume/NB-38/NB-08)، منو/لاگین CLI، main/لانچر وب، _finish_login، _connect_and_flow. کاندیدهای ردشدهٔ ثبت‌شده: return False در download برای None، بلعیدن Exception در count_msgs، `if r and os.path.exists(r)` برای فایل ۰بایتی. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۸ (چرخهٔ ۴۲ — بیستمین چرخهٔ متوالی): بدون باگ جدید (HEAD `10ec32f0`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). بازخوانی متمرکز: لایهٔ فرانت‌اند PAGE کامل (فرم‌های setup/login/2fa با NB-35/49/WB-15، poll با WB-05/45/12/29/18، showResult/WB-09/10، loadZips/moveZip با NB-40/41، showSettings/WB-13، askConfirm، applyTheme)، هلپرهای وب (STATE، _detect_secrets، _net_error، _bg_call، _zip_path/WEB-08، _safe_dest)، لایهٔ امنیت WEB-06/TUN (_check_token، _access_gate، _access_remember کوکی HttpOnly)، Throttle/tg_call/NB-28، api_zips/api_zip_move/NB-33. کاندیدهای ردشدهٔ ثبت‌شده: setErr("resolve"/"max") بدون FIELD_GROUPS، catch بی‌صدای loadZips، بازنویسی مقصد هم‌نام در api_zip_move با os.remove. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۷ (چرخهٔ ۴۱ — نوزدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `4b403fef`؛ blob `dffbaf3a`). بازخوانی متمرکز: هستهٔ اسکرپ کامل (handle/NB-03، progress/state.json/NB-38، milestone، zip_partial)، download/NB-06، count_msgs، report/offer_download، settings_screen/NB-11/13، login/NB-36، make_client/app_main/NB-12/14، colab_launch/main/NB-20/21/WB-02، ماشین حالت لاگین وب (NB-26/30/27/46/47/48)، تمام endpointهای WEB-04 و _selftest هر دو سوئیت. کاندید ردشدهٔ ثبت‌شده: گارد `if r and os.path.exists(r)` در download برای فایل ۰بایتی (path همیشه truthy — کامنت درجا). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۶ (چرخهٔ ۴۰ — هجدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `418aded8`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). کاندید ردشدهٔ ثبت‌شده: کوکی ts_key بدون Secure flag (سرور HTTP تونل‌شده؛ سِت Secure کوکی را در http می‌شکند). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۶ (چرخهٔ ۳۹ — هفدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `6a00c81e`؛ blob `dffbaf3a` — بی‌تغییر از ۱۱-۲۵). کاندیدهای ردشدهٔ ثبت‌شده: `sorted(...)[0]` در folder_for (رفتار مستند P4-6)، `base = os.path.dirname(folder)` در make_zip، chmod فقط روی session_dir، phone اختیاری در get_creds (طراحی NB-12). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۵ (چرخهٔ ۳۸ — شانزدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `5179ce64`؛ blob `dffbaf3a`). بازخوانی Throttle/tg_call/NB-28، crypto بکاپ NB-12 کامل، download/NB-06 و سرآغاز scrape. کاندیدهای ردشده: fallback مرئی _ask_pwd_hidden (عمدی NB-12)، except گشاد count_msgs (طراحی)، break پس از floods>=6. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۴ (چرخهٔ ۳۷ — پانزدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `aa8f8596`؛ blob `dffbaf3a`). بازخوانی download/NB-06، _check_token/WB-11، export_list/sanitize، chmod سشن/بکاپ، لانچر/app_token. کاندیدهای ردشده: چاپ «?key=» در کنسول لانچر (طراحی TUN)، short_err در ln_no_app_token، `size // MB` با size=0. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۳ (شامگاهی — چرخهٔ ۳۶ چهاردهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `fd065b21`؛ blob `dffbaf3a`). بازخوانی تقریباً کامل فایل (download/scrape/Throttle/crypto/login/لانچر/ماشین لاگین/APIها/gate/CLI). کاندیدهای ردشده: شمارش eq=۱۳۴ (اثر دو تعریف)، `size // MB` نمایشی، finallyِ download پس از os.replace، `old` بیرون از LOCK، hoisting fmtSize/loadZips، escapeHtml در attributeها. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۱ (شامگاهی — چرخهٔ ۳۵ سیزدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `fc7e3da8`؛ blob `dffbaf3a`). کل فایل خط‌به‌خط خوانده شد. کاندیدهای ردشده: `size // MB` با size=0، pct با گارد NB-08، finallyِ download پس از os.replace، `old` بیرون از LOCK، api_logout/api_id، escapeHtml در attributes، hoisting fmtSize/loadZips، state.json-پیش-از-بافر (NB-38). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۲-۰۱ (چرخهٔ ۳۴ — دوازدهمین چرخهٔ متوالی + فشرده‌سازی دوم): بدون باگ جدید (HEAD `b5a35a91`؛ blob `dffbaf3a`). بازخوانی download/NB-06، scrape/resume/NB-38، api_login_start (NB-12/30/31)، code/resend/2fa (NB-46، WB-07)، _check_token/_access_gate؛ رکوردهای ۱۱-۱۴ و قدیمی‌تر یک‌خطی شدند (۵۸,۰۸۴ → ~۳۷KB). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۳۰ (چرخهٔ ۳۳ — یازدهمین چرخهٔ متوالی): بدون باگ جدید (HEAD `92ed45a5`؛ blob `dffbaf3a`). بازخوانی خط‌به‌خط کامل + سکشن‌های حساس (crypto NB-12، secrets/NB-15، download، scrape، settings، رشته‌های وب، gate، selftestها). کاندیدهای ردشده: resume بدون پیام جدید → بدون زیپ (درست)، فیلتر .part/.tmp در make_zip (NB-07). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۲۸ (چرخهٔ ۳۲ — دهمین چرخهٔ متوالی + فشرده‌سازی bug.md): بدون باگ جدید (HEAD `601cbb4e`؛ blob `dffbaf3a`). کل فایل خط‌به‌خط خوانده شد. کاندیدهای ردشده: ناسازگاری ظاهری eq=۱۳۴ (دو def eq)، resolve با PeerChannel خام، cdTimer/race دو countdown، tuple از before_request. تیک‌های NB-23…NB-52 به بایگانی یک‌خطی فشرده شد (۱۰۴,۵۲۸ → ~۵۳KB). جزئیات کامل در تاریخچهٔ git.
- **موردی باز نیست** — همه‌ی یافته‌های ثبت‌شده (NB-23…NB-52) بسته شده‌اند.
- چرخهٔ ۲۰۲۶-۱۱-۲۷: بدون باگ جدید (HEAD `c306de03`؛ blob `dffbaf3a`) — نهمین چرخهٔ متوالی؛ کل فایل خط‌به‌خط. کاندیدهای ردشده: کف milestone ۲۵٪، «؟» برای total=None (NB-17)، race /api/progress روی _drain_msgs، GETهای بی‌حساس بدون token (WB-09)، بازنویسی web.log (NB-18). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۲۶: بدون یافتهٔ جدید قابل‌اثبات (HEAD `9318e032`؛ blob `dffbaf3a`)؛ فیکس‌های NB-47/48/49 وارسی شدند. کاندیدهای ردشده: نوشتن phase بیرون از LOCK (اتمیک)، رخداد _job_done پس از پاک‌سازی (پنجرهٔ باریک)، رشد buf تونل، norm_phone روی «+0». جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۲۵ (شامگاهی): بدون باگ جدید (HEAD `15d64dfe`)؛ وارسی خط‌به‌خط NB-47/48/49 در کد و فرانت + هم‌گامی‌ها + اسکن‌های تمیز. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۲۵ (صبح): NB-50 (فقط ثبت)، NB-51 (همگام‌سازی docstring/COLAB.md؛ 47e73a08 و 1491acc9)، NB-52 (بازیابی tail بریدهٔ bug.md)؛ کشف فرایندی: مقایسهٔ fetch-back با لوکالِ بریده، بریدگی را مخفی می‌کرد. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۲۳: سه یافتهٔ NB-47/NB-48 (مسیر بکاپ وبِ _finish_login) و NB-49 (سه دکمهٔ GET به endpointهای POST-ONLY) (HEAD `8b740144`). ⚠️ حادثهٔ فرایندی: پوش میانی 06bc92f فایل را بریده نوشت؛ در کامیت بعدی 0e961cb ترمیم شد. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۲۰: بدون یافتهٔ جدید (HEAD `bb9b901c`؛ blob `09fb3d01`)؛ پوشش نیمهٔ دوم فایل (خط ۳۲۰۱ به بعد) — با چرخهٔ ۱۱-۱۹ کل فایل پوشش کامل دارد؛ فیکس‌های NB-39/22/WB-05/WB-13 وارسی شدند. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۱۹: بدون یافتهٔ جدید (HEAD `fd3375f7`؛ blob `09fb3d01`)؛ کل فایل خط‌به‌خط؛ فیکس‌های NB-45/46 وارسی شدند. کاندید ردشده: orphaned client در مسیر خطای میانی api_login_start (make_client سازندهٔ حافظه‌ای است؛ مسیر غیرواقعی). جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۱۷: بدون یافتهٔ جدید (HEAD `3ad5f095`؛ blob `09fb3d01`)؛ کل فایل خط‌به‌خط. کاندیدهای ردشده: GET/POST /api/settings بدون _require_ready، بلعیدن متن kind=Other، رشد buf تونل، translate ارقام روی api_hash. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۱۶ (جلسهٔ دوم): بدون یافتهٔ جدید (HEAD `f9bc1de1`؛ blob `09fb3d01`)؛ فیکس‌های NB-45/46 وارسی شدند. کاندیدهای ردشده: بازگشت True از colab_launch بدون سکرت (vacuous)، بلعیدن Stopped در resolve (unreachable)، count_msgs، تعویق سیکل poll در ریست lastSeq (خودترمیم)، ناهم‌اندازه‌ی پاک‌سازی _ui_end. جزئیات کامل در تاریخچهٔ git.
- چرخهٔ ۲۰۲۶-۱۱-۱۶: دو یافته — NB-45 و NB-46 (بسته، هر دو در کامیت 50e2643؛ preview هم‌گام شد) (HEAD `987c7245`؛ blob `43a88676`). جزئیات کامل در تاریخچهٔ git.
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

