# 论文存放目录（PDF）

将试验性或正式发布的 **PDF 格式论文** 直接放在本目录下（例如 `tinadec-dmaea-2026.pdf`）。推送到 `main` 分支后，官网构建会自动同步全部 `.pdf` 到 [ai.lincube.top/papers/](https://ai.lincube.top/papers/) 与 [ai.lincube.top/en/papers/](https://ai.lincube.top/en/papers/)。

## 最简用法（零配置）

直接把 `.pdf` 文件放进 `papers/` 目录即可，构建脚本会自动识别文件名、体积与更新日期并展示在线阅读与下载按钮。

## 推荐用法（补充双语标题、摘要与作者）

在同级 [papers.json](./papers.json) 的 `"papers"` 数组中添加一条元数据：

```json
{
  "papers": [
    {
      "id": "tinadec-dmaea-2026",
      "file": "tinadec-dmaea-2026.pdf",
      "title": {
        "zh-CN": "DmaEA：面向可控多智能体协作的双层编排架构",
        "en": "DmaEA: Dual-Layer Orchestration for Governed Multi-Agent Collaboration"
      },
      "abstract": {
        "zh-CN": "论文中文摘要……",
        "en": "Concise English abstract..."
      },
      "authors": ["Tinadec Research"],
      "date": "2026-12-29",
      "status": {
        "zh-CN": "试验预印本",
        "en": "Experimental Preprint"
      },
      "tags": ["DmaEA", "Governance", "Multi-Agent"],
      "featured": true,
      "draft": false
    }
  ]
}
```

- `file` 为相对于 `papers/` 的文件名，必须是 `.pdf`。
- `draft: true` 的条目不会同步到官网。
- 若存在 `papers/` 下但未在 `papers.json` 登记的 `.pdf`，仍会自动列出（可在登记后补全标题与摘要）。
