# DALOS | نظام التعليم العميق والتعلم التكيفي الشامل

<a href="https://cernovale-studio-review.workspace-390700.chatgpt.site/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/cernovale-reverse.svg">
    <img src="docs/brand/cernovale-primary.svg" width="185" alt="Cernovale">
  </picture>
</a>

الموقع الرسمي لشركة [Cernovale](https://cernovale-studio-review.workspace-390700.chatgpt.site/).

[English](README.md) · [الأساس العلمي](docs/research.md) · [البنية](docs/architecture.md)

مشروع تجريبي v0.1.0 ضمن مشاريع Cernovale، يحوّل سياق التعليم إلى بروتوكول مستقل عن مزود النموذج، ومحرك محلي لتتبع التعلم. لا يدّعي أنه نموذج AI مدرّب أو نظام ثبتت فاعليته تجريبياً.

## معاينة سطر الأوامر

![مخرجات DALOS الفعلية قبل تقييم اصطناعي وبعده، وانتقال المفهوم التالي من values إلى control، ونجاح التقييم والاختبارات الـ42.](docs/dalos-cli-evidence.png)

تعرض الصورة مخرجات حقيقية من المنهج التجريبي المرفق باستخدام Python 3.12.16، وليست واجهة متخيلة أو إثباتا لتحسن نتائج التعلم. [أوامر إعادة التجربة](README.md#cli-preview).

## الاستخدام
- انسخ [السياق العربي](dalos/prompts/ar.md) إلى حقل تعليمات المساعد، أو استخدمه كرسالة عادية. يطلب النظام المجال والهدف والمستوى ثم يقترح خريطة تعلم وتشخيصاً.
- لاستخدام محرك الحالة، تحتاج Python 3.10 أو أحدث. لا تحتاج مفتاح API أو حزم تشغيل خارجية.

```bash
python -m dalos init examples/python-foundations.json --goal "إتقان أساسيات بايثون" --level beginner
python -m dalos status
python -m dalos prompt
```

انسخ الـPrompt الناتج إلى المساعد، وأجب عن نقطة التفتيش. سجل التقييم بعد تأكيد الدرجات ودليلها من الإنسان:

```bash
python -m dalos assess values --accuracy 2 --reasoning 2 --transfer 1 --evidence "فسرت خطأ النوع في مثال جديد"
python -m dalos status
python -m dalos pace fast
```

النجاح يتطلب 5/6 دون صفر. المراجعات المتباعدة وفق جدول تصميمي 1، 3، 7، 14، 30 يوماً. فشل مراجعة مفهوم يسقط حالة إتقان التبعيات بصورة تحفظية، مع الاحتفاظ بمحاولات التقييم. لا يقيّم المحرك الإجابات الحرة تلقائياً ولا يتصل بالإنترنت. يحفظ الملف محلياً في `.dalos/session.json`؛ لا تضع بيانات شخصية في الأدلة. راجع README الإنجليزية للتشغيل والاختبار والوصول إلى المستودع.

عند إعادة توجيه مخرجات أوامر الجلسة الناجحة إلى ملف أو أنبوب، يستخدم سطر الأوامر ترميز UTF-8 للنص العربي وJSON بغض النظر عن ترميز stdout المهيأ في Python. تُعرض بايتات المسار غير القابلة للتمثيل في Unicode على أنظمة POSIX بتسلسل مهروب في رسالة الإنشاء المعاد توجيهها. تبقى الطرفية التفاعلية ومسارات النص المضمنة ومخرجات المساعدة والأخطاء على سلوكها المعتاد.
