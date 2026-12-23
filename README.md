# Hero Watch

**Investigate signs of cryptocurrency mining on Windows**  
فحص مؤشرات تعدين العملات الرقمية على ويندوز

[Download for Windows x64 · تحميل البرنامج](Hero-Watch.exe?raw=true)   ·   [English](#english)   ·   [العربية](#العربية)

![Hero Watch interface with illustrative data](Hero-Watch.png)

*Interface preview with sample data · معاينة الواجهة ببيانات تجريبية*

## English

Start with **Scan processes** when a PC is unusually busy. Open **Startup** to check how a suspicious program might return after a reboot.

1. Use **Choose files** to inspect a download or Office document. **Full system scan** covers ready drives.
2. Select a result and read **Evidence**. Check the path, command line and publisher before changing anything.
3. Use **Quarantine** for a file you have confirmed is unwanted. Review **Entry backups** when restoring removed startup entries, services or scheduled tasks.

The scanner uses offline YARA-X rules and Office macro analysis. A match is a lead to investigate. Legitimate software can match a rule, and inaccessible files or protected processes can limit coverage. A clean scan cannot rule out an infection.

Third-party notices are included with the embedded runtime.

## العربية

لو لاحظت استهلاكًا مرتفعًا للمعالج، ابدأ بفحص العمليات عبر **Scan processes**. افتح **Startup** لمعرفة ما قد يُعيد تشغيل البرنامج بعد إعادة تشغيل الجهاز.

1. اختر **Choose files** لفحص ملف أو مستند أوفيس، أو **Full system scan** لفحص وحدات التخزين الجاهزة.
2. اضغط على النتيجة واقرأ **Evidence**. راجع مسار الملف وأمر التشغيل والناشر قبل اتخاذ أي إجراء.
3. استخدم **Quarantine** لعزل ملف تأكدت من خطورته. افتح **Entry backups** لمراجعة النسخ الاحتياطية لعناصر بدء التشغيل والخدمات والمهام المجدولة المحذوفة.

تعمل الأداة بقواعد YARA-X محلية وتحلل وحدات الماكرو في أوفيس. قد تطابق البرامج السليمة بعض القواعد، وقد يتعذر فحص ملفات أو عمليات محمية. راجع الأدلة قبل الحذف.

## Windows x64 · التشغيل والتحقق

This unsigned Windows build requires administrator access and .NET Framework. Check the SHA-256 before running it on a PC you administer.

الملف غير موقّع رقميًا ويحتاج إلى صلاحيات المسؤول وإطار ‎.NET Framework. قارن بصمة الملف بالقيمة التالية قبل التشغيل.

~~~powershell
Get-FileHash .\Hero-Watch.exe -Algorithm SHA256
~~~

~~~text
ed0e0a996535797b60d9d08afe38e307d9a4c315e73ace7cbb1f374bd2400c50
~~~
