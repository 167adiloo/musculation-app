# Musculation App — ملفات البناء لـ iPhone (IPA)

هاد المجلد فيه كلشي جاهز باش تبني تطبيق المسكيلاسيون بصيغة IPA.

## شنو فيه؟
- `www/index.html` — نسخة التطبيق الستاتيكية (البرامج، التمارين، السجل، التقدم)
- `capacitor.config.json` — اسم التطبيق: Musculation — Bundle ID: `com.adel.musculation`
- `package.json` — Capacitor 7
- `codemagic.yaml` — إعداد بناء سحابي بلا ماك

## ملاحظات مهمة
- هاد النسخة ستاتيكية: التسجيلات كتبقى غير ملي الصفحة محلولة، وما كتتحفظش من بعد. النسخة الأصلية اللي كتحفظ هي `musculation-app` فـ Muse.
- ملف IPA ما كيتولدش هنا — خاصو Xcode على ماك، ولا خدمة سحابية.
- خاصك حساب Apple Developer بـ 99 دولار فالعام، وشهادة توقيع، باش يتثبت التطبيق فالآيفون.

## الطريقة السحابية (بلا ماك) — Codemagic
1. رفع هاد المجلد كامل لـ GitHub.
2. دخل لـ codemagic.io، زيد المشروع، وختار workflow `ios-ipa`.
3. زيد التوقيع ديالك: App Store Connect API key + شهادة iOS distribution.
4. شغّل البناء، وملف `.ipa` غادي يبان فـ Artifacts.

## الطريقة على ماك
1. `npm install`
2. `npx cap add ios`
3. `npx cap sync ios`
4. حل `ios/App/App.xcworkspace` فـ Xcode، دير Signing بحساب المطور، ودير Archive.
