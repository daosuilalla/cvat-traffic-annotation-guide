# 汽车识别与交通预警 · 标注指南站点

本仓库承载 CVAT 标注项目的**在线交互式指南**，通过 GitHub Pages 自动部署。

## 内容
- `website/index.html` —— 标注指南（标签 / 规则 / 流程 / 快捷键 / 导出），浏览器直接打开即用。
- 配套资源见主项目 `cvat-traffic-project/`：
  - `deploy_bundle/` —— 可直接导入 **app.cvat.ai** 的包（标签 schema、分层图片 ZIP、预标注 XML、导入步骤）。
  - `docs/annotation_guide.html` —— 与本站相同的本地版。
  - `docs/datasets_catalog.md` —— 开源数据集 / 预训练模型对比。
  - `docs/annotator_training.md` —— 标注员培训要点。

## 本地预览
直接用浏览器打开 `website/index.html` 即可，无需构建。

## 部署上线（GitHub Pages）
1. 将本仓库推到 GitHub（见下方命令）。
2. 仓库 **Settings → Pages → Source** 选择 **GitHub Actions**，保存。
3. 推送后约 1–2 分钟，站点在 `https://<用户名>.github.io/<仓库名>/` 上线。
4. 后续只要改 `website/` 下内容再 push，会自动重新部署。

```bash
git add .
git commit -m "docs: 发布 CVAT 标注指南"
git branch -M main
git remote add origin git@github.com:<用户名>/<仓库名>.git
git push -u origin main
```
