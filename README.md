<div dir="rtl" align="center">

# تعريب Inscryption — إنكريبتشن

تعريب عربي لِـ Inscryption (نسخة Steam): الحوارات والقوائم والبطاقات والرسائل بالعربية، مع خط عربي مرفق يصل الحروف ببعضها.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Inscryption-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.2**](https://github.com/yumorgan34-netizen/Inscryption-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Inscryption-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Inscryption-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

لعبة بطاقات فيها قصة غامضة تظهر على شكل لعبة داخل لعبة. التعريب يعرّب الحوارات والقوائم والبطاقات والرسائل، ومعه خط عربي مرفق يصل الحروف ببعضها.

| | |
|---|---|
| **اللعبة** | Inscryption — إنكريبتشن |
| **المعرّف على Steam** | [1092790](https://store.steampowered.com/app/1092790) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.2 — 2026-12-24 |
| **حجم الحزمة** | 39.3 م.ب |
| **صيغة التوزيع** | حزمة ZIP — ملفات ترجمة فقط |

## ما الذي يشمله

- الحوارات والرسائل.
- القوائم والإعدادات.
- البطاقات وأوصافها.
- خط عربي (Amiri) مرفق مع التعريب.

## قبل التثبيت

- نسخة أصلية من **Inscryption** على Steam (رقم اللعبة 1092790) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- لا تحتاج Python ولا أي برنامج إضافي، ولا اتصال بالإنترنت.

## التثبيت التلقائي

1. أغلق اللعبة تمامًا من Steam.
2. فك ضغط الحزمة وشغّل `InscryptionArabicPatch.exe`.
3. إن لم يجد مجلد اللعبة تلقائيًا فاختره: المجلد الذي فيه `Inscryption.exe` (غالبًا `...\steamapps\common\Inscryption`).
4. اضغط **تثبيت التعريب**، ثم اضغط **تشغيل اللعبة**.
5. في اللعبة: الإعدادات ← اللغة ← **العربية**.

## التثبيت اليدوي

التفاصيل خطوة بخطوة في `INSTALL_MANUAL_AR.txt` داخل الحزمة. باختصار: انسخ محتويات مجلد `payload` مع `manual_patch.ps1`، ثم شغّل السكربت.

## الإزالة والاستعادة

- افتح البرنامج واضغط **أزل التعريب**؛ يعود ملف النصوص الأصلي ويُحذف الملحق.
- للإزالة اليدوية: اتبع الخطوات في `INSTALL_MANUAL_AR.txt`.
- بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> ملفات الحفظ لا تُلمس أبدًا.

## بعد تحديث اللعبة من Steam

شغّل البرنامج واضغط **تثبيت التعريب** مرة أخرى. إن تغيّر ملف نصوص اللعبة فالبرنامج ينبّهك بدل أن يفسد الملف؛ عندها تحقّق من ملفات اللعبة من Steam وانتظر تحديث التعريب.

## تحذير برامج الحماية

البرنامج لا يتصل بالإنترنت، ولا يحتاج صلاحيات مدير، ولا يكتب في سجل النظام. بعض برامج الحماية تعترض برامج ضغط Python. لا تعطّل الحماية: اختر «مزيد من المعلومات ← التشغيل على أي حال»، أو استثنِ مجلد البرنامج، أو افحص الملف في VirusTotal، أو قارن البصمة في `SHA256SUMS.txt`.

## حدود التعريب

- اللغة «Türkçe» في اللعبة صارت «العربية». بقية اللغات كما هي.
- بعض النصوص القصيرة جدًا وبعض صور اللعبة تبقى إنجليزية؛ النص المطبوع في صورة لا يمكن ترجمته.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.2 — 2026-12-24

- إصلاح خط ولغة القوائم العربية.
- ضبط أحجام النصوص واتجاهها.
- إصلاح عرض الحوارات المتقطعة حرفًا بحرف.

### v1.1 — 2026-12-22

- إصلاح تكرار تشكيل الحروف في حوارات البطاقات.
- تحسين حجم خط البطاقات ليبقى مقروءًا.
- استبدال الخط العربي بخط Amiri.

### v1.0

- الإصدار الأول: الحوارات والقوائم والبطاقات والرسائل بالعربية، بتثبيت تلقائي ويدوي.

## الاعتمادات والحقوق

- **اللعبة:** Inscryption — تطوير Daniel Mullins Games · نشر Devolver Digital.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Inscryption (Steam): dialogue, menus, cards and messages in Arabic, with a bundled Arabic font that connects the letters.

Install: close the game, run `InscryptionArabicPatch.exe`, press **تثبيت التعريب** (install), then open Settings → Language → العربية. Manual steps are in `INSTALL_MANUAL_AR.txt`. Remove with the same tool. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Inscryption-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
