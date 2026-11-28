# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload commercial utilities** for Arabic document workflows and e-commerce/accounting spreadsheet operations — engineered so sensitive client files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Flagship Open-Source Products

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v2.8.0`) — Browser-local Arabic & Unicode AcroForm studio and offline 8-mode batch CLI (`studio / preflight / fill / packet / diff-template / diff-batch / extract / verify`): **Bilingual Vector Approval Stamp Library & Reusable Seal Presets (HarfBuzz-shaped EN+AR seals with collision blocks & JSON v1 presets)**, **Batch PDF Fill Diff & Delta-Only Reprint Pack Auditor**, **Strict MENA/EU IBAN (ISO 13616 Mod-97) & Roster Schema Validator**, **Offline RFC 5322 `.eml` Email Draft Pack & Per-Field PII Redacted Review Mode (`keep-last-4` / `full-mask`)**, **Commercial Print-Shop A4 4-Up (`2×2`) Imposition with Outer Trim Marks, Cut-and-Stack Ordering & 1-Page Bilingual Preflight Certificate PDF**, **Template Version Diff & Safe Preset Migrator**, **Zero-Eval Conditional Rules**, **Multi-Template Packet Assembler**, **Visual Flat-PDF Field Designer**, and true glyph ink-bounds preflight preserving harakat & BiDi. Verified with **307 Vitest tests**, **58,296 deterministic fuzz cases**, **4× PyMuPDF pixel checks (`0` clipping)**, **`264.5 kB` raw / `82.3 kB` gzip** entry JS, and **212 Microsoft Edge E2E scenarios**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v2.8.0`) — Browser-local CSV/XLSX repair & catalog operations suite and offline 15-mode CLI (`repair / price-diff / verify / promo / supplier-delta / migrate / inventory-sync / stock-transfer / cost-creep / purchase-order / categorize / wholesale-sheet / catalog-hygiene / reconcile-payouts / landed-cost`): **Multi-Warehouse Shopify Stock Transfer & Rebalancing Planner (2–8 locations, per-SKU exact on-hand conservation, case-pack & safety-reserve guards, offline transfer slip & CAS rollback)**, **Landed-Cost Freight, Insurance, Port & Customs Duty Allocation Engine (BigInt Hamilton Largest-Remainder `0.00` penny drift)**, **Month-End Payout vs Bank Statement Reconciliation Matcher**, **Catalog Deduplicator & Exact GS1 Mod-10 Barcode (`EAN-8/UPC-A/EAN-13/GTIN-14`) Hygiene Auditor**, **Wholesale & B2B 1–5 Tier Price-List Generator with Fail-Closed MAP/Cost-Floor Guards & Buyer-Confidential Printable Line-Sheet HTML**, **Zero-ReDoS Bookkeeper Auto-Categorization Rules & Exact-Cent Inclusive VAT/GST Splitter**, **Reorder-Point Purchase Order Split-Order Pack**, **Amazon Seller Central Price Corridor Adapter**, **Multi-Period Supplier Cost-Creep Watchlist**, **Multi-Location Shopify Inventory Buffer Sync**, **Nested Bundle/Kit BOM Rollup**, **6-Direction Catalog Migrator (`Shopify ↔ WooCommerce ↔ BigCommerce`)**, 50,000-row 60fps Web Worker scale, bit-for-bit Rollback CSVs, and SHA-256 custody manifests. Verified with **882 Vitest tests**, **57,970 deterministic fuzz cases**, and **236 Microsoft Edge E2E scenarios**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), one-cent tax/balance mismatches, invalid IBAN/GS1 check digits, MAP/margin floor breaches, conflicting rules or supplier prices, CR/LF email header injections, redacted PII leaks, or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is independently verified against golden fixtures, **55,000+ seeded fuzz cases**, offline CLI subprocess suites, real Microsoft Edge desktop/mobile E2E, WCAG AA contrast audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات تجارية مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، ومخصّصة لمعالجة مستندات PDF العربية وعمليات جداول التجارة الإلكترونية والمحاسبة — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط.

### المشاريع الرئيسية مفتوحة المصدر

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v2.8.0`) — استوديو محلي لتعبئة نماذج PDF العربية ومتعددة اللغات مع أداة سطر أوامر دون اتصال بـ 8 أوضاع (`studio / preflight / fill / packet / diff-template / diff-batch / extract / verify`):
  - تعبئة جماعية لنماذج AcroForm من ملفات CSV وExcel (`.xlsx`) مع الحفاظ على التشكيل والاتجاه ثنائي الاتجاه (BiDi) والأصفار البادئة مثل `00123`، وفحص مسبق لحدود الحروف المرئية لمنع اقتصاص النص.
  - يشمل **مكتبة أختام الاعتماد المتجهة ثنائية اللغة (بتشكيل HarfBuzz ومنع التداخل وحفظ قوالب JSON v1)**، **مقارنة دفعات PDF وإعادة طباعة الصفحات المتغيّرة فقط**، **التحقق الصارم من IBAN (`ISO 13616 Mod-97`) والتواريخ الميلادية**، **حزم مسودات البريد `.eml` دون اتصال ووضع حجب البيانات الحسّاسة للمراجعة**، **تخطيط الطباعة التجارية A4 بأربع بطاقات في الورقة (`2×2`) مع علامات القص وشهادة ما قبل الطباعة ثنائية اللغة**، ومصمّم حقول مرئي للنماذج المسطّحة والتحقق عبر SHA-256.
  - مُتحقّق منه مستقلًا عبر **307 اختبارات وحدة**، و**58,296 عينة فحص عشوائي حتمي (fuzz)**، وفحص بكسلات **PyMuPDF بدقة 4× (صفر اقتصاص)**، وحجم دخول **`264.5 kB` خام / `82.3 kB` gzip**، و**212 سيناريو على Microsoft Edge**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v2.8.0`) — حزمة محلية لإصلاح وتحديث ومراجعة جداول CSV وXLSX لمتاجر Shopify وShopify Markets وWooCommerce وBigCommerce وAmazon Seller Central وجداول المحاسبة، مع أداة CLI دون اتصال بـ 15 وضعًا:
  - يشمل **مخطّط نقل المخزون بين 2–8 مستودعات Shopify مع إثبات حفظ إجمالي المخزون لكل SKU وملف تراجع متطابق بالبايت**، **حاسبة التكلفة الواصلة للشحن والجمارك بدقة سنت واحد دون انحراف**، **مطابقة دفعات المنصات مع كشوفات البنك**، **فحص تكرار الكتالوج وأرقام الباركود GS1 Mod-10 (`EAN-8/UPC-A/EAN-13/GTIN-14`)**، **قوائم أسعار الجملة B2B من 1 إلى 5 شرائح مع حجب هوامش الربح الداخلية عن المشتري**، التصنيف المحاسبي التلقائي وتفكيك ضريبة القيمة المضافة، أوامر الشراء المقسّمة حسب المورّد، تتبع ارتفاع التكاليف، وتكلفة الحزم (BOM).
  - يصدر لكل عملية تعديل **ملف تحديث** و**ملف تراجع مطابق للبايت الأصلي (Rollback CSV)** مع تقرير HTML يعمل دون اتصال وبيان SHA-256؛ مُتحقّق منه عبر **882 اختبار وحدة**، و**57,970 عينة fuzz**، و**236 سيناريو على Microsoft Edge**.

### المبادئ الهندسية

- **عدم رفع ملفات قابل للتحقق**: معالجة كاملة على جهاز المستخدم بقيود CSP صارمة (`connect-src 'none'`) وخطوط وWeb Workers مضمّنة محليًا مع توكيد `0` طلبات خارجية في اختبارات المتصفح.
- **إيقاف آمن عند الغموض (Fail-Closed)**: لا تعديل صامتًا للأصفار البادئة أو التواريخ الملتبسة أو فروقات سنت واحد أو أرقام IBAN/GS1 غير الصالحة أو خرق الحد الأدنى للهامش أو تسريب البيانات المحجوبة.
- **تحقق مستقل في بيئة حقيقية**: كل إصدار يُفحص بعينات مرجعية، وأكثر من **55,000 عينة fuzz ببذرة ثابتة**، واختبارات CLI حقيقية، وتشغيل فعلي على Microsoft Edge لسطح المكتب والجوال، وفحص تباين WCAG AA.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的商用工具，面向阿拉伯语文档批处理以及跨境电商/财务表格运营场景。所有计算都在用户本机完成，页面启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'`），敏感客户资料与账单文件不经过任何外部服务器。

### 核心开源项目

- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v2.8.0`）— 本地阿拉伯语及多语言 PDF 表单批处理工作台与 8 模式离线命令行工具（`studio / preflight / fill / packet / diff-template / diff-batch / extract / verify`）：
  - 支持用 CSV / Excel（`.xlsx`）批量填充交互式 AcroForm PDF，保留阿语音符（harakat）、双向排版（BiDi）与前导零编号（如 `00123`），并通过真实字形边界预检防止文字裁切。
  - 内置 **英阿双语矢量审批印章库（HarfBuzz 排版、防控件/二维码重叠与 JSON v1 印章复用）**、**批次 PDF 差异对比与增量重印包（只重印变更页，省纸可量化）**、**中东/欧盟 IBAN（ISO 13616 Mod-97）及公历日期严格校验**、**离线 `.eml` 邮件草稿分发包与敏感字段脱敏审阅模式**、**商业印厂 A4 四拼一（`2×2`）拼版与裁切线 + 一页双语预检证书**、模板版本迁移、可视化拖拽建表与 SHA-256 交接清单验真。
  - 已独立通过 **307 项单测**、**58,296 组确定性模糊测试**、**PyMuPDF 4× 像素检查（零裁切）**、首屏 JS **`264.5 kB` 原始 / `82.3 kB` gzip** 预算门禁及 **212 项真实 Microsoft Edge 桌面/手机回归**。
- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v2.8.0`）— 跨境电商（Shopify / Shopify Markets / WooCommerce / BigCommerce / Amazon）与财务记账表格的本地修复、改价回滚与对账套件，配套 15 模式离线命令行工具：
  - 支持 **Shopify 2–8 仓多仓库存调拨规划（逐 SKU 全网在手库存守恒、安全库存与两端箱规护栏、离线可打印调拨单与回滚 CSV）**、**集装箱/海运到岸成本分摊（运费、保险、清关港杂与 FOB/CIF 关税按 BigInt 最大余数法精确到分、零偏差）**、**月末平台回款与银行流水对账**、**商品目录去重与 GS1 Mod-10 条码（EAN-8/UPC-A/EAN-13/GTIN-14）体检**、**1–5 阶 B2B 批发价目表生成（防破成本/限价并严格对买家隐藏内部毛利）**、**记账规则自动分类与含税 VAT/GST 拆税**、**多供应商补货采购单拆单**、供应商涨价监控、套装 BOM 成本汇总、多仓安全库存同步、跨平台六向商品迁移以及 5 万行 Web Worker 流畅处理。
  - 每次改价或库存变更均生成**逐字节可回滚 CSV（Rollback CSV）**、可离线打开的签字 HTML 报告与 SHA-256 保管清单；已独立通过 **882 项单测**、**57,970 组确定性模糊测试**与 **236 项真实 Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改歧义日期、放行 1 分钱对账误差、非法 IBAN/条码校验位、跌破毛利底线或敏感字段泄露。
- **真实环境独立验收**：每个正式版本均经过固定种子模糊测试、离线 CLI 子进程实测、真机 Edge 桌面/移动端验收、WCAG AA 对比度检查与 GitHub Actions Linux CI 复验。
