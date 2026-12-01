# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload utilities** for e-commerce/accounting spreadsheet fixes and Arabic/English/Chinese PDF document generation — engineered so sensitive client files never leave your device (`Content-Security-Policy: connect-src 'none'; worker-src 'self'`). Open both minimalist tools in one place at **[SmartBio Local Tools](https://www.smartbiocreator.top/tools/)**.

## Need to Fix Something Right Now? (5-Second Router)

| What you need to fix today | Live Tool | Direct live link (browser-local, zero uploads) |
| --- | --- | --- |
| Fix store import errors (Shopify, Salla, Zid, WooCommerce, 1688 supplier banners, variant matrices, GS1 barcodes & `6.92E+12` scientific notation, price/margin slips, Arabic-Indic digits `٠-٩`, multi-sheet `.xlsx`/`.xls`) | **Fix Store Import Errors** (`ImportMedic v4.5.0`) | [Open Tool](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [Salla / Zid Guide](https://otiapois.github.io/import-medic/salla-zid-csv-import-fix/) |
| Auto-fill commercial PDFs in Arabic, English, or Chinese (invoices, receipts, quotations, Saudi GOSI/WPS payslips, appreciation certificates `شهادة شكر وتقدير`, Saudi EOSB, or saved custom PDFs + batch Excel/CSV to PDF/ZIP) | **Auto-Fill PDF Forms** (`ArabiForm v4.4.0`) | [Open Tool](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [Saudi Payslip PDF](https://otiapois.github.io/arabiform/ar/saudi-payroll-gosi-payslip-pdf/) |
| Estimate Saudi EOSB payout (Art. 84/85), generate Appreciation Certificates, spell amounts in Arabic (`Tafqeet`), or convert Hijri ↔ Gregorian dates | **ArabiForm** (`v4.4.0`) | [Saudi EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [Appreciation Certificate PDF](https://otiapois.github.io/arabiform/ar/arabic-appreciation-certificate-pdf/) · [Tafqeet (8 Currencies)](https://otiapois.github.io/arabiform/ar/tafqeet-numbers-to-arabic-words/) |
| QuickBooks Online rejected bank CSV (`($125.50)`, `03/04/2026`) or need to merge/compare Excel & CSV sheets (`00123 ≠ 123`) | **ImportMedic** (`v4.5.0`) | [CSV → QBO Pre-Flight](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [Merge Files](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [Compare Two Sheets](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| Audit bulk product image Alt Text / SEO with a byte-exact Rollback CSV, or inspect Arabic PDF BiDi & print clipping | **Both Tools** | [Bulk Image Alt-Text Audit](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [BiDi & Print Pre-Flight](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

## Flagship Open-Source Products (Free, MIT)

- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v4.5.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Minimalist single-dropzone `.xlsx/.xls/.csv/.tsv` import repair studio + `?mode=advanced` 26-mode workbench and offline CLI:
  - **Two-Tier Pre-Import Triage + In-Place Repair & Red-Highlighted `.review.xlsx` Export**: Separates lossless auto-fixes (UTF-8 BOM, reversible Windows-1256/1252, currency strip, leading-zero SKU & barcode text-lock, leading supplier banner-row auto-skip, Arabic-Indic `٠-٩`/`۰-۹` digit normalization, valid GS1 barcode dash/space cleanup, matching weight-unit trim, image URL whitespace trim) from irreversible data loss (`????`, `6.92E+12` scientific-notation damage, invalid GS1 Mod-10 check digits, duplicate barcodes/standalone handles, variant-matrix collisions, inverted discounts, below-cost prices, local `C:\` image paths, negative/fractional stock or weight) — never guesses, offers direct inline repair or a frozen-header red-marked `.review.xlsx` with exact 1-based physical Excel row numbers.
  - **Multi-Sheet `.xlsx` & Legacy BIFF8 `.xls` Inspector + `100,000`-Row Throughput**: Auto-recommends the best visible worksheet, excludes hidden sheets, fails closed on encrypted workbooks, and streams `100,000` rows locally at **`74,206 rows/sec`** core (`18,004 rows/sec` end-to-end) with `0` stack overflow.
  - Verified with **1,459 Vitest tests**, **106,360 fixed-seed fuzz cases (`0` discarded)**, **`6.1 kB` raw / `2.8 kB` gzip** cold entry JS (`13/13` static SEO landings **`0 B` JS**), and **388 real Microsoft Edge E2E tests** (`0` console/outbound/i18n errors).
- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v4.4.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Minimalist trilingual commercial PDF studio (`العربية / English / 简体中文`) + `?mode=advanced` 14-mode Arabic AcroForm & offline CLI:
  - **15 Language-Isolated Commercial Templates (incl. Appreciation Certificate Trio `شهادة شكر وتقدير`) + Persistent Custom Template Library**: Dedicated Arabic/MENA (`5` + `10` MENA starter catalog), pure English (`5`), and pure Chinese (`5`, `CNY ¥` + RMB uppercase) templates with empty optional field auto-hide in both live A4 preview and exported PDFs, plus **`+ Custom Template`** guided builder with local persistence + portable JSON import/export and **optional 3-mode stamp** (`hidden` / `blank-slot` / uploaded PNG with white-BG removal, `32–45 mm` scale, `< 300px` warning, zero fake pre-stamped seals).
  - **Saudi GOSI & WPS Payroll Pre-Flight, Saudi EOSB Calculator (Art. 84/85, exact 5-year = `1/3`), Nitaqat Calculator, 8-Currency `Tafqeet` & Offline Hijri Converter**: Exact integer-halala GOSI `SAR 45,000` cap, ISO 7064 Mod-97 Saudi IBAN & 10-digit National ID/Iqama checks (never leaking raw IBAN/ID into exported PDFs), explicit independent non-GOSI/non-Mudad/non-HRSD disclaimers, and Web Worker batch Excel/CSV → PDF/ZIP generation.
  - Verified with **588 Vitest tests**, **101,139 fixed-seed fuzz cases (`0` discarded)**, **PyMuPDF 4× pixel/tofu checks (`171` PDFs, `0` clipping, `0` tofu)**, **`6.0 kB` raw / `2.4 kB` gzip** cold entry JS (`-98.2%`; `8/8` static SEO landings **`0 B` JS**), **`9.93:1` WCAG AAA** primary button contrast, and **350 real Microsoft Edge E2E tests**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and Web Workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`, `00881`), scientific-notation barcodes (`6.92E+12`), ambiguous dates (`03/04/2026`), encrypted spreadsheets, duplicate variant options, inverted discounts/below-cost pricing, invalid IBAN/GS1 check digits, hidden BiDi marks, archive path traversal (`../`), or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Independently verified with **2,047 Vitest tests**, **207,499 combined fixed-seed fuzz cases (`0` discarded)**, **738 real Microsoft Edge desktop/mobile E2E tests**, **`21/21` `0 B` JS static landings**, `GATE-I18N-DEEP` untranslated-string audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، لإصلاح جداول استيراد المتاجر والمحاسبة وتعبئة نماذج ومستندات PDF بالعربية والإنجليزية والصينية — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'; worker-src 'self'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط. افتح الأداتين معًا من **[مركز أدوات SmartBio المحلية](https://www.smartbiocreator.top/tools/)**.

### ماذا تريد أن تحل الآن؟ (دليل الوصول في 5 ثوانٍ)

| المشكلة أو المهمة اليوم | الأداة المباشرة | رابط التشغيل المباشر (محلي 100% دون رفع ملفات) |
| --- | --- | --- |
| إصلاح أخطاء استيراد المنتجات في سلة وزد وشوبيفاي وWooCommerce و1688 (تخطي صفوف المورد التمهيدية، مصفوفة المتغيرات، باركود GS1 والتنسيق العلمي `6.92E+12`، أخطاء التسعير والخصم، الأرقام الهندية `٠-٩`، وملفات `.xlsx`/`.xls` متعددة الأوراق) | **إصلاح أخطاء استيراد المنتجات** (`ImportMedic v4.5.0`) | [افتح الأداة](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [دليل سلة وزد](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) |
| تعبئة وإنشاء نماذج PDF بالعربية أو الإنجليزية أو الصينية (كشف راتب سعودي GOSI/WPS، شهادة شكر وتقدير، سندات، فواتير، مخالصات، أو قوالب مخصصة محفوظة محليًا + دفعة من Excel/CSV) | **تعبئة وإنشاء نماذج PDF** (`ArabiForm v4.4.0`) | [افتح الأداة](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [كشف راتب GOSI/WPS](https://otiapois.github.io/arabiform/ar/saudi-payroll-gosi-payslip-pdf/) |
| حساب مكافأة نهاية الخدمة (المادتان 84 و85)، إنشاء شهادات شكر وتقدير، تفقيط المبالغ (8 عملات)، أو تحويل الهجري والميلادي | **ArabiForm** (`v4.4.0`) | [حاسبة نهاية الخدمة](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [شهادة شكر وتقدير](https://otiapois.github.io/arabiform/ar/arabic-appreciation-certificate-pdf/) · [تفقيط الأرقام](https://otiapois.github.io/arabiform/ar/tafqeet-numbers-to-arabic-words/) |
| رفض كشف البنك في QuickBooks Online (`($125.50)` أو `03/04/2026`) أو دمج ومقارنة ملفات Excel/CSV (`00123 ≠ 123`) | **ImportMedic** (`v4.5.0`) | [فحص CSV لـ QBO](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [دمج الملفات](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [مقارنة جدولين](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| تدقيق النص البديل للصور وSEO مع ملف تراجع، أو فحص اتجاه النص العربي BiDi والطباعة في PDF | **الأداتان معًا** | [تدقيق النص البديل](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [فحص BiDi والطباعة](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

### المشاريع الرئيسية مفتوحة المصدر (مجانية · MIT)

- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v4.5.0` · **[التطبيق المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — واجهة إسقاط واحدة مبسّطة لملفات `.xlsx/.xls/.csv/.tsv` + وضع متقدّم (`?mode=advanced`) بـ 26 أداة وCLI دون اتصال:
  - **فرز ثنائي المستوى + تعديل مباشر وتصدير `.review.xlsx` ملوّن بالأحمر + أداء 100,000 صف (`74,206 صف/ث`)**: يفصل الإصلاحات التلقائية بلا فقدان (ترميز UTF-8 BOM، Windows-1256، قفل أصفار SKU والباركود، تخطي صفوف المورد التمهيدية بأرقام صفوف Excel الفعلية، تحويل الأرقام الهندية `٠-٩`، تنظيف مسافات/شرطات باركود GS1 ووحدات الوزن) عن البيانات التالفة التي لا يُخَمّن فيها (`????`، التنسيق العلمي `6.92E+12`، رقم تحقق GS1 خاطئ، تكرار المتغيرات أو الباركود، سعر أقل من التكلفة أو خصم معكوس، مسارات صور محلية، مخزون/وزن سالب).
  - مُتحقّق منه عبر **1,459 اختبار وحدة**، و**106,360 عينة fuzz ببذرة ثابتة (`0` مستبعد)**، وحجم دخول أولي **`6.1 kB` خام / `2.8 kB` gzip** (`13/13` صفحة هبوط **`0 B` JS**)، و**388 اختبار Microsoft Edge حقيقي**.
- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v4.4.0` · **[التطبيق المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو مبسّط لتعبئة نماذج PDF بثلاث لغات معزولة (`العربية / English / 简体中文`) + وضع متقدّم (`?mode=advanced`) بـ 14 وضع CLI:
  - **15 قالبًا تجاريًا معزول اللغة (تشمل شهادة شكر وتقدير) + حفظ القوالب المخصصة محليًا (JSON)**: إخفاء تلقائي للحقول الاختيارية الفارغة في المعاينة والـ PDF الفعلي، ومنشئ **`+ قالب مخصص`** مع الحفظ في المتصفح وتصدير/استيراد JSON، و**ختم اختياري بثلاثة أوضاع** (مخفي / خانة فارغة / صورة PNG بإزالة الخلفية البيضاء دون أي أختام وهمية).
  - **تقدير GOSI وفحص صيغة حماية الأجور WPS لكشف الراتب السعودي + حاسبة نهاية الخدمة (دقة استقالة 5 سنوات = `1/3`) + نطاقات + تفقيط 8 عملات + الهجري**: مع التحقق من الآيبان Mod-97 والهوية/الإقامة دون تسريبها في PDF، وتنبيهات صريحة بأنها أدوات تقديرية مستقلة غير تابعة لجهات رسمية.
  - مُتحقّق منه عبر **588 اختبار وحدة**، و**101,139 عينة fuzz ببذرة ثابتة (`0` مستبعد)**، وفحص بكسلات **PyMuPDF بدقة 4× (`171` ملف PDF، `0` اقتصاص، `0` مربعات مفقودة)**، وحجم دخول أولي **`6.0 kB` خام / `2.4 kB` gzip** (`8/8` صفحات هبوط **`0 B` JS**)، وتباين WCAG AAA **`9.93:1`**، و**350 اختبار Microsoft Edge حقيقي**.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的实用工具，面向跨境电商/财务表格报错修复以及中/英/阿三语商业单据 PDF 自动填表。所有处理都在用户本机完成，启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'; worker-src 'self'`），敏感客户资料与账单不离开设备。两款极简工具统一入口见 **[SmartBio 本地工具中心](https://www.smartbiocreator.top/tools/)**。

### 手头正遇到哪个问题？（5 秒直达路由）

| 你现在要解决的具体问题 | 对应在线工具 | 线上直达（浏览器本地运行，零上传） |
| --- | --- | --- |
| 修复商品表导入报错（Shopify / Salla / Zid / WooCommerce / 1688 供应商前导说明行、变体冲突、GS1 条码与 `6.92E+12` 科学计数法损毁、售价低于成本或折扣倒挂、阿印数字 `٠-٩`、多工作表 `.xlsx`/`.xls`） | **表格导入报错修复**（`ImportMedic v4.5.0`） | [打开工具](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [Salla / Zid 指南](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) |
| 一键生成中/英/阿三语商业单据 PDF（报价单、收据、沙特 GOSI/WPS 工资单、荣誉证书/结业证书、沙特离职结算，或保存可复用自定义 PDF + Excel/CSV 批量导出 PDF/ZIP） | **商业单据 PDF 自动填表**（`ArabiForm v4.4.0`） | [打开工具](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [沙特 GOSI 工资单 PDF](https://otiapois.github.io/arabiform/ar/saudi-payroll-gosi-payslip-pdf/) |
| 估算沙特终了服务金（第 84/85 条）、批量做阿语感谢/荣誉证书、阿语金额大写（8 币种）或离线回历↔公历互转 | **ArabiForm**（`v4.4.0`） | [沙特 EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [阿语荣誉证书 PDF](https://otiapois.github.io/arabiform/ar/arabic-appreciation-certificate-pdf/) · [阿语大写](https://otiapois.github.io/arabiform/ar/tafqeet-numbers-to-arabic-words/) |
| QuickBooks Online 拒收银行 CSV（`($125.50)`、`03/04/2026`），或合并/对比多份 Excel & CSV（`00123 ≠ 123`） | **ImportMedic**（`v4.5.0`） | [CSV → QBO 预检](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [多表合并](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [两表对比](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| 批量体检商品图 Alt 文本 / SEO 并附回滚表，或排查阿语 PDF BiDi 断字与裁切 | **双工具组合** | [图片 Alt 体检](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [BiDi 与印刷预检](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

### 核心开源项目（免费 · MIT）

- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v4.5.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 极简单拖放区 `.xlsx/.xls/.csv/.tsv` 表格导入报错修复工具 + `?mode=advanced` 26 模式高级工作台与离线 CLI：
  - **两级体检分流 + 在线逐行修复 + 标红 `.review.xlsx` 核对表 + 10 万行本地吞吐实测（核心 `74,206 行/秒`）**：自动无损修复（UTF-8 BOM、可逆 Windows-1256/1252、前导零 SKU/条码文本锁定、自动跳过供应商前导说明行并精确保留原 Excel 物理行号、阿印数字 `٠-٩`/`۰-۹` 转标准 `0-9`、清理有效 GS1 条码空格/连字符与匹配重量单位、清理图片链接两端空格），对不可逆缺损（`????`、`6.92E+12` 科学计数法损毁、GS1 校验位错误、重复条码/独立 Handle、变体选项冲突、折扣倒挂、售价低于成本、本地 `C:\` 图床路径、负数/小数库存或重量）绝不瞎猜，支持页内直接补全或导出带冻结表头与自动筛选的标红 `.review.xlsx`。
  - 已独立通过 **1,459 项单测**、**106,360 组固定种子模糊测试（`0` 丢弃）**、冷启动入口 JS **`6.1 kB` 原始 / `2.8 kB` gzip**（`13/13` 静态 SEO 落地页 **`0 B` JS**）与 **388 项真实 Microsoft Edge 端到端回归**。
- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v4.4.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 极简三语商业单据 PDF 自动填表工具（`العربية / English / 简体中文`）+ `?mode=advanced` 14 模式阿语 AcroForm 工作台与离线 CLI：
  - **15 套语言彻底隔离的商业模板（新增三语荣誉/结业证书 `شهادة شكر وتقدير`）+ 本地持久自定义模板库（JSON 导入/导出）**：中/英/阿独立成套（中文 `¥` + 人民币财务大写、纯英文无阿语混入、中东阿语含 `10` 套 MENA 模板目录），未填选填项在实时 A4 预览与真实导出的 PDF 中同步整行隐藏；内置 **`+ 自定义模板`** 引导弹窗支持浏览器本地保存复用与 JSON 迁移，以及 **三模式可选盖章**（隐藏 / 留空手盖 / 上传印章图自动去白底、`32–45 mm` 缩放、`< 300px` 提醒、绝无假公章）。
  - **沙特 GOSI 社保与 WPS 薪资预检 + 终了服务金估算（精确满 5 年辞职 = `1/3`）+ Nitaqat 沙化率 + 8 币种 `Tafqeet` + 离线回历互转**：校验沙特 IBAN Mod-97 与 10 位身份证/居留号且绝不向 PDF 泄露原始账号，附醒目非官方免责声明。
  - 已独立通过 **588 项单测**、**101,139 组固定种子模糊测试（`0` 丢弃）**、**PyMuPDF 4× 像素与缺字检查（`171` 份 PDF 零裁切、零豆腐块）**、冷启动入口 JS **`6.0 kB` 原始 / `2.4 kB` gzip**（减重 **`-98.2%`**；`8/8` 静态 SEO 落地页 **`0 B` JS**）、主按钮 WCAG AAA **`9.93:1`** 对比度与 **350 项真实 Microsoft Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改科学计数法条码或歧义日期（`03/04/2026`）、放行加密表格、放行变体组合冲突或售价低于成本/折扣倒挂、非法 IBAN/GS1 校验位、目录穿越 `../` 或不支持的加密/签名 PDF。
- **真实环境独立验收**：双库合计 **2,047 项单测**、**207,499 组固定种子模糊测试（`0` 丢弃）**、**738 项真机 Edge 桌面/移动端回归**、**`21/21` `0 B` JS 静态落地页**、`GATE-I18N-DEEP` 深度未翻译清扫、4× PyMuPDF 像素检查与 GitHub Actions Linux CI 复验。
