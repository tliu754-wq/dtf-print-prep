# DTF Print Prep / DTF 印花制版

[v0.2 Skill](SKILL.md) · [双重质检 / Two-pass QA](references/quality-control.md) · [English](#english)

## 中文

这套 Skill 把客户的 Logo、原稿或效果图整理成按实际尺寸排版的 DTF 拼版 PDF。能保留矢量就保留矢量；不适合描摹的图，用通过印刷分辨率和边缘检查的透明位图。不会为了做成矢量而接受毛边、漏色或接缝。

### 怎么用

1. 在支持 Skills 的 AI 工具中导入本仓库的 Skill 文件夹，保留 `SKILL.md` 和 `references/` 的目录结构。如果当前工具不支持安装 Skill，可把这两份文件一起作为工作指令提供。要实际产出和校验 PDF，工具必须能处理、导出并重新检查文件。
2. 上传或指明每个 Logo，然后只说**哪个 Logo、印多大、要几个**。例如：

   > A：宽 100 mm，4 个；B：宽 260 mm，2 个。

3. 查看拼版 PDF 和质检摘要。示例中的尺寸和数量不是订单默认值，不用每次重复质检或排版要求。

### 自动做哪些检查

- **先验图稿。** 对照原图，检查毛边、裂缝、针孔、漏色和细节丢失，也保留设计本来的挖空和白色。检查位图在实际印刷尺寸下的有效分辨率，目标至少 300 PPI。
- **再验导出的 PDF。** 重新打开文件，核对 1:1 尺寸、数量、边界、间距，以及是否新增白缝、裁切或透明度问题。
- **拼版默认。** 可旋转 90° 节省耗材；Logo 之间至少留 5 mm，非页面边距。试跑暂按 580 mm 可印宽度约束，不把它当成已验证的 PDF 页面宽度。文件不做镜像，由打印机 RIP 处理。

**试跑状态：** 未用成功打印过的 PDF 及操作员确认校准车间设置前，只输出标有 `TEST ONLY` 的测试版。建议先拿两个虚拟 Logo 试跑。校准通过后，文件仍须由操作员在 RIP 中按实际尺寸核对并放行。

## English

This skill prepares customer logos, artwork, or mockups for direct-to-film (DTF) printing and lays out the transfers on a true-size gang-sheet PDF. It keeps usable vector artwork and uses checked transparent raster artwork when tracing would make the result worse.

### Quick start

1. Import the skill folder into an AI tool that supports Skills, keeping `SKILL.md` and `references/` together. If the tool does not support skill installation, provide both files as instructions. To produce and verify a PDF, the tool must be able to process, export, and reopen files.
2. Attach or identify each logo and give **the logo ID, final print size, and quantity**. For example:

   > A: 100 mm wide × 4; B: 260 mm wide × 2.

3. Review the gang-sheet PDF and QA summary. The example does not set default sizes or quantities. There is no need to repeat the layout or QA rules on each order.

### Checks and layout rules

- **Pass 1: Artwork.** Compare against the source. Check for jagged edges, seams, pinholes, missing fills, and lost detail. Preserve intentional holes and white artwork. For raster elements, target at least 300 effective PPI at final print size.
- **Pass 2: Exported PDF.** Reopen the actual export and check true-size dimensions, copy counts, bounds, clearance, and any new seams, clipping, or transparency issues.
- **Layout.** Allow 90° rotation to save film and keep at least 5 mm between artwork bounds, not as a page-edge margin. Use 580 mm as a provisional printable-width limit for tests, not a verified PDF page width. Leave artwork unmirrored for the printer's RIP.

**Test status:** Until a known-good PDF and the operator confirm the shop settings, exports are marked `TEST ONLY`. Start with two dummy logos. Even after calibration, the operator must check the job at actual size in the RIP and release it for printing.
