# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload utilities** for e-commerce/accounting spreadsheet fixes and Arabic/English/Chinese PDF document generation — engineered so sensitive client files never leave your device (`Content-Security-Policy: connect-src 'none'; worker-src 'self'`). Open both minimalist tools in one place at **[SmartBio Local Tools](https://www.smartbiocreator.top/tools/)**.

## Need to Fix Something Right Now? (5-Second Router)

| What you need to fix today | Live Tool | Direct live link (browser-local, zero uploads) |
| --- | --- | --- |
| Fix store & accounting import errors (Shopify, Salla, Zid, WooCommerce, QuickBooks, 1688 supplier banners, multi-currency/VAT arithmetic, GS1 barcodes & `6.92E+12`, variant matrices, BiDi/script hygiene, multi-sheet `.xlsx`/`.xls`) | **Fix Store Import Errors** (`ImportMedic v4.6.0`) | [Open Tool](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [Salla / Zid Guide](https://otiapois.github.io/import-medic/salla-zid-csv-import-fix/) |
| Auto-fill commercial PDFs in Arabic, English, or Chinese (invoices, receipts, quotations, Saudi GOSI/WPS payslips, appreciation certificates `شهادة شكر وتقدير`, Saudi EOSB, or saved custom PDFs + batch Excel/CSV to PDF/ZIP) | **Auto-Fill PDF Forms** (`ArabiForm v4.5.0`) | [Open Tool](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [Custom PDF Builder Guide](https://otiapois.github.io/arabiform/ar/arabic-custom-pdf-form-builder/) |
| Estimate Saudi EOSB payout (Art. 84/85), generate Appreciation Certificates or Saudi GOSI Payslips, spell amounts in Arabic (`Tafqeet`), or convert Hijri ↔ Gregorian dates | **ArabiForm** (`v4.5.0`) | [Saudi EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [Saudi Payslip PDF](https://otiapois.github.io/arabiform/ar/saudi-payroll-gosi-payslip-pdf/) · [Appreciation Certificate PDF](https://otiapois.github.io/arabiform/ar/arabic-appreciation-certificate-pdf/) |
| QuickBooks Online rejected bank CSV (`($125.50)`, `Money In/Out`, `03/04/2026`) or need to merge/compare Excel & CSV sheets (`00123 ≠ 123`) | **ImportMedic** (`v4.6.0`) | [CSV → QBO Pre-Flight](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [Merge Files](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [Compare Two Sheets](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| Audit bulk product image Alt Text / SEO with a byte-exact Rollback CSV, or inspect Arabic PDF BiDi & print clipping | **Both Tools** | [Bulk Image Alt-Text Audit](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [BiDi & Print Pre-Flight](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

## Flagship Open-Source Products (Free, MIT)

- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v4.6.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Minimalist single-dropzone `.xlsx/.xls/.csv/.tsv` import repair studio + `?mode=advanced` 26-mode workbench and offline CLI:
  - **Two-Tier Pre-Import Triage + In-Place Repair & Red-Highlighted `.review.xlsx` Export**: Single canonical decode/delimiter pipeline separates lossless auto-fixes (UTF-8 BOM, parenthesized negatives `($125.50)`, uniform currency codes, leading-zero & custom-mask SKU/barcode preservation, supplier banner-row auto-skip with exact physical Excel row numbers, Arabic-Indic `٠-٩` digits, invisible BiDi/zero-width strip, valid GS1 barcode & weight-unit cleanup) from fail-closed holds (`????`, unclosed-quote CSV structural corruption, mixed unmarked currencies, `Subtotal + Tax != Total`, VAT `< 0%` or `> 30%`, `<script>`/`onerror=` HTML, illegal URL handles, `6.92E+12` scientific notation, invalid GS1 Mod-10 check digits, formula-injection guards, variant collisions, below-cost / inverted discounts).
  - **Off-Main-Thread Worker Engine + Multi-Sheet `.xlsx`/BIFF8 `.xls` + `100,000`-Row Throughput**: Non-blocking Web Worker analysis with clean cancellation, byte-identical original `.xlsx` backup preservation, reversible OOXML control-character roundtrip, and `100,000`-row streaming (`74,206 rows/sec` core).
  - Verified with **1,533 Vitest tests**, **116,360 fixed-seed fuzz cases (`0` discarded)**, **`6.1 kB` raw / `2.8 kB` gzip** cold entry JS (`13/13` static SEO landings **`0 B` JS**), and **400 real Microsoft Edge E2E tests** (`0` console/outbound/i18n errors).
- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v4.5.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Minimalist trilingual commercial PDF studio (`العربية / English / 简体中文`) + `?mode=advanced` 14-mode Arabic AcroForm & offline CLI:
  - **15 Language-Isolated Commercial Templates + Real-Page Custom PDF Builder & Local Library**: Arabic/MENA (`5` + `10` MENA starter catalog incl. Appreciation Certificate `شهادة شكر وتقدير`), pure English (`5`), and pure Chinese (`5`, `CNY ¥` + RMB uppercase) with exact BigInt preview-to-PDF parity, empty optional field auto-hide, **`+ Custom Template`** real PDF `<canvas>` & keyboard box designer with persistent local storage + JSON export/import, mixed Arabic+CJK custom AcroForm filling, 3-state batch blank clearing (zero cross-person template bleed!), flattened zero-widget merged PDFs, and **optional 3-mode stamp** (`hidden` / `blank-slot` / uploaded PNG with white-BG removal & monotonic token safety, zero fake seals).
  - **Saudi GOSI & WPS Payroll Pre-Flight, Saudi EOSB Calculator (Art. 84/85, exact 5-year = `1/3` + net deductions parity), Nitaqat, 8-Currency `Tafqeet` & Offline Hijri Converter**: Exact integer-halala GOSI `SAR 45,000` cap, ISO 7064 Mod-97 Saudi IBAN & 10-digit National ID/Iqama checks (never leaking raw IBAN/ID into exported PDFs), and explicit non-official disclaimers.
  - Verified with **624 Vitest tests**, **107,171 fixed-seed fuzz cases (`0` discarded)**, **PyMuPDF 4× pixel/tofu checks (`0` clipping, `0` tofu, `0` orphan widgets on mixed AR+CJK rotated merges)**, **`6.0 kB` raw / `2.4 kB` gzip** cold entry JS (`-98.2%`; `9/9` static SEO landings **`0 B` JS**), **`9.93:1` WCAG AAA** primary button contrast, and **364 real Microsoft Edge E2E tests**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and Web Workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`, `00881`), custom SKU masks (`001-234`), unclosed CSV quotes, formula-injection cells, mixed unmarked currencies, scientific-notation barcodes, invalid IBAN/GS1 check digits, or pre-filled batch template blanks.
- **Cross-vendor adversarial verification**: Audited across model families and verified with **2,157 Vitest tests**, **223,531 combined fixed-seed fuzz cases (`0` discarded)**, **764 real Microsoft Edge desktop/mobile E2E tests**, **`22/22` `0 B` JS static landings**, `GATE-I18N-DEEP` untranslated-string audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، لإصلاح جداول استيراد المتاجر والمحاسبة وتعبئة نماذج ومستندات PDF بالعربية والإنجليزية والصينية — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'; worker-src 'self'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط. افتح الأداتين معًا من **[مركز أدوات SmartBio المحلية](https://www.smartbiocreator.top/tools/)**.

### ماذا تريد أن تحل الآن؟ (دليل الوصول في 5 ثوانٍ)

| المشكلة أو المهمة اليوم | الأداة المباشرة | رابط التشغيل المباشر (محلي 100% دون رفع ملفات) |
| --- | --- | --- |
| إصلاح أخطاء جداول المتاجر والمحاسبة في سلة وزد وشوبيفاي وWooCommerce وQuickBooks و1688 (العملات المختلطة، حساب الضريبة VAT، باركود GS1 و`6.92E+12`، مصفوفة المتغيرات، حماية حقن الصيغ، الأرقام الهندية `٠-٩`، وملفات `.xlsx`/`.xls` متعددة الأوراق) | **إصلاح أخطاء استيراد المنتجات** (`ImportMedic v4.6.0`) | [افتح الأداة](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [دليل سلة وزد](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) |
| تعبئة وإنشاء نماذج PDF بالعربية أو الإنجليزية أو الصينية (كشف راتب سعودي GOSI/WPS، شهادة شكر وتقدير، سندات، فواتير، مخالصات، أو بناء قالب من PDF مخصص وحفظه محليًا + دفعة Excel/CSV) | **تعبئة وإنشاء نماذج PDF** (`ArabiForm v4.5.0`) | [افتح الأداة](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [بناء قالب PDF مخصص](https://otiapois.github.io/arabiform/ar/arabic-custom-pdf-form-builder/) |
| حساب مكافأة نهاية الخدمة (المادتان 84 و85 مع الخصومات)، كشف راتب GOSI، شهادات شكر وتقدير، تفقيط المبالغ (8 عملات)، أو تحويل الهجري | **ArabiForm** (`v4.5.0`) | [حاسبة نهاية الخدمة](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [كشف راتب GOSI/WPS](https://otiapois.github.io/arabiform/ar/saudi-payroll-gosi-payslip-pdf/) · [شهادة شكر وتقدير](https://otiapois.github.io/arabiform/ar/arabic-appreciation-certificate-pdf/) |
| رفض كشف البنك في QuickBooks Online (`($125.50)` أو `Money In/Out` أو `03/04/2026`) أو دمج ومقارنة ملفات Excel/CSV (`00123 ≠ 123`) | **ImportMedic** (`v4.6.0`) | [فحص CSV لـ QBO](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [دمج الملفات](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [مقارنة جدولين](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| تدقيق النص البديل للصور وSEO مع ملف تراجع، أو فحص اتجاه النص العربي BiDi والطباعة في PDF | **الأداتان معًا** | [تدقيق النص البديل](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [فحص BiDi والطباعة](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

### المشاريع الرئيسية مفتوحة المصدر (مجانية · MIT)

- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v4.6.0` · **[التطبيق المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — واجهة إسقاط واحدة مبسّطة + وضع متقدّم (`?mode=advanced`) بـ 26 أداة وCLI ومحرك Web Worker لملفات `.xlsx/.xls/.csv/.tsv`:
  - **فرز ثنائي المستوى موحّد الفك + حماية حقن الصيغ + نسخة أصلية مطابقة للبايت + أداء 100,000 صف (`74,206 صف/ث`)**: يحفظ أقنعة SKU المخصّصة (`001-234`) وأرقام صفوف Excel الفعلية وتخطي صفوف المورد التمهيدية والأرقام الهندية `٠-٩`، ويُوقف صراحةً علامات الاقتباس غير المغلقة والعملات المختلطة وفروقات الضريبة والوسوم الخطرة (`<script>`) وباركود GS1 الخاطئ وأخطاء التسعير.
  - مُتحقّق منه عبر **1,533 اختبار وحدة**، و**116,360 عينة fuzz ببذرة ثابتة (`0` مستبعد)**، وحجم دخول أولي **`6.1 kB` خام / `2.8 kB` gzip** (`13/13` صفحة هبوط **`0 B` JS**)، و**400 اختبار Microsoft Edge حقيقي**.
- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v4.5.0` · **[التطبيق المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو مبسّط لتعبئة نماذج PDF بثلاث لغات معزولة (`العربية / English / 简体中文`) + وضع متقدّم (`?mode=advanced`) بـ 14 وضع CLI:
  - **15 قالبًا تجاريًا معزول اللغة + منشئ قوالب PDF مخصّص بمعاينة الصفحة الحقيقية وحفظ محلي (JSON)**: تطابق تام بين المعاينة والـ PDF في الخصومات والحسابات والهجري، ومطابقة أعمدة دقيقة تمنع تسرب قيم صف سابق عند ترك حقل فارغًا، ودمج PDF مسطّح بلا Widgets يتيمة مع دعم النصوص المختلطة العربية والصينية، وختم اختياري بثلاثة أوضاع دون أختام وهمية.
  - مُتحقّق منه عبر **624 اختبار وحدة**، و**107,171 عينة fuzz ببذرة ثابتة (`0` مستبعد)**، وفحص بكسلات **PyMuPDF بدقة 4× (`0` اقتصاص، `0` مربعات مفقودة، `0` Widgets يتيمة)**، وحجم دخول أولي **`6.0 kB` خام / `2.4 kB` gzip** (`9/9` صفحات هبوط **`0 B` JS**)، وتباين WCAG AAA **`9.93:1`**، و**364 اختبار Microsoft Edge حقيقي**.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的实用工具，面向跨境电商/财务表格报错修复以及中/英/阿三语商业单据 PDF 自动填表。所有处理都在用户本机完成，启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'; worker-src 'self'`），敏感客户资料与账单不离开设备。两款极简工具统一入口见 **[SmartBio 本地工具中心](https://www.smartbiocreator.top/tools/)**。

### 手头正遇到哪个问题？（5 秒直达路由）

| 你现在要解决的具体问题 | 对应在线工具 | 线上直达（浏览器本地运行，零上传） |
| --- | --- | --- |
| 修复商品与账务表导入报错（Shopify / Salla / Zid / WooCommerce / QuickBooks / 1688 供应商前导说明行、多币种与 VAT 算术核对、GS1 条码与 `6.92E+12`、变体冲突、隐藏 BiDi 字符/危险脚本、多工作表 `.xlsx`/`.xls`） | **表格导入报错修复**（`ImportMedic v4.6.0`） | [打开工具](https://www.smartbiocreator.top/tools/import-medic/) · [GitHub Pages](https://otiapois.github.io/import-medic/) · [Salla / Zid 指南](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) |
| 一键生成中/英/阿三语商业单据 PDF（报价单、收据、沙特 GOSI/WPS 工资单、荣誉证书/结业证书、沙特离职结算，或上传自己的 PDF 画框保存复用 + Excel/CSV 批量导出 PDF/ZIP） | **商业单据 PDF 自动填表**（`ArabiForm v4.5.0`） | [打开工具](https://www.smartbiocreator.top/tools/arabiform/) · [GitHub Pages](https://otiapois.github.io/arabiform/) · [自定义 PDF 模板指南](https://otiapois.github.io/arabiform/ar/arabic-custom-pdf-form-builder/) |
| 估算沙特终了服务金（含扣款净额一致）、沙特 GOSI 工资单、阿语荣誉证书、阿语金额大写（8 币种）或离线回历互转 | **ArabiForm**（`v4.5.0`） | [沙特 EOSB PDF](https://otiapois.github.io/arabiform/ar/saudi-end-of-service-calculator-pdf/) · [沙特 GOSI 工资单](https://otiapois.github.io/arabiform/ar/saudi-payroll-gosi-payslip-pdf/) · [阿语荣誉证书](https://otiapois.github.io/arabiform/ar/arabic-appreciation-certificate-pdf/) |
| QuickBooks Online 拒收银行 CSV（`($125.50)`、`Money In/Out`、`03/04/2026`），或合并/对比多份 Excel & CSV（`00123 ≠ 123`） | **ImportMedic**（`v4.6.0`） | [CSV → QBO 预检](https://otiapois.github.io/import-medic/import-csv-to-qbo/) · [多表合并](https://otiapois.github.io/import-medic/merge-excel-csv-files/) · [两表对比](https://otiapois.github.io/import-medic/compare-excel-csv-files/) |
| 批量体检商品图 Alt 文本 / SEO 并附回滚表，或排查阿语 PDF BiDi 断字与裁切 | **双工具组合** | [图片 Alt 体检](https://otiapois.github.io/import-medic/shopify-bulk-image-alt-text-csv/) · [BiDi 与印刷预检](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) |

### 核心开源项目（免费 · MIT）

- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v4.6.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 极简单拖放区 `.xlsx/.xls/.csv/.tsv` 表格导入报错修复工具 + `?mode=advanced` 26 模式高级工作台、后台 Web Worker 与离线 CLI：
  - **统一解码矩阵 + 两级体检分流 + 原字节 `.xlsx` 备份 + 10 万行本地吞吐（核心 `74,206 行/秒`）**：自动无损处理（UTF-8 BOM、括号负数 `($125.50)`、统一币种剥离、前导零与自定义格式 SKU 保护、跳过供应商前导说明行并精确保留 Excel 物理行号、阿印数字 `٠-٩` 转换、零宽/BiDi 控制符清理、有效 GS1 条码与重量单位清理），对不可逆缺损（未闭合引号跨行吞并、混合币种、小计+税≠合计、异常税率、危险 `<script>`/`onerror=` HTML、非法 URL Slug、公式注入、`6.92E+12` 科学计数法、GS1 校验位错误、变体冲突、折扣倒挂/亏本价）严格拦停，绝不瞎猜。
  - 已独立通过 **1,533 项单测**、**116,360 组固定种子模糊测试（`0` 丢弃）**、冷启动入口 JS **`6.1 kB` 原始 / `2.8 kB` gzip**（`13/13` 静态 SEO 落地页 **`0 B` JS**）与 **400 项真实 Microsoft Edge 端到端回归**。
- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v4.5.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 极简三语商业单据 PDF 自动填表工具（`العربية / English / 简体中文`）+ `?mode=advanced` 14 模式阿语 AcroForm 工作台与离线 CLI：
  - **15 套语言彻底隔离的商业模板 + 真页渲染自定义 PDF 模板库（本地保存 / JSON 迁移）**：预览与导出 PDF 在离职结算扣款、BigInt 发票舍入与离线回历上 1:1 严格一致；支持中阿混排自定义 PDF 填充、精确优先列匹配与三态留空清空（彻底杜绝上一人的模板值串页泄露）、展平零孤立 Widget 合并 PDF，以及 **三模式可选盖章**（隐藏 / 留空手盖 / 上传印章图自动去白底与令牌隔离、绝无假公章）。
  - **沙特 GOSI 社保与 WPS 薪资预检 + 终了服务金估算（精确满 5 年辞职 = `1/3`）+ Nitaqat 沙化率 + 8 币种 `Tafqeet` + 离线回历互转**：校验沙特 IBAN Mod-97 与 10 位身份证/居留号且绝不向 PDF 泄露原始账号。
  - 已独立通过 **624 项单测**、**107,171 组固定种子模糊测试（`0` 丢弃）**、**PyMuPDF 4× 像素与缺字检查（`0` 裁切、`0` 豆腐块、`0` 孤立 Widget）**、冷启动入口 JS **`6.0 kB` 原始 / `2.4 kB` gzip**（减重 **`-98.2%`**；`9/9` 静态 SEO 落地页 **`0 B` JS**）、主按钮 WCAG AAA **`9.93:1`** 对比度与 **364 项真实 Microsoft Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **跨模型对抗审计 + 遇到歧义直接拦下（Fail-Closed）**：双库已完成跨模型全库深度审查与闭环修复，合计 **2,157 项单测**、**223,531 组固定种子模糊测试（`0` 丢弃）**、**764 项真机 Edge 桌面/移动端回归**、**`22/22` `0 B` JS 静态落地页**、`GATE-I18N-DEEP` 深度未翻译清扫、4× PyMuPDF 像素检查与 GitHub Actions Linux CI 复验。
