# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload commercial utilities** for Arabic document workflows and e-commerce/accounting spreadsheet operations — engineered so sensitive client files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Flagship Open-Source Products

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.3.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Browser-local Arabic & Unicode AcroForm studio and offline 9-mode batch CLI (`studio / preflight / fill / packet / statement-pack / diff-template / diff-batch / extract / verify`): **Grouped Bilingual Statement & Receipt Pack (exact integer-cent totals for 1–40 line items per document, repeated bilingual A4 continuation headers & dual EN/AR page footers, 1-click synthetic demo, optional `DeviceGray` monochrome output, fail-closed currency/metadata guards & CLI `--mode statement-pack`)**, **Cross-OS Bilingual Filename & Folder Archive Path Studio (up to 4 nested folder levels, Preserve-Arabic or ASCII-safe transliteration, Windows reserved-name & collision guards, v16 presets & traversal blocks)**, **Zero-Friction First-Screen Guided UX (6-goal job picker, live 3-step fill guide, 1-click UTF-8 BOM starter CSV & plain-language glossary)**, **Multi-Roster Relational Lookup Joiner (CSV/XLSX exact-key leading-zero-safe joins & dual-source SHA-256 custody)**, **Print-Ready Grayscale Proofing & True PDF `DeviceGray` Monochrome Export (`21:1` contrast)**, **Bilingual Vector Approval Stamp Library (HarfBuzz EN+AR seals & JSON v1 presets)**, **Batch PDF Fill Diff & Delta-Only Reprint Pack Auditor**, **Strict MENA/EU IBAN (ISO 13616 Mod-97) & Roster Schema Validator**, **Offline RFC 5322 `.eml` Email Draft Pack & PII Redacted Review Mode**, **Commercial Print-Shop A4 4-Up (`2×2`) Imposition & 1-Page Bilingual Preflight Certificate**, **Template Version Diff & Preset Migrator**, **Zero-Eval Conditional Rules**, **Multi-Template Packet Assembler**, **Visual Flat-PDF Field Designer**, and true glyph ink-bounds preflight preserving harakat & BiDi. Verified with **391 Vitest tests**, **70,946 deterministic fuzz cases**, **4× PyMuPDF pixel checks (`0` clipping)**, **`256.5 kB` raw / `79.7 kB` gzip** entry JS, and **250 Microsoft Edge E2E scenarios**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.3.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Browser-local CSV/XLSX repair & catalog operations suite and offline 19-mode CLI (`repair / price-diff / verify / promo / supplier-delta / migrate / inventory-sync / stock-transfer / cost-creep / purchase-order / categorize / wholesale-sheet / catalog-hygiene / reconcile-payouts / landed-cost / rma-reconcile / vat-audit / reorder-forecast / mena-preflight`): **Salla & Zid Arabic Catalog Pre-Flight, 5 MB Safe UTF-8 BOM Splitter & Single-Page Printable Price-Change Fact-Check Card (Red/Yellow/Green plain-language triage, zero silent guessing on currency-text prices, mangled dates or variant conflicts, exact row conservation & Rollback CSV)**, **Supplier Lead-Time & Safety-Stock Reorder Point Calculator (per-SKU velocity, stockout risk bands, printable Forecast Plan HTML & Split PO Pack handoff)**, **Zero-Friction First-Screen Guided UX (4-goal job picker, 3-step progress bar & 1-click live demo/sample CSV intake)**, **Multi-Region VAT/GST Rate & Invoice Sequence Gap/Duplicate Auditor (UK/UAE/KSA/EU/AU)**, **Customer Returns (RMA) Refund & Restock Reconciler**, **Multi-Warehouse Shopify Stock Transfer & Rebalancing Planner (2–8 locations)**, **Landed-Cost Freight, Insurance & Customs Duty Allocation (`0.00` penny drift)**, **Month-End Payout vs Bank Reconciliation**, **Catalog Deduplicator & GS1 Mod-10 Barcode Hygiene Auditor**, **Wholesale B2B 1–5 Tier Price-List Generator**, **Bookkeeper Auto-Categorization & Inclusive VAT/GST Splitter**, **Reorder-Point Split Purchase Orders**, **Amazon Price Corridor Adapter**, **Supplier Cost-Creep Watchlist**, **Nested Bundle/Kit BOM Rollup**, **6-Direction Catalog Migrator (`Shopify ↔ WooCommerce ↔ BigCommerce`)**, 50,000-row Web Worker scale, bit-for-bit Rollback CSVs, and SHA-256 custody manifests. Verified with **1,056 Vitest tests**, **70,760 deterministic fuzz cases**, and **270 Microsoft Edge E2E scenarios**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), currency-suffixed text prices, archive path traversal (`../`), same-document currency conflicts, one-cent over-refunds or VAT/balance mismatches, invoice sequence gaps/duplicates, damaged returns into live stock, invalid IBAN/GS1 check digits, MAP/margin floor breaches, CR/LF email header injections, redacted PII leaks, or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is independently verified against golden fixtures, **70,000+ seeded fuzz cases**, offline CLI subprocess suites, real Microsoft Edge desktop/mobile E2E, WCAG AA contrast audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات تجارية مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، ومخصّصة لمعالجة مستندات PDF العربية وعمليات جداول التجارة الإلكترونية والمحاسبة — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط.

### المشاريع الرئيسية مفتوحة المصدر

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.3.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو محلي لتعبئة نماذج PDF العربية ومتعددة اللغات مع أداة سطر أوامر دون اتصال بـ 9 أوضاع:
  - **حزمة كشوف الحساب والإيصالات المفصّلة باللغتين (`statement-pack`)**: تجميع 1–40 بندًا من جداول CSV أو Excel حسب رقم المستند، وحساب المجاميع بوحدات نقدية صغرى صحيحة، وصفحات A4 مستكملة بترويسات مكرّرة وتذييل أرقام الصفحات باللغتين، مع خيار `DeviceGray` وإيقاف كامل الحزمة عند تعارض العملة أو البيانات.
  - **استوديو مسارات الأرشيف وأسماء الملفات عبر الأنظمة** (حتى 4 مستويات مجلدات، إبقاء العربية أو ASCII آمن، حماية أسماء Windows المحجوزة والتعارضات، إعدادات v16) و**تجربة بدء مباشر من الشاشة الأولى** (منتقي من 6 مهام، شريط إرشادي من 3 خطوات، وملف CSV عربي اصطناعي بنقرة واحدة).
  - يشمل **ربط جدول بحث ثانوي (`Lookup Joiner`) دون فقدان الأصفار البادئة**، **الطباعة أحادية اللون DeviceGray**، **مكتبة أختام الاعتماد المتجهة ثنائية اللغة (HarfBuzz + JSON v1)**، **مقارنة دفعات PDF وإعادة طباعة الصفحات المتغيّرة فقط**، **التحقق من IBAN (`ISO 13616 Mod-97`)**، **مسودات البريد `.eml` وحجب البيانات الحسّاسة**، وتخطيط **A4 بأربع بطاقات في الورقة (`2×2`)** مع شهادة ما قبل الطباعة.
  - مُتحقّق منه مستقلًا عبر **391 اختبار وحدة**، و**70,946 عينة fuzz حتمية**، وفحص بكسلات **PyMuPDF بدقة 4× (صفر اقتصاص)**، وحجم دخول **`256.5 kB` خام / `79.7 kB` gzip**، و**250 سيناريو على Microsoft Edge**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.3.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — حزمة محلية لإصلاح وتحديث ومراجعة جداول CSV وXLSX لمتاجر Salla وZid وShopify وWooCommerce وBigCommerce وAmazon وجداول المحاسبة، مع أداة CLI دون اتصال بـ 19 وضعًا:
  - **فحص كتالوجات سلة وزد (Salla & Zid) قبل الاستيراد ومقسّم الملفات الآمن دون 5 ميجابايت وبطاقة مراجعة تغيير الأسعار القابلة للطباعة (`mena-preflight`)**: تصنيف إشارة مرور واضح (أحمر/أصفر/أخضر) دون تخمين صامت للأسعار النصية أو التواريخ المشوّهة أو تعارض الخيارات، مع تقسيم UTF-8 BOM محافظ على الصفوف وملف تراجع Rollback CSV.
  - **حاسبة مهلة التوريد ومخزون الأمان ونقطة إعادة الطلب (`reorder-forecast`)** و**تجربة بدء مباشر من الشاشة الأولى** (منتقي من 4 مهام، شريط تقدّم من 3 خطوات، وتحميل المثال التجريبي أو قالب CSV بنقرة واحدة).
  - يشمل **مدقّق تسلسل الفواتير ونسب ضريبة القيمة المضافة VAT/GST (UK/UAE/KSA/EU/AU)**، **مطابقة مرتجعات RMA**، **مخطّط نقل المخزون بين 2–8 مستودعات Shopify**، **حاسبة التكلفة الواصلة للشحن والجمارك بصفر انحراف**، **مطابقة دفعات المنصات مع البنك**، **فحص الكتالوج وأرقام GS1 Mod-10**، **قوائم أسعار الجملة B2B**، التصنيف المحاسبي التلقائي، أوامر الشراء المقسّمة، وتكلفة الحزم (BOM).
  - مُتحقّق منه عبر **1,056 اختبار وحدة**، و**70,760 عينة fuzz**، و**270 سيناريو على Microsoft Edge**.

### المبادئ الهندسية

- **عدم رفع ملفات قابل للتحقق**: معالجة كاملة على جهاز المستخدم بقيود CSP صارمة (`connect-src 'none'`) وخطوط وWeb Workers مضمّنة محليًا مع توكيد `0` طلبات خارجية في اختبارات المتصفح.
- **إيقاف آمن عند الغموض (Fail-Closed)**: لا تعديل صامتًا للأصفار البادئة أو الأسعار النصية بالعملة أو التواريخ الملتبسة أو مسارات الاجتياز `../` أو تعارض العملات في المستند الواحد أو فجوات تسلسل الفواتير أو فروقات سنت واحد في الضريبة والاسترداد أو أرقام IBAN/GS1 غير الصالحة.
- **تحقق مستقل في بيئة حقيقية**: كل إصدار يُفحص بعينات مرجعية، وأكثر من **70,000 عينة fuzz ببذرة ثابتة**، واختبارات CLI حقيقية، وتشغيل فعلي على Microsoft Edge لسطح المكتب والجوال، وفحص تباين WCAG AA.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的商用工具，面向阿拉伯语文档批处理以及跨境电商/财务表格运营场景。所有计算都在用户本机完成，页面启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'`），敏感客户资料与账单文件不经过任何外部服务器。

### 核心开源项目

- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v3.3.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 本地阿拉伯语及多语言 PDF 表单批处理工作台与 9 模式离线命令行工具（`studio / preflight / fill / packet / statement-pack / diff-template / diff-batch / extract / verify`）：
  - **分项双语对账单与收据包（Itemized Statement Pack / `--mode statement-pack`）**：按精确 `Document ID` 将 CSV/Excel 1–40 条明细分组生成英阿双语 A4 对账单，整数分精确汇总小计/税额/总计，支持续页重复双语表头、英阿双侧页码、`DeviceGray` 黑白导出，同单币种/抬头冲突或非法金额整批零写入阻断。
  - **跨平台双语文件名与嵌套目录路径工作台**（最多 4 层目录模板、保留阿语或 ASCII 转写、Windows 保留名与重名冲突拦截、v16 预设与穿越阻断）及 **首屏零门槛引导体验**（6 项任务直达、3 步引导、一键合成阿语入门 CSV 与术语说明）。
  - 内置 **双表离线关联查询（Lookup Joiner，保留前导零与双源 SHA-256 存证）**、**真 `DeviceGray` 黑白单色 PDF 导出（`21:1` 对比度）**、**英阿双语矢量审批印章库（HarfBuzz + JSON v1）**、**批次 PDF 差异对比与增量重印包**、**中东/欧盟 IBAN（Mod-97）校验**、**离线 `.eml` 邮件草稿与脱敏审阅**、**商业印厂 A4 四拼一（`2×2`）拼版与印前证书**、模板版本迁移、可视化建表与 SHA-256 验真。
  - 已独立通过 **391 项单测**、**70,946 组确定性模糊测试**、**PyMuPDF 4× 像素检查（零裁切）**、首屏 JS **`256.5 kB` 原始 / `79.7 kB` gzip** 与 **250 项真实 Microsoft Edge 桌面/手机回归**。
- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v3.3.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 跨境电商（Salla / Zid / Shopify / WooCommerce / BigCommerce / Amazon）与财务记账表格的本地修复、改价回滚与对账套件，配套 19 模式离线命令行工具：
  - **Salla & Zid 阿拉伯语商品表导入前体检、5 MB 安全拆分与单页可打印改价核对卡（`mena-preflight`）**：红黄绿三色通俗分级，绝不静默猜测带币种文字的价格、被 Excel 篡改的日期或规格冲突，输出严格保行的 `< 5 MB` UTF-8 BOM 拆分文件、逐字节可回滚 CSV 与单页改价核对卡 HTML。
  - **供应商交期与安全库存补货点计算器（`reorder-forecast`）**及 **首屏零门槛引导体验**（4 项任务直达、3 步进度条与一键演示/示例模板）。
  - 支持 **多地区 VAT/GST 税率与发票连续编号审计（UK/UAE/KSA/EU/AU）**、**客户退货 RMA 退款与入库核对**、**Shopify 2–8 仓多仓库存调拨规划**、**集装箱到岸成本分摊（零分钱偏差）**、**月末回款与银行流水对账**、**商品目录去重与 GS1 Mod-10 条码体检**、**1–5 阶 B2B 批发价目表**、记账自动分类、多供应商采购拆单、套装 BOM 与跨平台六向迁移。
  - 已独立通过 **1,056 项单测**、**70,760 组确定性模糊测试**与 **270 项真实 Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改带币种文字价格或歧义日期、放行目录穿越 `../`、同单币种冲突、发票缺号/重号或 1 分钱税额/退款误差、把破损退货误入在售库存、放行非法 IBAN/条码校验位或敏感字段泄露。
- **真实环境独立验收**：每个正式版本均经过 70,000+ 固定种子模糊测试、离线 CLI 子进程实测、真机 Edge 桌面/移动端验收、WCAG AA 对比度检查与 GitHub Actions Linux CI 复验。
