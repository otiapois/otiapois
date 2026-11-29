# otiapois

**English** · [العربية](#العربية) · [简体中文](#简体中文)

Building **browser-local, zero-upload commercial utilities** for Arabic document workflows and e-commerce/accounting spreadsheet operations — engineered so sensitive client files never leave the user's device (`Content-Security-Policy: connect-src 'none'`).

## Flagship Open-Source Products

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.2.0` · **[Live Web App](https://otiapois.github.io/arabiform/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — Browser-local Arabic & Unicode AcroForm studio and offline 8-mode batch CLI (`studio / preflight / fill / packet / diff-template / diff-batch / extract / verify`): **Cross-OS Bilingual Filename & Folder Archive Path Studio (up to 4 nested folder levels from roster tokens, Preserve-Arabic or ASCII-safe transliteration, Windows reserved-name & case-insensitive collision guards, live 5-path preview, v16 presets & CLI `--folder-pattern` / `--filename-mode` with fail-closed traversal block)**, **Zero-Friction First-Screen Guided UX (6-goal job picker, live 3-step fill guide, 1-click UTF-8 BOM synthetic Arabic starter CSV with leading-zero IDs & plain-language glossary)**, **Multi-Roster Relational Lookup Joiner (CSV/XLSX exact-key leading-zero-safe joins with duplicate/unmatched guards & dual-source SHA-256 custody)**, **Print-Ready Grayscale Proofing & True PDF `DeviceGray` Monochrome Export (`21:1` white-paper contrast, source color artwork preserved)**, **Bilingual Vector Approval Stamp Library & Reusable Seal Presets (HarfBuzz-shaped EN+AR seals with collision blocks & JSON v1 presets)**, **Batch PDF Fill Diff & Delta-Only Reprint Pack Auditor**, **Strict MENA/EU IBAN (ISO 13616 Mod-97) & Roster Schema Validator**, **Offline RFC 5322 `.eml` Email Draft Pack & Per-Field PII Redacted Review Mode (`keep-last-4` / `full-mask`)**, **Commercial Print-Shop A4 4-Up (`2×2`) Imposition with Outer Trim Marks, Cut-and-Stack Ordering & 1-Page Bilingual Preflight Certificate PDF**, **Template Version Diff & Safe Preset Migrator**, **Zero-Eval Conditional Rules**, **Multi-Template Packet Assembler**, **Visual Flat-PDF Field Designer**, and true glyph ink-bounds preflight preserving harakat & BiDi. Verified with **385 Vitest tests**, **68,296 deterministic fuzz cases**, **4× PyMuPDF pixel checks (`94` fills, `0` clipping)**, **`256.4 kB` raw / `79.6 kB` gzip** entry JS, and **242 Microsoft Edge E2E scenarios**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.2.0` · **[Live Web App](https://otiapois.github.io/import-medic/)** · [SmartBio Mirror](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — Browser-local CSV/XLSX repair & catalog operations suite and offline 18-mode CLI (`repair / price-diff / verify / promo / supplier-delta / migrate / inventory-sync / stock-transfer / cost-creep / purchase-order / categorize / wholesale-sheet / catalog-hygiene / reconcile-payouts / landed-cost / rma-reconcile / vat-audit / reorder-forecast`): **Supplier Lead-Time & Safety-Stock Reorder Point Calculator (per-SKU demand velocity, supplier lead-time & service-level safety stock, stockout risk bands, offline printable Replenishment Forecast HTML with SHA-256 custody & direct handoff to Split Purchase Order Packs)**, **Zero-Friction First-Screen Guided UX (4-goal job picker, 3-step progress bar & 1-click live demo/sample CSV intake)**, **Multi-Region VAT/GST Rate & Invoice Sequence Gap/Duplicate Auditor (UK/UAE/KSA/EU/AU presets, half-to-even integer-cent tax verification & pre-filing Sign-Off HTML)**, **Customer Returns (RMA) Refund & Restock Reconciler (Over-Refund Shield & Resellable-Only Restock Delta)**, **Multi-Warehouse Shopify Stock Transfer & Rebalancing Planner (2–8 locations, per-SKU exact on-hand conservation & CAS rollback)**, **Landed-Cost Freight, Insurance, Port & Customs Duty Allocation Engine (BigInt Hamilton Largest-Remainder `0.00` penny drift)**, **Month-End Payout vs Bank Statement Reconciliation Matcher**, **Catalog Deduplicator & Exact GS1 Mod-10 Barcode (`EAN-8/UPC-A/EAN-13/GTIN-14`) Hygiene Auditor**, **Wholesale & B2B 1–5 Tier Price-List Generator with Buyer-Confidential Printable Line-Sheet HTML**, **Zero-ReDoS Bookkeeper Auto-Categorization Rules & Exact-Cent Inclusive VAT/GST Splitter**, **Reorder-Point Purchase Order Split-Order Pack**, **Amazon Seller Central Price Corridor Adapter**, **Multi-Period Supplier Cost-Creep Watchlist**, **Nested Bundle/Kit BOM Rollup**, **6-Direction Catalog Migrator (`Shopify ↔ WooCommerce ↔ BigCommerce`)**, 50,000-row 60fps Web Worker scale, bit-for-bit Rollback CSVs, and SHA-256 custody manifests. Verified with **1,012 Vitest tests**, **68,210 deterministic fuzz cases**, and **264 Microsoft Edge E2E scenarios**.

## Engineering Principles

- **Verifiable zero-upload**: Pure client-side processing enforced by strict CSP (`connect-src 'none'; worker-src 'self'; form-action 'none'`), locally bundled fonts and workers, and automated browser network assertions (`0` outbound requests).
- **Fail-closed on ambiguous data**: Never silently coerce leading zeros (`00123`), ambiguous dates (`01/02/2026`), archive path traversal (`../`), one-cent over-refunds or VAT/balance mismatches, invoice sequence gaps/duplicates, damaged returns into live stock, invalid IBAN/GS1 check digits, MAP/margin floor breaches, CR/LF email header injections, redacted PII leaks, or unsupported XFA/encrypted/signed PDFs.
- **Deterministic real-environment verification**: Every release is independently verified against golden fixtures, **68,000+ seeded fuzz cases**, offline CLI subprocess suites, real Microsoft Edge desktop/mobile E2E, WCAG AA contrast audits, and 4× PyMuPDF pixel checks.

---

## العربية

[English](#otiapois) · **العربية** · [简体中文](#简体中文)

نطوّر **أدوات تجارية مفتوحة المصدر تعمل محليًا بالكامل داخل المتصفح دون رفع أي ملفات**، ومخصّصة لمعالجة مستندات PDF العربية وعمليات جداول التجارة الإلكترونية والمحاسبة — مع سياسة أمان صارمة (`Content-Security-Policy: connect-src 'none'`) تضمن بقاء ملفات العملاء الحسّاسة على جهازك فقط.

### المشاريع الرئيسية مفتوحة المصدر

- **[ArabiForm](https://github.com/otiapois/arabiform)** (`v3.2.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/arabiform/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)) — استوديو محلي لتعبئة نماذج PDF العربية ومتعددة اللغات مع أداة سطر أوامر دون اتصال بـ 8 أوضاع:
  - **استوديو مسارات الأرشيف وأسماء الملفات ثنائي اللغة عبر الأنظمة**: تنظيم ملفات PDF داخل مجلدات متداخلة حتى 4 مستويات مع الإبقاء على الأسماء العربية أو تحويلها إلى ASCII آمن، وحماية من أسماء Windows المحجوزة وتعارضات حالة الأحرف، ومعاينة حية لأول 5 مسارات، وحفظ في إعدادات v16 وأوامر الطرفية (`--folder-pattern` و`--filename-mode`) مع رفض مسارات الاجتياز `../`.
  - **تجربة بدء مباشر من الشاشة الأولى** (منتقي من 6 مهام، شريط إرشادي من 3 خطوات، تنزيل ملف CSV عربي اصطناعي بأصفار بادئة بنقرة واحدة، وشرح مبسّط للمصطلحات).
  - تعبئة جماعية لنماذج AcroForm من ملفات CSV وExcel (`.xlsx`) مع **ربط جدول بحث ثانوي (`Lookup Joiner`) دون فقدان الأصفار البادئة (`007` مقابل `7`)**، والحفاظ على التشكيل (harakat) والاتجاه ثنائي الاتجاه (BiDi)، وفحص مسبق لحدود الحروف المرئية لمنع اقتصاص النص.
  - يشمل **الطباعة أحادية اللون DeviceGray ومعاينة تدرجات الرمادي**، **مكتبة أختام الاعتماد المتجهة ثنائية اللغة (HarfBuzz + JSON v1)**، **مقارنة دفعات PDF وإعادة طباعة الصفحات المتغيّرة فقط**، **التحقق الصارم من IBAN (`ISO 13616 Mod-97`)**، **حزم مسودات البريد `.eml` دون اتصال ووضع حجب البيانات الحسّاسة**، وتخطيط **A4 بأربع بطاقات في الورقة (`2×2`)** مع شهادة ما قبل الطباعة.
  - مُتحقّق منه مستقلًا عبر **385 اختبار وحدة**، و**68,296 عينة fuzz حتمية**، وفحص بكسلات **PyMuPDF بدقة 4× (`94` نموذجًا، صفر اقتصاص)**، وحجم دخول **`256.4 kB` خام / `79.6 kB` gzip**، و**242 سيناريو على Microsoft Edge**.
- **[ImportMedic](https://github.com/otiapois/import-medic)** (`v3.2.0` · **[تطبيق الويب المباشر](https://otiapois.github.io/import-medic/)** · [مرآة SmartBio](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)) — حزمة محلية لإصلاح وتحديث ومراجعة جداول CSV وXLSX لمتاجر Shopify وShopify Markets وWooCommerce وBigCommerce وAmazon Seller Central وجداول المحاسبة، مع أداة CLI دون اتصال بـ 18 وضعًا:
  - **حاسبة مهلة التوريد ومخزون الأمان ونقطة إعادة الطلب (`reorder-forecast`)**: حساب سرعة الطلب ومخزون الأمان ومستوى خطر النفاد لكل SKU، وتقرير توقّع التوريد HTML للطباعة دون اتصال مع بصمات SHA-256 وتسليم مباشر إلى حزم أوامر الشراء المقسّمة.
  - **تجربة بدء مباشر من الشاشة الأولى** (منتقي من 4 مهام، شريط تقدّم من 3 خطوات، وتحميل المثال التجريبي أو قالب CSV بنقرة واحدة).
  - يشمل **مدقّق تسلسل الفواتير ونسب ضريبة القيمة المضافة VAT/GST متعدد المناطق (UK/UAE/KSA/EU/AU)**، **مطابقة مرتجعات العملاء والاستردادات وإعادة التخزين RMA**، **مخطّط نقل المخزون بين 2–8 مستودعات Shopify مع حفظ إجمالي المخزون لكل SKU**، **حاسبة التكلفة الواصلة للشحن والجمارك بصفر انحراف**، **مطابقة دفعات المنصات مع كشوفات البنك**، **فحص الكتالوج وأرقام الباركود GS1 Mod-10**، **قوائم أسعار الجملة B2B السرية للمشتري**، التصنيف المحاسبي التلقائي، أوامر الشراء المقسّمة، وتكلفة الحزم (BOM).
  - يصدر لكل عملية تعديل **ملف تحديث** و**ملف تراجع مطابق للبايت الأصلي (Rollback CSV)** مع تقرير HTML يعمل دون اتصال وبيان SHA-256؛ مُتحقّق منه عبر **1,012 اختبار وحدة**، و**68,210 عينة fuzz**، و**264 سيناريو على Microsoft Edge**.

### المبادئ الهندسية

- **عدم رفع ملفات قابل للتحقق**: معالجة كاملة على جهاز المستخدم بقيود CSP صارمة (`connect-src 'none'`) وخطوط وWeb Workers مضمّنة محليًا مع توكيد `0` طلبات خارجية في اختبارات المتصفح.
- **إيقاف آمن عند الغموض (Fail-Closed)**: لا تعديل صامتًا للأصفار البادئة أو التواريخ الملتبسة أو مسارات الاجتياز `../` أو فجوات تسلسل الفواتير أو فروقات سنت واحد في الضريبة والاسترداد أو إعادة تخزين الوحدات التالفة أو أرقام IBAN/GS1 غير الصالحة.
- **تحقق مستقل في بيئة حقيقية**: كل إصدار يُفحص بعينات مرجعية، وأكثر من **68,000 عينة fuzz ببذرة ثابتة**، واختبارات CLI حقيقية، وتشغيل فعلي على Microsoft Edge لسطح المكتب والجوال، وفحص تباين WCAG AA.

---

## 简体中文

[English](#otiapois) · [العربية](#العربية) · **简体中文**

专注开发**纯浏览器本地运行、零文件上传**的商用工具，面向阿拉伯语文档批处理以及跨境电商/财务表格运营场景。所有计算都在用户本机完成，页面启用严格内容安全策略（`Content-Security-Policy: connect-src 'none'`），敏感客户资料与账单文件不经过任何外部服务器。

### 核心开源项目

- **[ArabiForm](https://github.com/otiapois/arabiform)**（当前版本 `v3.2.0` · **[在线网页版](https://otiapois.github.io/arabiform/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/arabiform/) · [English](https://github.com/otiapois/arabiform/blob/main/README.md) · [العربية](https://github.com/otiapois/arabiform/blob/main/README.md#العربية) · [中文手册](https://github.com/otiapois/arabiform/blob/main/README.zh-CN.md)）— 本地阿拉伯语及多语言 PDF 表单批处理工作台与 8 模式离线命令行工具（`studio / preflight / fill / packet / diff-template / diff-batch / extract / verify`）：
  - **跨平台双语文件名与嵌套目录路径工作台**：支持用名单字段与内置日期配置最多 4 层 ZIP 目录模板，可选保留阿语或 ASCII 安全转写，自动拦截 Windows 保留设备名、非法字符与大小写重名冲突，导出前实时预览前 5 条路径及清洗原因；支持 v16 映射预设与 CLI `--folder-pattern` / `--filename-mode`（遇 `../` 穿越直接零写入阻断）。
  - **首屏零门槛引导体验**：首页顶部 6 项任务直达选择、实时 3 步填表引导、一键下载保留前导零与阿语音符的合成入门 CSV 及术语说明。
  - 支持用 CSV / Excel（`.xlsx`）批量填充交互式 AcroForm PDF，内置 **双表离线关联查询（Lookup Joiner，前导零键 `007` 与 `7` 严格区分、重复/缺失键阻断、双源文件 SHA-256 存证）**，保留阿语音符（harakat）、双向排版（BiDi）与真实字形边界防裁切预检。
  - 内置 **黑白激光打印灰度预览与真 `DeviceGray` 单色 PDF 导出（文字/二维码/印章对白纸对比度 `21:1`）**、**英阿双语矢量审批印章库（HarfBuzz 排版 + JSON v1 印章复用）**、**批次 PDF 差异对比与增量重印包**、**中东/欧盟 IBAN（ISO 13616 Mod-97）校验**、**离线 `.eml` 邮件草稿分发包与敏感字段脱敏审阅**、**商业印厂 A4 四拼一（`2×2`）拼版与印前证书**、模板版本迁移、可视化拖拽建表与 SHA-256 验真。
  - 已独立通过 **385 项单测**、**68,296 组确定性模糊测试**、**PyMuPDF 4× 像素检查（`94` 表单零裁切）**、首屏 JS **`256.4 kB` 原始 / `79.6 kB` gzip** 与 **242 项真实 Microsoft Edge 桌面/手机回归**。
- **[ImportMedic](https://github.com/otiapois/import-medic)**（当前版本 `v3.2.0` · **[在线网页版](https://otiapois.github.io/import-medic/)** · [SmartBio 镜像](https://www.smartbiocreator.top/tools/import-medic/) · [English](https://github.com/otiapois/import-medic/blob/main/README.md) · [العربية](https://github.com/otiapois/import-medic/blob/main/README.ar.md) · [中文手册](https://github.com/otiapois/import-medic/blob/main/README.zh-CN.md)）— 跨境电商（Shopify / Shopify Markets / WooCommerce / BigCommerce / Amazon）与财务记账表格的本地修复、改价回滚与对账套件，配套 18 模式离线命令行工具：
  - **供应商交期与安全库存补货点计算器（`reorder-forecast`）**：逐 SKU 计算动销速度、交期需求、服务水平安全库存与断货风险等级，输出带完整 SHA-256 存证的可打印离线补货计划 HTML，并可一键衔接多供应商采购拆单包。
  - **首屏零门槛引导体验**：首页 4 项常见任务直达卡片、3 步进度引导条与一键载入演示数据或下载标准示例模板。
  - 支持 **多地区 VAT/GST 税率与发票连续编号审计（UK/UAE/KSA/EU/AU 税率表、防缺号/重号/日期倒序、整数分半偶舍入校验与申报前签字报告）**、**客户退货 RMA 退款与入库核对（超额 1 分阻断、仅可再售件入库）**、**Shopify 2–8 仓多仓库存调拨规划（逐 SKU 全网在手库存守恒与回滚 CSV）**、**集装箱到岸成本分摊（BigInt 最大余数法零分钱偏差）**、**月末回款与银行流水对账**、**商品目录去重与 GS1 Mod-10 条码体检**、**1–5 阶 B2B 批发价目表**、记账自动分类、多供应商采购拆单、套装 BOM 与跨平台六向迁移。
  - 每次改价或库存变更均生成**逐字节可回滚 CSV（Rollback CSV）**、可离线打开的签字 HTML 报告与 SHA-256 保管清单；已独立通过 **1,012 项单测**、**68,210 组确定性模糊测试**与 **264 项真实 Edge 端到端回归**。

### 工程底线

- **可验证的零上传**：字体、Web Worker 与校验逻辑全部本地打包，浏览器 E2E 逐条断言 `0` 次外部网络请求。
- **遇到歧义直接拦下（Fail-Closed）**：绝不静默吞掉前导零、篡改歧义日期、放行目录穿越 `../`、发票缺号/重号或 1 分钱税额/退款误差、把破损退货误入在售库存、放行非法 IBAN/条码校验位或敏感字段泄露。
- **真实环境独立验收**：每个正式版本均经过 68,000+ 固定种子模糊测试、离线 CLI 子进程实测、真机 Edge 桌面/移动端验收、WCAG AA 对比度检查与 GitHub Actions Linux CI 复验。
