<div dir="rtl">

# عبيدة

مطوّر ويب في مصر، أعمل بـ PHP وLaravel وNode.js. أبني التطبيق كاملاً: قاعدة البيانات، والـ API، والواجهة التي يستخدمها الناس.

</div>

**Web developer based in Egypt, working with PHP, Laravel and Node.js. I build the whole thing: data model, API, and the interface on top.**

---

<div dir="rtl">

## أعمالي

### [دفتر — Daftar ERP](https://github.com/shekoom484-bit/daftar-erp)

تطبيق ERP صغير لشركة توزيع، مبني بـ Laravel وBlade. عملاء وأصناف وفواتير ببنود، ودفتر مخزون يتفاعل مع الفواتير: إصدار الفاتورة يخصم المخزون ويكتب حركة مرتبطة بها، وإلغاؤها يُرجع الكميات، وتقرير يطابق الرصيد المحفوظ مع مجموع الحركات. صلاحيات مدير ومحاسب ومشاهد، و١٤ اختباراً ناجحاً.

`Laravel` · `PHP` · `Blade` · `SQLite` · `PHPUnit`

### [Jobtrack](https://github.com/shekoom484-bit/jobtrack-api)

واجهة برمجية REST لمتابعة طلبات التقديم على الوظائف، بـ Express 5 وSQLite، مع تحقق من الحقول وأخطاء JSON متسقة وإحصاءات، وواجهة صغيرة تستهلكها. ثمانية اختبارات بـ `node:test`.

`Node.js` · `Express` · `SQLite` · `JavaScript`

### [دار البُنّ — Dar El-Bunn](https://github.com/shekoom484-bit/dar-elbunn) · [عرض مباشر](https://shekoom484-bit.github.io/dar-elbunn/)

صفحة هبوط ثنائية اللغة لمحمصة قهوة، عربية أولاً مع تبديل كامل إلى الإنجليزية واتجاه LTR. HTML وCSS وJavaScript فقط، بدون أي إطار عمل أو خطوة بناء.

`HTML` · `CSS` · `JavaScript` · `GitHub Pages`

### [نبض — Nabd](https://github.com/shekoom484-bit/nabd-chat)

صندوق دعم لحظي بـ Socket.IO: غرف لكل محادثة، ورقم تسلسلي لكل رسالة، وack للإرسال، وإعادة تشغيل كل اللي فات بعد انقطاع الاتصال، ومؤشر كتابة، واستلام ذري للمحادثة بين موظفين، وصلاحيات لكل محادثة. تسعة اختبارات على سيرفر حقيقي.

`Node.js` · `Express` · `Socket.IO` · `SQLite` · `WebSocket`

### [تسليم — Tasleem](https://github.com/shekoom484-bit/tasleem-webhooks)

خدمة إرسال webhooks بطابور دائم: استحواذ ذري على الصفوف، ترتيب لكل وجهة، إعادة محاولة بـ backoff مضاعف مع jitter، طابور أموات وإعادة محاولة منه، وتوقيع HMAC لكل طلب. عشرة اختبارات بمستقبل HTTP حقيقي.

`Node.js` · `Express` · `SQLite` · `Queues` · `HMAC`

### [قصر — Qasr](https://github.com/shekoom484-bit/qasr-links)

خدمة روابط قصيرة مع تحليلات: تحويل 302 مع `no-store` حتى تُحسب كل نقرة، وكاش LRU مع إبطال، وفصل زيارات البوتات عن البشر، وحد معدل، وفحص حياة وجهوزية. صورة Docker متعددة المراحل تعمل بمستخدم غير جذر، وثمانية اختبارات.

`Node.js` · `Express` · `Docker` · `SQLite` · `OpenAPI`

### [ميقات — Miqat](https://github.com/shekoom484-bit/miqat) · [عرض مباشر](https://shekoom484-bit.github.io/miqat/)

مواقيت الصلاة والتاريخ الهجري، بـ TypeScript وReact على واجهة برمجية عامة حقيقية. عميل مكتوب بأنواع مع فحص الردود بـ Zod، وإعادة محاولة واحدة، والصلاة القادمة محسوبة بتوقيت المدينة لا بتوقيت الزائر. ستة عشر اختباراً، ومنشور على GitHub Pages.

`TypeScript` · `React` · `Vite` · `Zod` · `GitHub Pages`

### [رمز QR لفاتورة ZATCA — zatca-qr](https://github.com/shekoom484-bit/zatca-qr) · [عرض مباشر](https://shekoom484-bit.github.io/zatca-qr/)

مكتبة TypeScript وأداة في المتصفح لرمز QR اللي بتطلبه هيئة الزكاة والضريبة (فاتورة) على الفاتورة الإلكترونية: خمسة حقول بصيغة TLV ثم Base64. بتحسب الطول بالبايتات مش بالحروف — وده اللي بيكسر أسماء البائعين بالعربي — وبتطابق مثال ZATCA الرسمي بايت ببايت، وبتتحقق من الرقم الضريبي والوقت والمبالغ، وبتقرأ رمز فاتورة موجود. ١٥ اختباراً.

`TypeScript` · `ZATCA` · `QR` · `TLV` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i @shehab3456/zatca-qr</code>

### [تفقيط — tafqeet](https://github.com/shekoom484-bit/tafqeet) · [عرض مباشر](https://shekoom484-bit.github.io/tafqeet/)

تفقيط المبالغ لكلمات عربية صحيحة للفواتير: «فقط ألف ومئتان وخمسون جنيهاً وخمسة وسبعون قرشاً لا غير». القواعد اللي بتتغلط فيها أغلب التطبيقات: المعدود بيتبع آخر جزء من العدد (١١٥ ← ريالاً، ١٠٠ ← ريال)، والمثنى بيتحول قبل المعدود (ألفا ريال)، وجنس الكلمة (هللة واحدة). خمس عملات، بدون أي اعتماديات، ٣١ اختباراً.

`TypeScript` · `Arabic` · `Invoices` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i @shehab3456/tafqeet</code>

### [تنظيف النص العربي — arabic-text-toolkit](https://github.com/shekoom484-bit/arabic-text-toolkit) · [عرض مباشر](https://shekoom484-bit.github.io/arabic-text-toolkit/)

توحيد النص العربي عشان البحث يشتغل: إزالة التشكيل والتطويل، توحيد الهمزات والياء والتاء المربوطة، تحويل الأرقام الهندية والفارسية، slug عربي، وتقطيع وإزالة كلمات الوقف. «الأسئلة» و«اسئله» و«الاسئلة» بيرجعوا مفتاح واحد. بدون أي اعتماديات، ١٧ اختباراً.

`TypeScript` · `Arabic` · `NLP` · `Search` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i arabic-text-toolkit</code>

### [التقويم الهجري — hijri-umalqura](https://github.com/shekoom484-bit/hijri-umalqura) · [عرض مباشر](https://shekoom484-bit.github.io/hijri-umalqura/)

تحويل التاريخ الهجري بتقويم أم القرى في الاتجاهين، بنفس بيانات ICU اللي جوه Node والمتصفحات مش بحساب تقريبي. طول الشهر (٢٩ أو ٣٠) مقروء من بيانات التقويم، وأسماء الشهور العربية كاملة، والأرقام عربية أو لاتينية، والمنطقة الزمنية جزء من التحويل. عشرة اختبارات، ومقارنة بين ICU في Node وICU في Chrome على ١٢٠ تاريخاً بصفر اختلاف.

`TypeScript` · `Umm al-Qura` · `ICU` · `Dates` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i hijri-umalqura</code>

### [هوية وإقامة — saudi-id](https://github.com/shekoom484-bit/saudi-id) · [عرض مباشر](https://shekoom484-bit.github.io/saudi-id/)

التحقق من رقم الهوية الوطنية والإقامة السعودية: الطول، والبداية (١ مواطن، ٢ مقيم)، وخانة التحقق بـLuhn mod 10، والنوع، وتاريخ الميلاد الهجري اللي جوه الرقم. أسباب رفض عربية واضحة بدل `false` صامت، وبيتقبل الأرقام العربية الهندية. سبعة اختبارات، ومقارنة مع مكتبة مستقلة على ٥٠٠ رقم بصفر اختلاف.

`TypeScript` · `Saudi Arabia` · `Validation` · `Luhn` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i saudi-id</code>

### [الرقم القومي المصري — egypt-national-id](https://github.com/shekoom484-bit/egypt-national-id) · [عرض مباشر](https://shekoom484-bit.github.io/egypt-national-id/)

قراءة الرقم القومي المصري (١٤ رقماً) وتحقّقه: تاريخ الميلاد والعمر والنوع ومحافظة الميلاد من كودها، بأسباب رفض عربية لكل حقل. بيتحقق إن التاريخ موجود فعلاً ومش في المستقبل وإن كود المحافظة معروف. خانة التحقق بتتعرض من غير ما تتحكم في الحكم، لأن مفيش خوارزمية رسمية منشورة والتطبيقات المجتمعية بتتناقض — والحد ده مكتوب في المكتبة مش مخفي. ١٣ اختباراً، ومقارنة مع مكتبة مستقلة على ٢٠٠٠ رقم بصفر اختلاف.

`TypeScript` · `Egypt` · `Validation` · `Arabic` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i egypt-national-id</code>

### [آيبان سعودي — saudi-iban](https://github.com/shekoom484-bit/saudi-iban) · [عرض مباشر](https://shekoom484-bit.github.io/saudi-iban/)

التحقق من الآيبان السعودي (٢٤ خانة) بحساب mod-97 المعياري، وتفكيك أرقام التحقق ورمز البنك ورقم الحساب، وبناء آيبان من رقم الحساب، وتقنيع الآيبان للعرض. بيكشف أي رقم مقلوب أو تبديل بين رقمين. عشرة اختبارات، ومقارنة مع مكتبة آيبان مستقلة على ٥٠٠ آيبان بصفر اختلاف.

`TypeScript` · `IBAN` · `mod-97` · `Banking` · `Node.js` · `GitHub Pages`

<code dir="ltr">npm i saudi-iban</code>

## الأدوات

`PHP` · `Laravel` · `TypeScript` · `Node.js` · `MySQL` · `SQLite` · `Node.js` · `Express` · `TypeScript` · `React` · `Socket.IO` · `Docker` · `GitHub Actions` · `JavaScript` · `HTML` · `CSS` · `Git` · `REST APIs` · `PHPUnit`

أعمل على فرص تطوير ويب في مصر والخليج.

</div>
