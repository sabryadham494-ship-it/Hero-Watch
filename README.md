# Hero Watch 7.0

**Investigate signs of cryptocurrency mining on Windows**  
فحص مؤشرات تعدين العملات الرقمية على ويندوز

[Download for Windows x64 · تحميل البرنامج](https://github.com/sabryadham494-ship-it/Hero-Watch/releases/latest/download/HeroWatch.exe)   ·   [Release notes · الإصدار](https://github.com/sabryadham494-ship-it/Hero-Watch/releases/tag/v7.0.0)   ·   [English](#english)   ·   [العربية](#العربية)

![Hero Watch interface with illustrative data](Hero-Watch.png)

*Interface preview with sample data · معاينة الواجهة ببيانات تجريبية*

## English

Download **HeroWatch.exe** from Releases and run it on Windows x64. The .NET 10 runtime is bundled. For wider process access or to manage startup entries, tasks and services, choose **Run as administrator** and repeat the scan or selection in the new window. Unsaved results are cleared.

Start with **Scan processes** when a PC is unusually busy. Open **Startup** to check how a suspicious program might return after a reboot.

1. Use **Choose files** to inspect a download or Office document. **Full system scan** covers ready drives.
2. Select a result and read **Evidence**. Check the path, command line and publisher before changing anything.
3. Use **Quarantine** for a file you have confirmed is unwanted. Review **Entry backups** when restoring removed startup entries, services or scheduled tasks.

The scanner uses offline YARA-X rules and Office macro analysis. A match is a lead to investigate. Legitimate software can match a rule, and inaccessible files or protected processes can limit coverage. A clean scan cannot rule out an infection.

Third-party notices are included with the embedded runtime.

## العربية

نزّل **HeroWatch.exe** من صفحة الإصدارات وشغّله على ويندوز 64 بت. البرنامج فيه بيئة تشغيل ‎.NET 10 ومش محتاج تثبيتها. لو محتاج تفحص عمليات محمية أو تعدّل عناصر بدء التشغيل والمهام والخدمات، اضغط **Run as administrator**. احفظ أي نتائج محتاجها قبل إعادة التشغيل، وبعدها كرّر الفحص أو الاختيار.

لو لاحظت استهلاكًا مرتفعًا للمعالج، ابدأ بفحص العمليات عبر **Scan processes**. افتح **Startup** لمعرفة ما قد يُعيد تشغيل البرنامج بعد إعادة تشغيل الجهاز.

1. اختر **Choose files** لفحص ملف أو مستند أوفيس، أو **Full system scan** لفحص وحدات التخزين الجاهزة.
2. اضغط على النتيجة واقرأ **Evidence**. راجع مسار الملف وأمر التشغيل والناشر قبل اتخاذ أي إجراء.
3. استخدم **Quarantine** لعزل ملف تأكدت من خطورته. افتح **Entry backups** لمراجعة النسخ الاحتياطية لعناصر بدء التشغيل والخدمات والمهام المجدولة المحذوفة.

تعمل الأداة بقواعد YARA-X محلية وتحلل وحدات الماكرو في أوفيس. قد تطابق البرامج السليمة بعض القواعد، وقد يتعذر فحص ملفات أو عمليات محمية. راجع الأدلة قبل الحذف.

## Verify the download · التحقق من الملف

This build is unsigned. The checksum checks that the file matches this release. It does not verify publisher identity. Windows may prompt before opening the file. The app can unpack runtime components to your temporary folder.
 
النسخة دي غير موقّعة رقميًا. بصمة الملف بتساعدك تتأكد إن النسخة اللي نزّلتها مطابقة للإصدار، لكنها ما بتثبتش هوية الناشر. البرنامج ممكن يفك مكونات تشغيل في مجلد الملفات المؤقتة.

~~~powershell
Get-FileHash .\HeroWatch.exe -Algorithm SHA256
~~~

~~~text
d027e18d8a09487d620cea648d4ad8c44804ad30a49ac256e99645094a466566
~~~
