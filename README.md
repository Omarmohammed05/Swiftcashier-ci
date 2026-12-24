# بناء Swift Cashier للماك والويندوز (GitHub Actions)

نفس طريقة SwiftPOS/PharmaDesk: الكود في ريبو **خاص**، والبناء بيشتغل من ريبو **CI** منفصل
بيسحب الكود بتوكن للقراءة فقط، عشان الكود ما يبقاش عام.

## الملفات
- `build.yml` → يتحط في `.github/workflows/build.yml` جوه ريبو `swiftcashier-ci`.
- بيطلع: `SwiftCashier-macOS.dmg` (+ zip) و`SwiftCashier-Windows.zip`.
- الاختبارات (`flutter test`) بتشتغل قبل البناء؛ لو فشلت، البناء بيقف.

## اللي محتاجه منك (مرة واحدة)
1. ريبو خاص اسمه `swiftcashier` (الكود).
2. ريبو (ينفع خاص) اسمه `swiftcashier-ci` — فيه ملف واحد بس: `.github/workflows/build.yml`.
3. توكن GitHub (Fine-grained) اسمه مثلًا `swiftcashier-ci`:
   - Repository access: `swiftcashier` + `swiftcashier-ci`.
   - صلاحيات: `Contents: Read and write` على الريبوهين، و`Actions: Read and write` على `swiftcashier-ci`.
4. في ريبو `swiftcashier-ci` → Settings → Secrets and variables → Actions → New secret:
   - الاسم: `SOURCE_TOKEN` — القيمة: التوكن.
5. تبعتهولي (أو تحطه إنت) — وبعدها أنا برفع الكود وأشغّل البناء وأبعتلك لينكات الملفات.

## ملاحظات
- نسخة الماك غير موقّعة من Apple، فأول مرة المستخدم بيعمل:
  `xattr -cr /Applications/Swift\ Cashier.app`
- نسخة الماك بتتبني على معالج Apple Silicon (arm64). لو عايز نسخة Intel كمان، بتتضاف كخطوة تانية.
- نسخة الويندوز بتطلع zip فيه exe + ملفات التشغيل.
