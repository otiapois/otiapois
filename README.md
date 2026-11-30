# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload commercial utilities** for Arabic document workflows and e-commerce/accounting spreadsheet operations — engineered so sensitive client files never leave the user's device (`Content-Security-Policy: connect-src 'none'`). Browse both live tools in one place at **[SmartBio Local Tools](https://www.smartbiocreator.top/tools/)**.

## Flagship Open-Source Products

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.6.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Browser-local Arabic & Unicode AcroForm studio and offline 11-mode batch CLI (`studio / preflight / inspect-prepress / fill / packet / statement-pack / diff-template / diff-batch / extract / verify / merge-ledgers`):
  - **Fast Entry & Clean 3-Step Workbench (`+ More Tools`)**: Entry JS slimmed to **`247.9 kB` raw / `77.1 kB` gzip** (`0 B` idle JS on static EN/AR BiDi landing shells), with collapsible specialist tools, transparent One-Time Batch Pack options, and a verified real-benchmark comparison against `FillPDFfromCSV`, `PDFRally`, and `JustFill / AutoMailMerge`.
  - **Dual Pre-Export Health Check ("Check Before Export" / `--mode inspect-prepress`)**: Live TrimBox/BleedBox/Safe-Zone guides over rotated & scaled pages, 10-point Arabic-English Mixed-BiDi Guard, 1-click Safe Cleaner preserving digits/SKUs, and HarfBuzz Tashkeel diacritic integrity fallback.
  - **Cross-Batch Custody Ledger Consolidator (`--mode merge-ledgers`)**, **Grouped Bilingual Statement & Receipt Pack (`--mode statement-pack`)**, **Cross-OS Bilingual Archive Path Studio**, **Multi-Roster Lookup Joiner**, **True `DeviceGray` Monochrome Print (`21:1` contrast)**, **Bilingual Vector Approval Stamps**, **Batch PDF Diff**, **MENA/EU IBAN (Mod-97) Validator**, **Offline `.eml` Drafts & PII Redaction**, **A4 4-Up Imposition**, **Packet Assembler**, and **Visual Field Designer**.
  - **Live EN/AR Guides**: [Arabic PDF BiDi Preflight](https://otiapois.github.io/arabiform/arabic-pdf-bidi-preflight/) · [فحص النص العربي والطباعة](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) · [Arabic PDF Form Filler](https://otiapois.github.io/arabiform/arabic-pdf-form-filler/) · [دمج بيانات الجداول في PDF](https://otiapois.github.io/arabiform/ar/pdf-mail-merge/)
  - Verified with **413 Vitest tests**, **76,071 fixed-seed fuzz cases**, **4× PyMuPDF pixel checks (`97` fills, `0` clipping)**, **`247.9 kB` raw / `77.1 kB` gzip** entry JS, and **268 real Microsoft Edge E2E tests**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.6.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Browser-local CSV/XLSX repair & catalog operations suite and offline 21-mode CLI (`repair / price-diff / verify / promo / supplier-delta / migrate / inventory-sync / stock-transfer / cost-creep / purchase-order / categorize / wholesale-sheet / catalog-hygiene / reconcile-payouts / landed-cost / rma-reconcile / vat-audit / reorder-forecast / mena-preflight / order-picklist / supplier-map`):
  - **Cross-Border 1688/Chinese-to-Salla/Zid/Shopify Auto-Header Mapper & Offline Integer-Cent FX Converter (`--mode supplier-map`)**: Auto-maps bilingual/Chinese supplier headers (`货号 → SKU`, `价格 → Cost`), converts CNY/USD/EUR to SAR/AED/USD with exact integer-cent markup/rounding (zero live FX calls), preserves leading zeros (`00881`), and holds unmapped/duplicate rows fail-closed.
  - **Salla & Zid Arabic Catalog Pre-Flight, 5 MB Safe UTF-8 BOM Splitter & Printable Price-Change Fact-Check Card (`--mode mena-preflight`)**: Red/Yellow/Green plain-language triage with exact row conservation and bit-for-bit Rollback CSVs.
  - **Multi-Channel Order Fulfillment Pick-List Consolidator (`--mode order-picklist`)**, **Supplier Lead-Time & Safety-Stock Reorder Point Calculator**, **Multi-Region VAT/GST & Invoice Sequence Auditor (UK/UAE/KSA/EU/AU)**, **RMA Refund & Restock Reconciler**, **Multi-Warehouse Shopify Stock Transfer Planner (2–8 locations)**, **Landed-Cost Allocation (`0.00` penny drift)**, **Payout vs Bank Reconciliation**, **GS1 Mod-10 Barcode Auditor**, **Wholesale B2B 1–5 Tier Price Lists**, **6-Direction Catalog Migrator (`Shopify ↔ WooCommerce ↔ BigCommerce`)**, and **SHA-256 Custody Manifests**.
  - **Live EN/AR Guides**: [Salla & Zid CSV Import Fix](https://otiapois.github.io/import-medic/salla-zid-csv-import-fix/) · [فحص وإصلاح CSV لمتاجر سلة وزد](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) · [Supplier CSV to Salla/Zid](https://otiapois.github.io/import-medic/supplier-csv-to-salla-zid/) · [تحويل جداول الموردين لسلة وزد](https://otiapois.github.io/import-medic/ar/supplier-csv-to-salla-zid/) · [CSV Viewer & Validator](https://otiapois.github.io/import-medic/csv-viewer-and-validator/) · [Shopify & WooCommerce CSV Repair](https://otiapois.github.io/import-medic/shopify-woocommerce-csv-repair/)
  - Verified with **1,109 Vitest tests**, **75,860 fixed-seed fuzz cases**, **`254.0 kB` raw / `81.7 kB` gzip** entry JS, and **296 real Microsoft Edge E2E tests**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`, `00881`), ambiguous dates (`01/02/2026`), currency-suffixed text prices, unmapped supplier columns, hidden BiDi marks altering SKUs/amounts, archive path traversal (`../`), duplicate orders or 1-unit shortages, one-cent over-refunds or VAT mismatches, invoice sequence gaps/duplicates, invalid IBAN/GS1 check digits, or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is independently verified against golden fixtures, **75,000+ seeded fuzz cases**, offline CLI subprocess suites, real Microsoft Edge desktop/mobile E2E, WCAG AA contrast audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات تجارية مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، ومخصّصة لمعالجة مستندات PDF العربية وعمليات جداول التجارة الإلكترونية والمحاسبة — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط. تصفّح الأداتين معًا عبر **[مركز أدوات SmartBio المحلية](https://www.smartbiocreator.top/tools/)**.

### المشاريع الرئيسية مفتوحة المصدر

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.6.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو محلي لتعبئة نماذج PDF العربية ومتعددة اللغات مع أداة سطر أوامر دون اتصال بـ 11 وضعًا:
  - **واجهة 3 خطوات منظّمة وحجم دخول خفيف (`+ More Tools`)**: تقليص حجم JavaScript الأوّلي إلى **`247.9 kB` خام / `77.1 kB` gzip** (`0 B` على صفحتَي دليل فحص اتجاه النص)، مع جدول مقارنة فعلي موثّق أمام `FillPDFfromCSV` و`PDFRally` و`JustFill / AutoMailMerge`.
  - **فحص جاهزية التصدير المزدوج («افحص قبل التصدير» / `--mode inspect-prepress`)**: خطوط إرشاد لحد القص وامتداد الطباعة ومنطقة الأمان، و10 فحوص للنص العربي والإنجليزي المختلط مع منظّف آمن يحفظ الأرقام ورموز المنتجات، والتحقق من سلامة تشكيل HarfBuzz.
  - يشمل **دمج بيانات حيازة الدفعات (`merge-ledgers`)**، و**حزمة الكشوف المفصّلة باللغتين (`statement-pack`)**، و**استوديو مسارات الأرشيف عبر الأنظمة**، و**ربط جدول بحث ثانوي (`Lookup Joiner`)**، و**الطباعة أحادية اللون `DeviceGray`**، و**أختام الاعتماد المتجهة ثنائية اللغة**، و**مقارنة دفعات PDF**، و**التحقق من IBAN (`Mod-97`)**، و**مسودات `.eml` وحجب البيانات الحسّاسة**، وتخطيط **A4 بأربع بطاقات (`2×2`)**.
  - **الأدلة المباشرة**: [فحص النص العربي والطباعة](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) · [Arabic PDF BiDi Preflight](https://otiapois.github.io/arabiform/arabic-pdf-bidi-preflight/) · [دمج بيانات الجداول في PDF](https://otiapois.github.io/arabiform/ar/pdf-mail-merge/) · [Arabic PDF Form Filler](https://otiapois.github.io/arabiform/arabic-pdf-form-filler/)
  - مُتحقّق منه مستقلًا عبر **413 اختبار وحدة**، و**76,071 عينة fuzz ببذرة ثابتة**، وفحص بكسلات **PyMuPDF بدقة 4× (`97` نموذجًا، صفر اقتصاص)**، و**268 سيناريو فعلي على Microsoft Edge**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.6.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — حزمة محلية لإصلاح وتحديث ومراجعة جداول CSV وXLSX لمتاجر Salla وZid وShopify وWooCommerce وBigCommerce وAmazon وجداول المحاسبة، مع أداة CLI دون اتصال بـ 21 وضعًا:
  - **محوّل ومطابق أعمدة جداول المورّدين من 1688/الصين إلى سلة وزد وShopify مع تحويل العملات دون اتصال (`--mode supplier-map`)**: مطابقة تلقائية للأعمدة الصينية/ثنائية اللغة وحساب هوامش وتحويل `CNY/USD/EUR → SAR/AED/USD` بوحدات نقدية صحيحة دون أي اتصال خارجي مع حفظ الأصفار البادئة (`00881`).
  - **فحص كتالوجات سلة وزد (Salla & Zid) ومقسّم 5 ميجابايت الآمن وبطاقة مراجعة الأسعار (`--mode mena-preflight`)** مع تصنيف واضح أحمر/أصفر/أخضر وملف تراجع Rollback CSV مطابق للبايت الأصلي.
  - يشمل **مجمّع قوائم تجهيز طلبات القنوات المتعددة (`order-picklist`)**، و**حاسبة مهلة التوريد ومخزون الأمان (`reorder-forecast`)**، و**مدقّق تسلسل الفواتير ونسب VAT/GST (UK/UAE/KSA/EU/AU)**، و**مطابقة مرتجعات RMA**، و**نقل المخزون بين 2–8 مستودعات Shopify**، و**حاسبة التكلفة الواصلة بصفر انحراف**، و**مطابقة دفعات المنصات مع البنك**، وفحص باركود **GS1 Mod-10**، وقوائم أسعار الجملة B2B.
  - **الأدلة المباشرة**: [فحص وإصلاح CSV لمتاجر سلة وزد](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) · [Salla & Zid CSV Import Fix](https://otiapois.github.io/import-medic/salla-zid-csv-import-fix/) · [تحويل جداول الموردين لسلة وزد](https://otiapois.github.io/import-medic/ar/supplier-csv-to-salla-zid/) · [Supplier CSV to Salla/Zid](https://otiapois.github.io/import-medic/supplier-csv-to-salla-zid/) · [CSV Viewer & Validator](https://otiapois.github.io/import-medic/csv-viewer-and-validator/) · [Shopify & WooCommerce CSV Repair](https://otiapois.github.io/import-medic/shopify-woocommerce-csv-repair/)
  - مُتحقّق منه عبر **1,109 اختبارات وحدة**، و**75,860 عينة fuzz ببذرة ثابتة**، وحجم دخول **`254.0 kB` خام / `81.7 kB` gzip**، و**296 سيناريو فعلي على Microsoft Edge**.

### المبادئ الهندسية

- **عدم رفع ملفات قابل للتحقق**: معالجة كاملة على جهاز المستخدم بقيود CSP صارمة (`connect-src 'none'`) وخطوط وWeb Workers مضمّنة محليًا مع توكيد `0` طلبات خارجية في اختبارات المتصفح.
- **إيقاف آمن عند الغموض (Fail-Closed)**: لا تعديل صامتًا للأصفار البادئة أو الأسعار النصية بالعملة أو الأعمدة غير المربوطة أو التواريخ الملتبسة أو رموز الاتجاه الخفية أو مسارات الاجتياز `../` أو تكرار الطلبات ونقص المخزون أو فجوات تسلسل الفواتير أو فروقات سنت واحد في الضريبة والاسترداد أو أرقام IBAN/GS1 غير الصالحة.
- **تحقق مستقل في بيئة حقيقية**: كل إصدار يُفحص بعينات مرجعية، وأكثر من **75,000 عينة fuzz ببذرة ثابتة**، واختبارات CLI حقيقية، وتشغيل فعلي على Microsoft Edge لسطح المكتب والجوال، وفحص تباين WCAG AA.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的商用工具，面向阿拉伯语文档批处理以及跨境电商/财务表格运营场景。所有计算都在用户本机完成，页面启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'`），敏感客户资料与账单文件不经过任何外部服务器。两款工具的统一在线入口见 **[SmartBio 本地工具中心](https://www.smartbiocreator.top/tools/)**。

### 核心开源项目

- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v3.6.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 本地阿拉伯语及多语言 PDF 表单批处理工作台与 11 模式离线命令行工具（`studio / preflight / inspect-prepress / fill / packet / statement-pack / diff-template / diff-batch / extract / verify / merge-ledgers`）：
  - **首屏轻量化与减噪三步工作台（`+ More Tools`）**：入口 JS 瘦身至 **`247.9 kB` 原始 / `77.1 kB` gzip**（英/阿 BiDi 落地页 `0 B` 空闲 JS），配套可折叠专业工具栏、一次性批处理包方案及基于同一合成样本的实测竞品失败对照（`FillPDFfromCSV`、`PDFRally`、`JustFill / AutoMailMerge`）。
  - **导出前双项体检（Check Before Export / `--mode inspect-prepress`）**：在旋转与缩放页面实时叠加 TrimBox/BleedBox/安全区虚线，内置阿英混排 10 项体检、一键安全清理（保留所有数字与 SKU）及 HarfBuzz 阿语附标完整性校验回退。
  - 内置 **跨批次交接总账汇总器（`merge-ledgers`）**、**分项双语对账单包（`statement-pack`）**、**跨系统嵌套目录路径工作台**、**双表离线关联查询（Lookup Joiner）**、**真 `DeviceGray` 黑白单色 PDF 导出（`21:1` 对比度）**、**英阿双语矢量审批印章库**、**批次 PDF 差异对比**、**中东/欧盟 IBAN（Mod-97）校验**、**离线 `.eml` 邮件草稿与脱敏审阅**、**商业印厂 A4 四拼一拼版**、多模板组包与可视化建表。
  - **中东/英文实战指南**：[Arabic PDF BiDi Preflight](https://otiapois.github.io/arabiform/arabic-pdf-bidi-preflight/) · [فحص النص العربي والطباعة](https://otiapois.github.io/arabiform/ar/arabic-pdf-bidi-preflight/) · [Arabic PDF Form Filler](https://otiapois.github.io/arabiform/arabic-pdf-form-filler/) · [دمج بيانات الجداول في PDF](https://otiapois.github.io/arabiform/ar/pdf-mail-merge/)
  - 已独立通过 **413 项单测**、**76,071 组固定种子模糊测试**、**PyMuPDF 4× 像素检查（`97` 表单零裁切）**与 **268 项真实 Microsoft Edge 桌面/手机回归**。
- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v3.6.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 跨境电商（Salla / Zid / Shopify / WooCommerce / BigCommerce / Amazon）与财务记账表格的本地修复、改价回滚与对账套件，配套 21 模式离线命令行工具：
  - **1688/中文供应商表转 Salla/Zid/Shopify 自动表头映射与离线整数分汇率换算（`--mode supplier-map`）**：自动识别中文/双语供应商列（`货号 → SKU` 等），支持 `CNY/USD/EUR → SAR/AED/USD` 纯离线整数分汇率与定价取整，完整保留前导零（`00881`），未映射列或重复 SKU 严格阻断。
  - **Salla & Zid 阿拉伯语商品表导入前体检、5 MB 安全拆分与单页可打印改价核对卡（`--mode mena-preflight`）**：红黄绿三色通俗分级，输出保行 UTF-8 BOM 拆分文件与逐字节可回滚 CSV。
  - 支持 **多渠道统一拣货单汇总（`order-picklist`）**、**供应商交期与安全库存补货点计算器（`reorder-forecast`）**、**多地区 VAT/GST 与发票连续编号审计（UK/UAE/KSA/EU/AU）**、**退货 RMA 核对**、**Shopify 2–8 仓多仓调拨**、**集装箱到岸成本分摊（零分钱偏差）**、**回款与银行流水对账**、**GS1 Mod-10 条码体检**、**1–5 阶 B2B 批发价目表**与六向跨平台迁移。
  - **中东/英文实战指南**：[Salla & Zid CSV Import Fix](https://otiapois.github.io/import-medic/salla-zid-csv-import-fix/) · [فحص وإصلاح CSV لمتاجر سلة وزد](https://otiapois.github.io/import-medic/ar/salla-zid-csv-import-fix/) · [Supplier CSV to Salla/Zid](https://otiapois.github.io/import-medic/supplier-csv-to-salla-zid/) · [تحويل جداول الموردين لسلة وزد](https://otiapois.github.io/import-medic/ar/supplier-csv-to-salla-zid/) · [CSV Viewer & Validator](https://otiapois.github.io/import-medic/csv-viewer-and-validator/) · [Shopify & WooCommerce CSV Repair](https://otiapois.github.io/import-medic/shopify-woocommerce-csv-repair/)
  - 已独立通过 **1,109 项单测**、**75,860 组固定种子模糊测试**、首屏 JS **`254.0 kB` 原始 / `81.7 kB` gzip** 与 **296 项真实 Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改带币种文字价格或歧义日期、擅自猜测未映射供应商列、放行隐藏双向控制符污染、目录穿越 `../`、重复订单或 1 件缺货、发票缺号/重号或 1 分钱税额/退款误差、放行非法 IBAN/条码校验位或敏感字段泄露。
- **真实环境独立验收**：每个正式版本均经过 75,000+ 固定种子模糊测试、离线 CLI 子进程实测、真机 Edge 桌面/移动端验收、WCAG AA 对比度检查与 GitHub Actions Linux CI 复验。
