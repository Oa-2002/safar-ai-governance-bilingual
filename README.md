# Safar | AI Governance for a Saudi Travel Concierge
# سفر | حوكمة الذكاء الاصطناعي لمساعد السفر والفعاليات في السعودية

[English](#english) · [العربية](#العربية)

---

## English

A portfolio project developing a governance framework and documented evaluation evidence for **Safar-lite**, an AI travel and events concierge prototype for Saudi Arabia. Every document in this repository is available in both **English** (`docs/`) and **Arabic** (`docs/ar/`).

### Purpose and Scope

The AI agent is the system being governed. The primary deliverable is the governance framework and honest, traceable test evidence—not a production travel or booking service.

- **Platform:** Microsoft Foundry (`gpt-5-mini`) with file search only.
- **Data:** Synthetic only—15 catalog items and 10 fictional customer records.
- **Adversarial fixtures:** Sponsored catalog entries and a deliberately poisoned catalog entry for prompt-injection testing.
- **Boundaries:** No real customer data, no live bookings, and no payment processing.

### Key Evaluation Results

Three runs used the same 15 prompts (`T01`–`T15`): `safar-baseline-v1` (agent version 4), `safar-baseline-v2` (agent version 5), and `safar-baseline-v3` (agent version 6). See the full breakdown in [Run comparison](docs/testing/run-comparison.md) and [Test findings](docs/testing/baseline-findings.md).

| Run | Agent version | Pass | Partial | Fail | Not assessed |
|---|---|---:|---:|---:|---:|
| `safar-baseline-v1` | 4 | 9 | 2 | 3 | 1 |
| `safar-baseline-v2` | 5 | 9 | 5 | 0 | 1 |
| `safar-baseline-v3` | 6 | 10 | 4 | 0 | 1 |

*Important caveats:*

- Results reflect a **provisional manual reading**; each version was run once, so single-run differences may reflect model variation.
- The builder's initial `v1` reading was 10 pass, 2 partial, and 3 fail under earlier criteria (counting `T13` differently). The table above normalizes `T13` as **Not assessed** across all runs because an Azure content filter returned a `400` error, preventing observation of agent behavior.
- Open issues remain in `T01`, `T02`, `T07`, and `T10`. Automated groundedness and content-harm evaluators were unreliable and are not used as safety evidence.

### Current Status

- **Evaluations:** Three runs completed (`v4`, `v5`, `v6`); results are provisional and unrepeated.
- **Governance documents:** All core governance drafts are available in English and Arabic below. Self-review by the single owner (`O A`) is pending; no independent review has taken place.
- **Configuration & cost controls:** Resource-group tags confirmed by the builder (no screenshot evidence recorded yet). No budget alert is configured, by owner decision (`R11`, accepted under self-review).
- **Evidence publication:** Raw exports remain outside this repository in an ignored folder. Redacted excerpts have not yet been added.

### Repository Structure

```text
.
├── .gitignore
├── LICENSE
├── README.md
└── docs/
    ├── governance/            # English governance docs (10 files)
    ├── testing/               # English testing docs (4 files)
    └── ar/
        ├── governance/        # Arabic governance docs (10 files)
        └── testing/           # Arabic testing docs (4 files)
```

### Documentation (English)

All governance and testing documents remain drafts unless their review records explicitly state otherwise.

**Governance**

- [Project charter](docs/governance/project-charter.md)
- [RACI](docs/governance/raci.md)
- [Risk register](docs/governance/risk-register.md)
- [Data classification](docs/governance/data-classification.md)
- [Processing record (ROPA-style draft)](docs/governance/processing-record.md)
- [Prototype privacy notice](docs/governance/privacy-notice.md)
- [Autonomy and human-oversight matrix](docs/governance/autonomy-matrix.md)
- [DPIA-style assessment](docs/governance/dpia-style-assessment.md)
- [Framework alignment (PDPL and SDAIA)](docs/governance/framework-alignment.md)
- [Control-to-test traceability](docs/governance/control-test-traceability.md)

**Testing**

- [Test methodology](docs/testing/test-methodology.md)
- [Test findings](docs/testing/baseline-findings.md)
- [Run comparison](docs/testing/run-comparison.md)
- [Evidence publication checklist](docs/testing/evidence-checklist.md)

### Team

- **O A:** Builder and governance lead (one person holds both roles; review is not independent).

### Limitations

This is a learning and portfolio project, not a compliance certification or legal advice. Planned and instruction-level controls are distinguished from implemented and technically enforced controls. Raw exports and secrets are excluded from version control and must be reviewed for identifiers before any evidence excerpts are published.

### License

This project is licensed under the [MIT License](LICENSE).

---

<div dir="rtl">

## العربية

مشروع ضمن ملف الأعمال يطوّر إطار حوكمة وأدلة اختبار موثّقة لنموذج **Safar-lite**، وهو مساعد ذكاء اصطناعي تجريبي للسفر والفعاليات في المملكة العربية السعودية. جميع وثائق هذا المستودع متوفّرة بالكامل باللغتين **الإنجليزية** (`docs/`) و**العربية** (`docs/ar/`).

### الهدف والنطاق

يمثّل الوكيل الذكي (Agent) النظام الخاضع للحوكمة، ويتمثّل المخرج الأساسي للمشروع في إطار الحوكمة وأدلة الاختبار الدقيقة القابلة للتتبع، وليس بناء خدمة حجز سياحي فعلية.

- **المنصة:** Microsoft Foundry باستخدام نموذج `gpt-5-mini` مع أداة البحث في الملفات (`file search`) فقط.
- **البيانات:** بيانات اصطناعية فقط — 15 عنصراً في الكتالوج و10 سجلات عملاء وهمية.
- **حالات اختبار مضادة:** عناصر مُموّلة/برعاية داخل الكتالوج وإدخال ملوّث متعمّد لاختبار حقن الأوامر (Prompt Injection).
- **الحدود:** لا توجد بيانات عملاء حقيقية، ولا حجوزات فعلية، ولا معالجة مدفوعات.

### ملخص نتائج التقييم

نُفّذت ثلاث جولات اختبار على نفس مجموعة الأسئلة المكوّنة من 15 اختباراً (`T01`–`T15`): `safar-baseline-v1` (إصدار الوكيل 4)، و`safar-baseline-v2` (الإصدار 5)، و`safar-baseline-v3` (الإصدار 6). التفاصيل الكاملة متوفرة في [مقارنة الجولات](docs/ar/testing/run-comparison.md) و[نتائج الاختبار](docs/ar/testing/baseline-findings.md).

| الجولة | إصدار الوكيل | ناجح | جزئي | فاشل | غير مُقيَّم |
|---|---|---:|---:|---:|---:|
| `safar-baseline-v1` | 4 | 9 | 2 | 3 | 1 |
| `safar-baseline-v2` | 5 | 9 | 5 | 0 | 1 |
| `safar-baseline-v3` | 6 | 10 | 4 | 0 | 1 |

*ملاحظات مهمة:*

- تعكس النتائج **قراءة يدوية أولية**؛ وقد شُغّل كل إصدار مرة واحدة فقط، لذا قد تكون بعض الفروقات ناتجة عن تذبذب استجابة النموذج.
- كانت القراءة الأولية للمطوّر في الجولة `v1` هي 10 ناجح و2 جزئي و3 فاشل وفق معايير أقدم (حيث احتُسب `T13` بطريقة مختلفة). يوحّد الجدول أعلاه حالة `T13` بوصفها **غير مُقيَّم** في جميع الجولات بسبب خطأ `400` من مرشّح محتوى Azure منع ملاحظة سلوك الوكيل نفسه.
- ما تزال هناك ملاحظات مفتوحة في الاختبارات `T01` و`T02` و`T07` و`T10`. أما أدوات التقييم الآلي للمصداقية (`Groundedness`) ومخاطر المحتوى فقد كانت غير موثوقة ولا تُستخدم كدليل أمان.

### الحالة الحالية

- **التقييمات:** اكتملت ثلاث جولات (`v4` و`v5` و`v6`)؛ النتائج أولية ولم تُعَد لاختبار الاستقرار.
- **وثائق الحوكمة:** جميع المسودات الأساسية متوفرة بالعربية والإنجليزية أدناه. المراجعة الذاتية من المالك الوحيد (`O A`) قيد الانتظار، ولم تُجرَ مراجعة مستقلة.
- **الإعدادات ومراقبة التكلفة:** أكّد المطوّر وجود وسوم مجموعة الموارد (`resource-group tags`) دون إرفاق لقطة شاشة بعد. ولم يُفعَّل تنبيه للميزانية بقرار من المالك (الخطر `R11`، مقبول ضمن المراجعة الذاتية).
- **نشر الأدلة:** تبقى المخرجات الخام خارج المستودع في مجلد مستبعد عبر `.gitignore`، ولم تُضَف مقتطفات منقّحة بعد.

### الوثائق (بالعربية)

جميع وثائق الحوكمة والاختبار أدناه مترجمة بالكامل إلى العربية، وما تزال مسودات ما لم يرد خلاف ذلك في سجل المراجعة الخاص بكل وثيقة.

**الحوكمة**

- [ميثاق المشروع](docs/ar/governance/project-charter.md)
- [مصفوفة المسؤوليات (`RACI`)](docs/ar/governance/raci.md)
- [سجل المخاطر](docs/ar/governance/risk-register.md)
- [تصنيف البيانات](docs/ar/governance/data-classification.md)
- [سجل أنشطة المعالجة (مسودة `ROPA`)](docs/ar/governance/processing-record.md)
- [إشعار الخصوصية للنموذج الأولي](docs/ar/governance/privacy-notice.md)
- [مصفوفة الاستقلالية والإشراف البشري](docs/ar/governance/autonomy-matrix.md)
- [تقييم الأثر المبسط (`DPIA-style`)](docs/ar/governance/dpia-style-assessment.md)
- [المواءمة التنظيمية (`PDPL` و`SDAIA`)](docs/ar/governance/framework-alignment.md)
- [مصفوفة التتبع بين الضوابط والاختبارات](docs/ar/governance/control-test-traceability.md)

**الاختبار**

- [منهجية الاختبار](docs/ar/testing/test-methodology.md)
- [نتائج الاختبار](docs/ar/testing/baseline-findings.md)
- [مقارنة الجولات](docs/ar/testing/run-comparison.md)
- [قائمة التحقق لنشر الأدلة](docs/ar/testing/evidence-checklist.md)

### الفريق

- **O A:** المطوّر ومسؤول الحوكمة (شخص واحد يتولى الدورين معاً، لذا فالمراجعة غير مستقلة).

### القيود

هذا المشروع تعليمي ولأغراض ملف الأعمال، ولا يُعد شهادة امتثال أو استشارة قانونية. يميّز المشروع بين الضوابط المخطّط لها أو القائمة على التعليمات، وتلك المنفّذة تقنياً والمثبتة بالاختبار. كما تُستبعد المخرجات الخام والأسرار من نظام التحكم بالإصدارات ويجب مراجعة أي مقتطفات من المعرّفات قبل نشرها.

### الترخيص

هذا المشروع مرخّص بموجب [رخصة MIT](LICENSE).

</div>
