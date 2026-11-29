# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload commercial utilities** for Arabic document workflows and e-commerce/accounting spreadsheet operations — engineered so sensitive client files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Flagship Open-Source Products

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.4.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Browser-local Arabic & Unicode AcroForm studio and offline 10-mode batch CLI (`studio / preflight / inspect-prepress / fill / packet / statement-pack / diff-template / diff-batch / extract / verify`): **Dual Pre-Export Health Check ("Check Before Export": Print Safety Trim/Bleed/Safe-Zone guides over rotated & scaled pages + 10-Point Arabic-English Mixed-Bidi Guard, 1-Click Safe Cleaner preserving digits/SKUs, HarfBuzz Tashkeel diacritic integrity fallback & CLI `--mode inspect-prepress --strict-prepress --clean-bidi`)**, **Grouped Bilingual Statement & Receipt Pack (1–40 line items per document, exact integer-cent totals, repeated bilingual A4 continuation headers & optional `DeviceGray`)**, **Cross-OS Bilingual Filename & Folder Archive Path Studio (up to 4 nested folder levels, Preserve-Arabic or ASCII-safe, Windows reserved-name & collision guards, v16 presets)**, **Zero-Friction First-Screen Guided UX (6-goal picker, 3-step guide, 1-click UTF-8 BOM starter CSV)**, **Multi-Roster Relational Lookup Joiner**, **Print-Ready Grayscale Proofing & `DeviceGray` Export (`21:1` contrast)**, **Bilingual Vector Approval Stamp Library (HarfBuzz + JSON v1)**, **Batch PDF Diff & Delta Reprint Auditor**, **Strict MENA/EU IBAN (Mod-97) & Schema Validator**, **Offline `.eml` Email Draft Pack & PII Redacted Review**, **A4 4-Up Imposition & Preflight Certificate**, **Template Version Diff**, **Zero-Eval Conditional Rules**, **Multi-Template Packet Assembler**, and **Visual Flat-PDF Field Designer**. Verified with **400 Vitest tests**, **73,471 deterministic fuzz cases**, **4× PyMuPDF pixel checks (`97` fills, `0` clipping)**, **`257.5 kB` raw / `80.0 kB` gzip** entry JS, and **256 Microsoft Edge E2E scenarios**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.4.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Browser-local CSV/XLSX repair & catalog operations suite and offline 20-mode CLI (`repair / price-diff / verify / promo / supplier-delta / migrate / inventory-sync / stock-transfer / cost-creep / purchase-order / categorize / wholesale-sheet / catalog-hygiene / reconcile-payouts / landed-cost / rma-reconcile / vat-audit / reorder-forecast / mena-preflight / order-picklist`): **Multi-Channel Order Fulfillment Pick-List Consolidator (Shopify + WooCommerce + Salla/Amazon unified bin-sorted pick list, fail-closed shortage & duplicate-order shields, opt-in partial pick, offline printable Warehouse Pick Sheet HTML & 6-file SHA-256 custody)**, **Salla & Zid Arabic Catalog Pre-Flight, 5 MB Safe UTF-8 BOM Splitter & Single-Page Printable Price-Change Fact-Check Card (Red/Yellow/Green plain-language triage, exact row conservation & Rollback CSV)**, **Supplier Lead-Time & Safety-Stock Reorder Point Calculator**, **Zero-Friction First-Screen Guided UX (4-goal picker, 3-step progress bar & 1-click demo/sample intake)**, **Multi-Region VAT/GST & Invoice Sequence Auditor (UK/UAE/KSA/EU/AU)**, **Customer Returns (RMA) Reconciler**, **Multi-Warehouse Shopify Stock Transfer Planner (2–8 locations)**, **Landed-Cost Freight & Duty Allocation (`0.00` penny drift)**, **Month-End Payout vs Bank Reconciliation**, **Catalog Deduplicator & GS1 Mod-10 Barcode Auditor**, **Wholesale B2B 1–5 Tier Price-List Generator**, **Bookkeeper Auto-Categorization & Inclusive VAT/GST Splitter**, **Reorder-Point Split Purchase Orders**, **Amazon Price Corridor Adapter**, **Supplier Cost-Creep Watchlist**, **Nested Bundle/Kit BOM Rollup**, **6-Direction Catalog Migrator (`Shopify ↔ WooCommerce ↔ BigCommerce`)**, 50,000-row Web Worker scale, bit-for-bit Rollback CSVs, and SHA-256 custody manifests. Verified with **1,071 Vitest tests**, **73,310 deterministic fuzz cases**, and **278 Microsoft Edge E2E scenarios**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), currency-suffixed text prices, hidden BiDi marks altering SKUs/amounts, archive path traversal (`../`), same-document currency conflicts, duplicate orders or 1-unit warehouse shortages, one-cent over-refunds or VAT/balance mismatches, invoice sequence gaps/duplicates, damaged returns into live stock, invalid IBAN/GS1 check digits, MAP/margin floor breaches, CR/LF email header injections, redacted PII leaks, or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is independently verified against golden fixtures, **73,000+ seeded fuzz cases**, offline CLI subprocess suites, real Microsoft Edge desktop/mobile E2E, WCAG AA contrast audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات تجارية مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، ومخصّصة لمعالجة مستندات PDF العربية وعمليات جداول التجارة الإلكترونية والمحاسبة — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط.

### المشاريع الرئيسية مفتوحة المصدر

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.4.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو محلي لتعبئة نماذج PDF العربية ومتعددة اللغات مع أداة سطر أوامر دون اتصال بـ 10 أوضاع:
  - **فحص جاهزية التصدير المزدوج («افحص قبل التصدير» / `--mode inspect-prepress`)**: خطوط إرشاد لحد القص وامتداد الطباعة ومنطقة الأمان على الصفحات المدوّرة والمكبّرة، و10 فحوص للنص العربي والإنجليزي المختلط مع منظّف آمن بنقرة واحدة يحافظ على الأرقام ورموز المنتجات، والتحقق من سلامة تشكيل HarfBuzz.
  - **حزمة كشوف الحساب والإيصالات المفصّلة باللغتين (`statement-pack`)**، و**استوديو مسارات الأرشيف عبر الأنظمة** (حتى 4 مستويات مجلدات، إعدادات v16)، و**تجربة بدء مباشر من الشاشة الأولى** (منتقي من 6 مهام، شريط إرشادي من 3 خطوات، وملف CSV عربي اصطناعي بنقرة واحدة).
  - يشمل **ربط جدول بحث ثانوي (`Lookup Joiner`) دون فقدان الأصفار البادئة**، **الطباعة أحادية اللون DeviceGray**، **مكتبة أختام الاعتماد المتجهة ثنائية اللغة (HarfBuzz + JSON v1)**، **مقارنة دفعات PDF**، **التحقق من IBAN (`Mod-97`)**، **مسودات البريد `.eml` وحجب البيانات الحسّاسة**، وتخطيط **A4 بأربع بطاقات (`2×2`)** مع شهادة ما قبل الطباعة.
  - مُتحقّق منه مستقلًا عبر **400 اختبار وحدة**، و**73,471 عينة fuzz حتمية**، وفحص بكسلات **PyMuPDF بدقة 4× (`97` نموذجًا، صفر اقتصاص)**، وحجم دخول **`257.5 kB` خام / `80.0 kB` gzip**، و**256 سيناريو على Microsoft Edge**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.4.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — حزمة محلية لإصلاح وتحديث ومراجعة جداول CSV وXLSX لمتاجر Salla وZid وShopify وWooCommerce وBigCommerce وAmazon وجداول المحاسبة، مع أداة CLI دون اتصال بـ 20 وضعًا:
  - **مجمّع قوائم تجهيز طلبات القنوات المتعددة (`order-picklist`)**: توحيد طلبات Shopify وWooCommerce وSalla/Amazon في قائمة التقاط مرتّبة حسب الرف، مع إيقاف آمن عند نقص المخزون أو تكرار الطلبات، وتقرير تجهيز HTML للطباعة دون اتصال مع بصمات SHA-256.
  - **فحص كتالوجات سلة وزد (Salla & Zid) ومقسّم 5 ميجابايت وبطاقة مراجعة الأسعار (`mena-preflight`)**، و**حاسبة مهلة التوريد ومخزون الأمان (`reorder-forecast`)**، و**تجربة بدء مباشر من الشاشة الأولى** (منتقي من 4 مهام، شريط تقدّم من 3 خطوات، وتحميل المثال بنقرة واحدة).
  - يشمل **مدقّق تسلسل الفواتير ونسب VAT/GST (UK/UAE/KSA/EU/AU)**، **مطابقة مرتجعات RMA**، **نقل المخزون بين 2–8 مستودعات Shopify**، **حاسبة التكلفة الواصلة بصفر انحراف**، **مطابقة دفعات المنصات مع البنك**، **فحص الكتالوج وأرقام GS1 Mod-10**، **قوائم أسعار الجملة B2B**، التصنيف المحاسبي التلقائي، أوامر الشراء المقسّمة، وتكلفة الحزم (BOM).
  - مُتحقّق منه عبر **1,071 اختبار وحدة**، و**73,310 عينة fuzz**، و**278 سيناريو على Microsoft Edge**.

### المبادئ الهندسية

- **عدم رفع ملفات قابل للتحقق**: معالجة كاملة على جهاز المستخدم بقيود CSP صارمة (`connect-src 'none'`) وخطوط وWeb Workers مضمّنة محليًا مع توكيد `0` طلبات خارجية في اختبارات المتصفح.
- **إيقاف آمن عند الغموض (Fail-Closed)**: لا تعديل صامتًا للأصفار البادئة أو الأسعار النصية بالعملة أو التواريخ الملتبسة أو رموز الاتجاه الخفية أو مسارات الاجتياز `../` أو تعارض العملات أو تكرار الطلبات ونقص المخزون أو فجوات تسلسل الفواتير أو فروقات سنت واحد في الضريبة والاسترداد أو أرقام IBAN/GS1 غير الصالحة.
- **تحقق مستقل في بيئة حقيقية**: كل إصدار يُفحص بعينات مرجعية، وأكثر من **73,000 عينة fuzz ببذرة ثابتة**، واختبارات CLI حقيقية، وتشغيل فعلي على Microsoft Edge لسطح المكتب والجوال، وفحص تباين WCAG AA.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的商用工具，面向阿拉伯语文档批处理以及跨境电商/财务表格运营场景。所有计算都在用户本机完成，页面启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'`），敏感客户资料与账单文件不经过任何外部服务器。

### 核心开源项目

- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v3.4.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 本地阿拉伯语及多语言 PDF 表单批处理工作台与 10 模式离线命令行工具（`studio / preflight / inspect-prepress / fill / packet / statement-pack / diff-template / diff-batch / extract / verify`）：
  - **导出前双项体检（Check Before Export / `--mode inspect-prepress`）**：实时叠加裁切线（TrimBox）、出血线（BleedBox）与可调安全区虚线标尺，内置阿英混排 10 项体检、一键安全清理（清除隐藏双向控制符并隔离混排编码，绝不改动数字与 SKU）及 HarfBuzz 阿拉伯语附标完整性校验回退。
  - **分项双语对账单与收据包（`statement-pack`）**、**跨平台双语文件名与嵌套目录路径工作台**（最多 4 层目录、v16 预设）及 **首屏零门槛引导体验**（6 项任务直达、3 步引导、一键合成阿语入门 CSV）。
  - 内置 **双表离线关联查询（Lookup Joiner，保留前导零与双源 SHA-256 存证）**、**真 `DeviceGray` 黑白单色 PDF 导出（`21:1` 对比度）**、**英阿双语矢量审批印章库（HarfBuzz + JSON v1）**、**批次 PDF 差异对比与增量重印包**、**中东/欧盟 IBAN（Mod-97）校验**、**离线 `.eml` 邮件草稿与脱敏审阅**、**商业印厂 A4 四拼一（`2×2`）拼版与印前证书**、模板版本迁移、可视化建表与 SHA-256 验真。
  - 已独立通过 **400 项单测**、**73,471 组确定性模糊测试**、**PyMuPDF 4× 像素检查（`97` 表单零裁切）**、首屏 JS **`257.5 kB` 原始 / `80.0 kB` gzip** 与 **256 项真实 Microsoft Edge 桌面/手机回归**。
- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v3.4.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 跨境电商（Salla / Zid / Shopify / WooCommerce / BigCommerce / Amazon）与财务记账表格的本地修复、改价回滚与对账套件，配套 20 模式离线命令行工具：
  - **多渠道履约统一拣货单汇总器（`order-picklist`）**：合并 Shopify / WooCommerce / Salla / Amazon 订单生成按库位排序的统一拣货单，默认遇 1 件缺货或重复订单安全拦截（支持显式开启部分拣货），输出可离线打印的仓库拣货单 HTML 与 6 文件 SHA-256 交接清单。
  - **Salla & Zid 阿拉伯语商品表导入前体检、5 MB 安全拆分与单页可打印改价核对卡（`mena-preflight`）**、**供应商交期与安全库存补货点计算器（`reorder-forecast`）**及 **首屏零门槛引导体验**（4 项任务直达、3 步进度条与一键演示/示例模板）。
  - 支持 **多地区 VAT/GST 税率与发票连续编号审计（UK/UAE/KSA/EU/AU）**、**客户退货 RMA 退款与入库核对**、**Shopify 2–8 仓多仓库存调拨规划**、**集装箱到岸成本分摊（零分钱偏差）**、**月末回款与银行流水对账**、**商品目录去重与 GS1 Mod-10 条码体检**、**1–5 阶 B2B 批发价目表**、记账自动分类、多供应商采购拆单、套装 BOM 与跨平台六向迁移。
  - 已独立通过 **1,071 项单测**、**73,310 组确定性模糊测试**与 **278 项真实 Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改带币种文字价格或歧义日期、放行隐藏双向控制符污染、目录穿越 `../`、同单币种冲突、重复订单或 1 件缺货、发票缺号/重号或 1 分钱税额/退款误差、把破损退货误入在售库存、放行非法 IBAN/条码校验位或敏感字段泄露。
- **真实环境独立验收**：每个正式版本均经过 73,000+ 固定种子模糊测试、离线 CLI 子进程实测、真机 Edge 桌面/移动端验收、WCAG AA 对比度检查与 GitHub Actions Linux CI 复验。
