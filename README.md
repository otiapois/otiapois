# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload utilities** for e-commerce/accounting spreadsheet fixes and Arabic/English/Chinese PDF document generation — engineered so sensitive client files never leave your device (`Content-Security-Policy: connect-src 'none'; worker-src 'self'`). Open both minimalist tools in one place at **[SmartBio Local Tools](https://www.smartbiocreator.top/tools/)**.

## Need to Fix Something Right Now? (5-Second Router)

| What you need to fix today | Live Tool | Direct live link (browser-local, zero uploads) |
| --- | --- | --- |
| Fix store import errors (Shopify, Salla, Zid, WooCommerce, 1688 supplier banners, variant matrices, price/margin slips, Arabic-Indic digits `٠-٩`, multi-sheet `.xlsx`/`.xls`) | **Fix Store Import Errors** (`ImportMedic v4.4.0`) | [Open Tool](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [Salla / Zid Guide](https://otiapois.github.io/import-medic/salla-zid-csv-import-fix/) |
| Auto-fill commercial PDFs in Arabic, English, or Chinese (invoices, receipts, quotations, payslips, Saudi EOSB, or your own custom PDF + batch Excel/CSV to PDF/ZIP) | **Auto-Fill PDF Forms** (`ArabiForm v4.2.0`) | [Open Tool](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [Saudi EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) |
| Estimate Saudi EOSB payout (Art. 84/85), spell amounts in Arabic (`Tafqeet`), or convert Hijri ↔ Gregorian dates into PDF | **ArabiForm** (`v4.2.0`) | [Saudi EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [Tafqeet (8 Currencies)](https://otiapois.github.io/arabiform/ar/tafqeet-numbers-to-arabic-words/) · [Hijri Converter](https://otiapois.github.io/arabiform/ar/hijri-gregorian-date-converter-pdf/) |
| QuickBooks Online rejected bank CSV (`($125.50)`, `03/04/2026`) or need to merge/compare Excel & CSV sheets (`00123 ≠ 123`) | **ImportMedic** (`v4.4.0`) | [CSV → QBO Pre-Flight](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [Merge Files](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [Compare Two Sheets](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| Audit bulk product image Alt Text / SEO with a byte-exact Rollback CSV, or inspect Arabic PDF BiDi & print clipping | **Both Tools** | [Bulk Image Alt-Text Audit](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [BiDi & Print Pre-Flight](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

## Flagship Open-Source Products (Free, MIT)

- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v4.4.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Minimalist single-dropzone `.xlsx/.xls/.csv/.tsv` import repair studio + `?mode=advanced` 26-mode workbench and offline CLI:
  - **Two-Tier Pre-Import Triage + In-Place Repair & Red-Highlighted `.review.xlsx` Export**: Separates lossless auto-fixes (UTF-8 BOM, reversible Windows-1256/1252, currency strip, leading-zero SKU text-lock, leading supplier banner-row auto-skip, Arabic-Indic `٠-٩`/`۰-۹` digit normalization, image URL whitespace trim) from irreversible data loss (`????`, truncated leading zeros, `10-Oct`, duplicate SKUs, variant-matrix collisions, inverted discounts, below-cost prices, local `C:\` image paths, invalid stock) — never guesses, offers direct inline repair or a frozen-header red-marked `.review.xlsx` for colleagues with exact 1-based physical Excel row numbers.
  - **Multi-Sheet `.xlsx` & Legacy BIFF8 `.xls` Inspector**: Auto-recommends the best visible worksheet, hides hidden sheets, fails closed on encrypted workbooks, and supports Shopify, Salla, Zid, WooCommerce, QuickBooks Online, 1688 supplier header mapping, multi-file merge, sheet diff, and bulk image Alt-Text / SEO audits.
  - Verified with **1,410 Vitest tests**, **100,360 fixed-seed fuzz cases (`0` discarded)**, **`6.1 kB` raw / `2.8 kB` gzip** cold entry JS (`13/13` static SEO landings **`0 B` JS**), and **382 real Microsoft Edge E2E tests** (`0` console/outbound/i18n errors).
- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v4.2.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Minimalist trilingual commercial PDF studio (`العربية / English / 简体中文`) + `?mode=advanced` 14-mode Arabic AcroForm & offline CLI:
  - **12 Language-Isolated Commercial Templates + Local OFL CJK & Arabic Fonts**: Dedicated Arabic/MENA (`4` + `10` MENA starter catalog), pure English (`4`), and pure Chinese (`4`, `CNY ¥` + RMB financial uppercase) templates with empty optional field auto-hide in both live A4 preview and exported PDFs, plus **`+ Custom Template`** guided builder (fillable AcroForm auto-detect, flat PDF/scan point-and-place, or blank A4) and **optional 3-mode stamp** (`hidden` / `blank-slot` / uploaded PNG with automatic white-background removal, `32–45 mm` scale, `< 300px` warning, zero fake pre-stamped seals).
  - **Saudi EOSB Calculator (Art. 84/85, exact 5-year resignation = `1/3`), Saudi Nitaqat Calculator, 8-Currency `Tafqeet` & Offline Hijri Converter**: Explicit independent non-HRSD/Qiwa disclaimers, Web Worker batch Excel/CSV → PDF/ZIP generation, and 1-click live language switching synced across `/tools/`.
  - Verified with **559 Vitest tests**, **91,097 fixed-seed fuzz cases (`0` discarded)**, **PyMuPDF 4× pixel/tofu checks (`0` clipping, `0` tofu)**, **`6.1 kB` raw / `2.4 kB` gzip** cold entry JS (`-98.2%`; `6/6` static SEO landings **`0 B` JS**), and **332 real Microsoft Edge E2E tests**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and Web Workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`, `00881`), ambiguous dates (`03/04/2026`), encrypted spreadsheets, duplicate variant options, inverted discounts/below-cost pricing, hidden BiDi marks, archive path traversal (`../`), or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is independently verified against golden fixtures, **191,000+ combined seeded fuzz cases**, offline CLI subprocess suites, real Microsoft Edge desktop/mobile E2E, `GATE-I18N-DEEP` untranslated-string audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، لإصلاح جداول استيراد المتاجر والمحاسبة وتعبئة نماذج ومستندات PDF بالعربية والإنجليزية والصينية — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'; worker-src 'self'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط. افتح الأداتين معًا من **[مركز أدوات SmartBio المحلية](https://www.smartbiocreator.top/tools/)**.

### ماذا تريد أن تحل الآن؟ (دليل الوصول في 5 ثوانٍ)

| المشكلة أو المهمة اليوم | الأداة المباشرة | رابط التشغيل المباشر (محلي 100% دون رفع ملفات) |
| --- | --- | --- |
| إصلاح أخطاء استيراد المنتجات في سلة وزد وشوبيفاي وWooCommerce و1688 (تخطي صفوف الترويسة التمهيدية، مصفوفة المتغيرات، أخطاء التسعير والخصم، تحويل الأرقام الهندية `٠-٩`، وملفات `.xlsx`/`.xls` متعددة الأوراق) | **إصلاح أخطاء استيراد المنتجات** (`ImportMedic v4.4.0`) | [افتح الأداة](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [دليل سلة وزد](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) |
| تعبئة وإنشاء نماذج ومستندات PDF بالعربية أو الإنجليزية أو الصينية (سندات، فواتير، عروض أسعار، مخالصات، أو قالب PDF مخصص + إنشاء دفعة من Excel/CSV) | **تعبئة وإنشاء نماذج PDF** (`ArabiForm v4.2.0`) | [افتح الأداة](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [حاسبة نهاية الخدمة PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) |
| حساب تقدير مكافأة نهاية الخدمة (المادتان 84 و85)، تفقيط المبالغ (8 عملات)، أو تحويل الهجري والميلادي إلى PDF | **ArabiForm** (`v4.2.0`) | [حاسبة نهاية الخدمة](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [تفقيط الأرقام](https://otiapois.github.io/arabiform/ar/tafqeet-numbers-to-arabic-words/) · [محول الهجري والميلادي](https://otiapois.github.io/arabiform/ar/hijri-gregorian-date-converter-pdf/) |
| رفض كشف البنك في QuickBooks Online (`($125.50)` أو `03/04/2026`) أو دمج ومقارنة ملفات Excel/CSV (`00123 ≠ 123`) | **ImportMedic** (`v4.4.0`) | [فحص CSV لـ QBO](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [دمج الملفات](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [مقارنة جدولين](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| تدقيق النص البديل للصور وSEO مع ملف تراجع، أو فحص اتجاه النص العربي BiDi والطباعة في PDF | **الأداتان معًا** | [تدقيق النص البديل](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [فحص BiDi والطباعة](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

### المشاريع الرئيسية مفتوحة المصدر (مجانية · MIT)

- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v4.4.0` · **[التطبيق المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — واجهة إسقاط واحدة مبسّطة لإصلاح ملفات `.xlsx/.xls/.csv/.tsv` + وضع متقدّم (`?mode=advanced`) بـ 26 أداة وCLI دون اتصال:
  - **فرز ثنائي المستوى مع تعديل مباشر وتصدير جدول مراجعة ملوّن بالأحمر (`.review.xlsx`)**: يفصل الإصلاحات التلقائية بلا فقدان (ترميز UTF-8 BOM، إصلاح Windows-1256، قفل أصفار SKU البادئة كنص، تخطي صفوف ترويسة الموردين التمهيدية مع الحفاظ على أرقام الصفوف الفعلية في Excel، تحويل الأرقام العربية-الهندية `٠-٩` إلى `0-9`، وتنظيف مسافات روابط الصور) عن البيانات التالفة التي لا يُخَمّن فيها (`????`، تكرار خيارات المتغيرات، سعر بيع أقل من التكلفة، خصم معكوس، مسارات صور محلية، مخزون سالب/كسري).
  - **مستكشف ملفات `.xlsx` متعددة الأوراق و`.xls` القديمة (BIFF8)**: يرشّح الورقة المرئية الأنسب ويستبعد الأوراق المخفية ويُوقف الملفات المشفّرة بأمان، مع دعم متاجر سلة وزد وShopify وWooCommerce وQuickBooks Online.
  - مُتحقّق منه عبر **1,410 اختبارات وحدة**، و**100,360 عينة fuzz ببذرة ثابتة (`0` مستبعد)**، وحجم دخول أولي **`6.1 kB` خام / `2.8 kB` gzip** (`13/13` صفحة هبوط **`0 B` JS**)، و**382 اختبار Microsoft Edge حقيقي**.
- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v4.2.0` · **[التطبيق المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو مبسّط لتعبئة نماذج PDF بثلاث لغات معزولة (`العربية / English / 简体中文`) + وضع متقدّم (`?mode=advanced`) بـ 14 وضع CLI:
  - **12 قالبًا تجاريًا معزول اللغة + خطوط عربية وصينية مدمجة محليًا**: قوالب عربية للشرق الأوسط (`4` رئيسية + كتالوج `10` قوالب)، وإنجليزية خالصة (`4`)، وصينية خالصة (`4`) مع إخفاء تلقائي للحقول الاختيارية الفارغة في المعاينة والـ PDF الفعلي، ومنشئ **`+ قالب مخصص`** (قراءة حقول AcroForm أو تحديد مواضع على PDF/صورة أو A4 فارغ)، و**ختم اختياري بثلاثة أوضاع** (مخفي / خانة فارغة / صورة PNG بإزالة تلقائية للخلفية البيضاء دون أي أختام وهمية).
  - **حاسبة نهاية الخدمة السعودية (المادتان 84 و85، دقة استقالة 5 سنوات كاملة = `1/3`)، وحاسبة نطاقات، وتفقيط 8 عملات، ومحول الهجري**: مع تنبيه صريح بأنها أداة تقديرية مستقلة غير تابعة لوزارة الموارد البشرية أو منصة قوى، ومحرّك Web Worker لتصدير دفعات PDF/ZIP.
  - مُتحقّق منه عبر **559 اختبار وحدة**، و**91,097 عينة fuzz ببذرة ثابتة**، وفحص بكسلات **PyMuPDF بدقة 4× (`0` اقتصاص، `0` مربعات مفقودة)**، وحجم دخول أولي **`6.1 kB` خام / `2.4 kB` gzip** (`-98.2%`؛ `6/6` صفحات هبوط **`0 B` JS**)، و**332 اختبار Microsoft Edge حقيقي**.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的实用工具，面向跨境电商/财务表格报错修复以及中/英/阿三语商业单据 PDF 自动填表。所有处理都在用户本机完成，启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'; worker-src 'self'`），敏感客户资料与账单不离开设备。两款极简工具统一入口见 **[SmartBio 本地工具中心](https://www.smartbiocreator.top/tools/)**。

### 手头正遇到哪个问题？（5 秒直达路由）

| 你现在要解决的具体问题 | 对应在线工具 | 线上直达（浏览器本地运行，零上传） |
| --- | --- | --- |
| 修复商品表导入报错（Shopify / Salla / Zid / WooCommerce / 1688 供应商表头说明行、变体组合冲突、售价低于成本或折扣倒挂、阿印数字 `٠-٩`、多工作表 `.xlsx`/`.xls`） | **表格导入报错修复**（`ImportMedic v4.4.0`） | [打开工具](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [Salla / Zid 指南](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) |
| 一键生成中/英/阿三语商业单据 PDF（报价单、收据、工资单、证明、沙特离职结算，或上传自己的空白 PDF + Excel/CSV 批量生成 PDF/ZIP） | **商业单据 PDF 自动填表**（`ArabiForm v4.2.0`） | [打开工具](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [沙特 EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) |
| 估算沙特终了服务金（第 84/85 条）、阿语金额大写（8 币种）或离线回历↔公历互转 | **ArabiForm**（`v4.2.0`） | [沙特 EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [阿语大写](https://otiapois.github.io/arabiform/ar/tafqeet-numbers-to-arabic-words/) · [回历公历互转](https://otiapois.github.io/arabiform/ar/hijri-gregorian-date-converter-pdf/) |
| QuickBooks Online 拒收银行 CSV（`($125.50)`、`03/04/2026`），或合并/对比多份 Excel & CSV（`00123 ≠ 123`） | **ImportMedic**（`v4.4.0`） | [CSV → QBO 预检](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [多表合并](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [两表对比](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| 批量体检商品图 Alt 文本 / SEO 并附回滚表，或排查阿语 PDF BiDi 断字与裁切 | **双工具组合** | [图片 Alt 体检](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [BiDi 与印刷预检](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

### 核心开源项目（免费 · MIT）

- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v4.4.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 极简单拖放区 `.xlsx/.xls/.csv/.tsv` 表格导入报错修复工具 + `?mode=advanced` 26 模式高级工作台与离线 CLI：
  - **两级体检分流 + 在线逐行修复 + 标红 `.review.xlsx` 核对表**：自动无损修复（UTF-8 BOM、可逆 Windows-1256/1252 乱码、前导零 SKU 文本锁定、自动跳过供应商前导说明行并精确保留原 Excel 物理行号、阿印数字 `٠-٩`/`۰-۹` 转标准 `0-9`、清理图片链接两端空格），对不可逆缺损（`????`、变体选项冲突、折扣倒挂、售价低于成本、本地 `C:\` 图床路径、负数/小数库存）绝不瞎猜，支持页内直接补全或一键导出带冻结表头与自动筛选的标红 `.review.xlsx` 发给同事核对。
  - **多工作表 `.xlsx` 与旧版 BIFF8 `.xls` 智能选表**：自动推荐主数据工作表、隐藏表隔离、加密表安全拦停；覆盖 Shopify / Salla / Zid / WooCommerce / QuickBooks Online / 1688 供应商表映射。
  - 已独立通过 **1,410 项单测**、**100,360 组固定种子模糊测试（`0` 丢弃）**、冷启动入口 JS **`6.1 kB` 原始 / `2.8 kB` gzip**（`13/13` 静态 SEO 落地页 **`0 B` JS**）与 **382 项真实 Microsoft Edge 端到端回归**。
- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v4.2.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 极简三语商业单据 PDF 自动填表工具（`العربية / English / 简体中文`）+ `?mode=advanced` 14 模式阿语 AcroForm 工作台与离线 CLI：
  - **12 套语言彻底隔离的商业模板 + 本地 OFL 中阿字体**：中/英/阿独立成套（中文 `¥` + 人民币财务大写、纯英文无阿语混入、中东阿语含 `10` 套 MENA 模板目录），未填选填项在实时 A4 预览与真实导出的 PDF 中同步整行隐藏；内置 **`+ 自定义模板`** 引导弹窗（自动识别可填 AcroForm / 平面 PDF 与图片点选框选 / 空白 A4 新建）以及 **三模式可选盖章**（隐藏 / 留空手盖 / 上传印章图自动去白底、`32–45 mm` 缩放、`< 300px` 清晰度提醒、绝无假公章）。
  - **沙特终了服务金估算器（第 84/85 条，精确满 5 年辞职 = `1/3`）、Nitaqat 沙化率计算、8 币种 `Tafqeet` 与离线回历互转**：附醒目非官方 HRSD/Qiwa 免责声明，支持 Web Worker 后台批量 Excel/CSV → PDF/ZIP 导出与跨页语言同步。
  - 已独立通过 **559 项单测**、**91,097 组固定种子模糊测试（`0` 丢弃）**、**PyMuPDF 4× 像素与缺字检查（`0` 裁切、`0` 豆腐块）**、冷启动入口 JS **`6.1 kB` 原始 / `2.4 kB` gzip**（减重 **`-98.2%`**；`6/6` 静态 SEO 落地页 **`0 B` JS**）与 **332 项真实 Microsoft Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改歧义日期（`03/04/2026`）、放行加密表格、放行变体组合冲突或售价低于成本/折扣倒挂、目录穿越 `../` 或不支持的加密/签名 PDF。
- **真实环境独立验收**：合计 **191,000+ 组固定种子模糊测试**、离线 CLI 子进程实测、真机 Edge 桌面/移动端验收、`GATE-I18N-DEEP` 深度未翻译清扫、4× PyMuPDF 像素检查与 GitHub Actions Linux CI 复验。
