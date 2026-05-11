# 小米 下一代智能音箱 — CMF 交付包

本目录包含为“小米下一代智能音箱”项目准备的 CMF 汇报初稿文本、Color & Trim 表格样例与交付说明，供内部审阅与快速生成 PPT / Excel 使用。

交付文件说明：

1. designs/xiaomi_cmf/小米音箱_slides.md
   - 包含 30 页幻灯片的标题、页面要点、演讲者备注与素材/占位提示（中文）。可直接复制到 PPT 幻灯片中作为文本源。

2. designs/xiaomi_cmf/Color_Trim_Chart.csv
   - Color & Trim 表格样例（CSV 格式），字段：部件,颜色名,HEX,RGB,Pantone,材质,表面工艺,供应商,样板号,成本等级,备注。可在 Excel 中打开并作为样板打样/采购使用。

3. designs/xiaomi_cmf/README.md（本文件）
   - 使用说明、如何将文本导入 PPT、占位图替换建议、Keyshot 渲染与建模参数位置说明。

注意事项与使用建议：
- 当前文件使用占位 Logo 与示意图片说明。请在最终版中替换为公司官方 Logo（PNG/SVG）与真实物料照片/渲染图。PPT 中所有示意图片均标注“示意/占位”。
- 若需要我生成真正的 .pptx 与 .xlsx 二进制文件并提交至仓库，请在仓库允许写入二进制文件后回复“请求二进制上传”，我将把生成的 .pptx 和 .xlsx 文件通过 API 提交。
- 若希望我直接把 PPT 上传为仓库文件（.pptx），请确认仓库允许此类提交并告知我是否需要在默认分支直接提交或先建分支（你已选择直接提交到默认分支）。

快速生成本地 PPT 的建议流程：
1) 在本仓库下载 designs/xiaomi_cmf/小米音箱_slides.md，并按每页文本复制到 PowerPoint/WPS 的相应幻灯片文本框中。
2) 使用 designs/xiaomi_cmf/Color_Trim_Chart.csv 打开到 Excel，检查并替换样板号与供应商信息。
3) 在 PPT 中使用公司 Logo 替换占位 Logo；替换占位图为高分辨率示意图或实物拍摄图。
4) 若需渲染占位图替换：参照 slides 中 Keyshot 渲染参数与建模建议为渲染师提供渲染参数。

联系与后续：
- 若需我将二进制 .pptx/.xlsx 上传到仓库，请回复“请求二进制上传”。
- 若需我在仓库内另建文件夹或变更路径，请说明新路径。

---

（自动生成：CMF PPT 文案与色卡样板）