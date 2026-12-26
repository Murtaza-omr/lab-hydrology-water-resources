# LAB 34 — مختبر الهيدرولوجيا وهندسة الموارد المائية
# LAB 34 — Hydrology & Water Resources Engineering Lab

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-hydrology-water-resources/
📦 المستودع Repository: https://github.com/Murtaza-omr/lab-hydrology-water-resources
🧪 المنصة الموحدة Unified labs platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
🏠 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## العربية
مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) بحسابات حقيقية ولوحة تحكم حية من 14 مؤشراً ومساعد صابونة AI. الافتراضيات أمثلة تعليمية موسومة صراحة — ليست قياسات موقع:
1. **IDF وRational وKirpich**: ‏`i=a/(t+b)^c` بمعاملات مثال موسومة يزوّدها المستخدم، `Q=C·i·A/360` بوحدات صحيحة (mm/h وha ← m³/s)، `tc=0.0195·L^0.77·S^−0.385` دقيقة، وزر «استخدم tc كمدة عاصفة»، وتنبيه عند مساحة >~80ha.
2. **SCS Curve Number**: ‏`S=25400/CN−254` mm و`Ia=λS` (λ قابل للتعديل، 0.2 تقليدياً) و`Q=(P−Ia)²/(P−Ia+S)`، تحويل CN بين AMC I/II/III بعلاقات NEH، حجم الجريان ونسبته؛ عند λ≠0.2 يبقى S ثابتاً (لا إعادة معايرة).
3. **هيدروغراف الوحدة**: إحداثيات UH ‏(m³/s لكل mm) ونبضات مطر فائض mm، التفاف منفصل، ذروة وزمن ذروة، فحص حفظ حجم (خرج مقابل عمق×مساحة) وعمق وحدة ضمني.
4. **Muskingum**: معاملات C0/C1/C2 مجموعها 1، فحص استقرار `2Kx≤Δt≤2K(1−x)` (الحدود مشمولة؛ x=0.5 وΔt=K انتقال صرف مستقر) بتحذير صريح عند المخالفة (النتائج لا تُخفى)، شرط ابتدائي O0=I0 مع تحذير ذروة عند أول/آخر قيمة وتأخر سالب، توهين وتأخر محسوبان.
5. **تكرار الفيضان**: سلسلة قمم سنوية قابلة للتحرير (افتراضية اصطناعية موسومة) أو CSV `year,peak_flow` بسنوات صحيحة متزايدة تماماً، مواضع Weibull ‏`T=(n+1)/m`، ملاءمة Gumbel بالعزوم ومستويات T=2..500 مع تعليم الاستقراء أطول من ضعف السجل وتحذير إن كان u أو أي مستوى ≤0 (ملاءمة ضعيفة/قيمة شاذة، فكّر بتحويل لوغاريتمي).
6. **المياه الجوفية**: هبوط Theis ‏`s=Q/(4πT)·W(u)` بدالة بئر E1 دقيقة (سلسلة/كسر متصل)، Cooper–Jacob موسوم عند `u<0.01` فقط ويُحجب (—) عند `u≥0.01`، والمسافة r لا تقل عن rw، تدفق Dupuit المستقر `Q=πK(H²−hw²)/ln(R/rw)` وسعة نوعية.
7. **تخزين الخزان Rippl**: وارد لكل فترة (مثال موسوم) أو CSV `period,inflow` بفترات صحيحة غير سالبة متتالية بخطوة 1 بلا فجوات وطلب ثابت، ذروة متتابعة مكررة دورياً حتى الاستقرار، وتصريح صريح إن تجاوز الطلب متوسط الوارد (لا تخزين منتهٍ يكفي).

استيراد CSV (أسماء الترويسة متسامحة مع حالة الأحرف والمسافات وBOM، السطور الفارغة الأخيرة تُحذف، وسطر تعليق اختياري واحد بصيغة وسم العيّنة بالضبط `# LAB 34 labelled … example - not real measurements` في أول سطر فقط؛ عدا ذلك صارم: بلا اقتباس/أعمدة زائدة/سطور فارغة داخلية/قيم غير رقمية، سنوات صحيحة متزايدة تماماً وفترات صحيحة متتالية بخطوة 1 — أي مخالفة تُرفض برسالة ولا تُصلح بصمت؛ الأرقام العربية ٠-٩ والفاصلة العشرية ٫ تُطبَّع في القوائم وCSV)، تنزيل CSV عيّنة موسومة داخل الملف بسطر #، تصدير CSV/JSON موسوم بالنماذج ومنظّف من حقن الصيغ، رسم canvas لكل قسم، سجل أحداث، أنيميشن بطل متحرك فوراً على الهاتف، صابونة AI بإجابات محلية من البيانات الحية وأسئلة عامة عبر خادم صابونة (بلا حقل مفتاح API). حدود كل نموذج موثقة داخل الصفحة وفي `docs/MODEL_LIMITS.md`.

⚠️ **تنبيه تعليمي**: هذا المختبر للتعليم فقط — ليس تصميماً هيدرولوجياً ولا دراسة فيضان ولا سلامة سد أو بئر ولا مطابقة كود.

### طريقة الاستخدام
1. افتح رابط المعاينة.
2. غيّر أي مدخل في الأقسام السبعة — تتحدث النتائج ولوحة التحكم والرسوم فوراً؛ المدخل الخاطئ يمسح النتائج القديمة ويعرض رسالة.
3. القوائم (UH، مطر فائض، هيدروغراف داخل، قمم سنوية، وارد) تُحرَّر أرقاماً مفصولة بفواصل والكسور بنقطة عشرية بتحقق صارم.
4. في قسمَي الفيضان والخزان الصق أو استورد CSV فيحل محل السلسلة ويزول وسم المثال؛ أزرار العيّنة تنزّل ملفات مثال موسومة داخل الملف بسطر #؛ زر المسح يمسح CSV ويرجع السلسلة الافتراضية الموسومة (طلب الخزان كما هو).
5. صدّر JSON/CSV من اللوحة، واسأل صابونة AI (الكرة الحمراء) عن أي قسم أو عن أرقامك الحالية.
6. بدّل اللغة من الأعلى (العربية / English).

### قيم مرجعية للتحقق (الافتراضيات التعليمية الموسومة)
tc≈19.3min، i(20min)≈83.4mm/h، Q Rational≈1.807m³/s؛ SCS: CN فعّال 78، عمق جريان ≈38.87mm، حجم ≈97,178m³؛ ذروة UH≈118.3m³/s عند 5h؛ Muskingum: ذروة خارجة ≈64.8m³/s، توهين ≈23.7%، تأخر 6h؛ Gumbel (سلسلة اصطناعية n=20): متوسط 176.9، Q100≈285.7m³/s؛ Theis: u=6×10⁻⁵، s≈1.940m؛ Dupuit Q≈2188m³/d، سعة نوعية ≈364.6m³/d/m؛ Rippl: تخزين مطلوب 18.50Mm³.

## English
A bilingual (Arabic RTL / English) interactive university lab with real calculations, a live 14-indicator dashboard and Sabouna AI assistant. Defaults are explicitly labelled educational examples — not site measurements:
1. **IDF, Rational & Kirpich**: `i=a/(t+b)^c` with labelled example user coefficients, `Q=C·i·A/360` unit-correct (mm/h and ha → m³/s), `tc=0.0195·L^0.77·S^−0.385` minutes, a “use tc as duration” button, and a warning above ~80ha.
2. **SCS Curve Number**: `S=25400/CN−254` mm, `Ia=λS` (λ adjustable, 0.2 conventionally), `Q=(P−Ia)²/(P−Ia+S)`, NEH AMC I/II/III CN conversion, runoff volume and ratio; for λ≠0.2, S is held constant (no recalibration).
3. **Unit hydrograph**: UH ordinates (m³/s per mm) and excess-rainfall pulses (mm), discrete convolution, peak and time-to-peak, volume-conservation check (outflow vs depth×area) and implied unit depth.
4. **Muskingum**: coefficients C0/C1/C2 summing to 1, stability check `2Kx≤Δt≤2K(1−x)` (bounds inclusive; x=0.5, Δt=K is stable pure translation) with an explicit warning when violated (results never hidden), initial condition O0=I0 with warnings for peaks at the first/last ordinate and negative lag, computed attenuation and lag.
5. **Flood frequency**: editable annual-maxima series (labelled synthetic defaults) or `year,peak_flow` CSV with strictly increasing integer years, Weibull positions `T=(n+1)/m`, method-of-moments Gumbel fit and T=2..500 levels with extrapolation beyond twice the record flagged and a warning if u or any level is ≤0 (poor fit/outlier — consider a log transform).
6. **Groundwater**: Theis drawdown `s=Q/(4πT)·W(u)` with an accurate E1 well function (series/continued fraction), Cooper–Jacob labelled only for `u<0.01` and suppressed (—) for `u≥0.01`, distance r at least rw, Dupuit steady flow `Q=πK(H²−hw²)/ln(R/rw)` and specific capacity.
7. **Rippl reservoir storage**: inflow per period (labelled example) or `period,inflow` CSV with non-negative consecutive integer periods (step 1, no gaps) and constant demand, sequent-peak cycled to convergence, and an explicit statement when demand exceeds mean inflow (no finite storage suffices).

CSV import (header names tolerant of case, spaces and BOM, trailing blank lines stripped, and one optional exact sample-label comment line `# LAB 34 labelled … example - not real measurements` as the first line only; otherwise strict: no quotes/extra columns/internal blank lines/non-numeric values, strictly increasing integer years and consecutive integer periods with step 1 — any violation rejected with a message, never silently fixed; Arabic-Indic digits ٠-٩ and Arabic decimal ٫ are normalised in lists and CSV), sample-CSV download labelled in-file with a # line, model-labelled CSV/JSON export sanitised against formula injection, a canvas chart per section, event log, hero animation that moves immediately on phones, and Sabouna AI with local live-data answers plus general questions via the Sabouna server (no API-key field). Every model's limits are documented in the page and `docs/MODEL_LIMITS.md`.

⚠️ **Educational warning**: this lab is for learning only — not hydrologic design, a flood study, dam or well safety, or code compliance.

### How to use
1. Open the live preview link.
2. Change any input in the seven sections — results, dashboard and charts update instantly; invalid input clears stale results and shows a message.
3. Lists (UH, excess rainfall, inflow hydrograph, annual maxima, reservoir inflow) are edited as strictly validated comma-separated numbers with dot decimals.
4. In the flood and reservoir sections paste or import CSV to replace the series and remove the example label; sample buttons download example files labelled in-file with a # line; clear removes the CSV and restores the labelled default series (reservoir demand unchanged).
5. Export JSON/CSV from the dashboard, and ask Sabouna AI (the red ball) about any section or your current numbers.
6. Switch language at the top (العربية / English).

### Reference check values (labelled educational defaults)
tc≈19.3min, i(20min)≈83.4mm/h, Rational Q≈1.807m³/s; SCS: effective CN 78, runoff depth ≈38.87mm, volume ≈97,178m³; UH peak ≈118.3m³/s at 5h; Muskingum: outflow peak ≈64.8m³/s, attenuation ≈23.7%, lag 6h; Gumbel (synthetic series n=20): mean 176.9, Q100≈285.7m³/s; Theis: u=6×10⁻⁵, s≈1.940m; Dupuit Q≈2188m³/d, specific capacity ≈364.6m³/d/m; Rippl: required storage 18.50Mm³.

## Contact / للتواصل
Instagram: https://instagram.com/hd34 (@hd34) · Phone / WhatsApp: [+17633422732](tel:+17633422732) | [+447576061496](tel:+447576061496)

Developer Mortada / المطور مرتضى — MIT License (see `LICENSE`).
