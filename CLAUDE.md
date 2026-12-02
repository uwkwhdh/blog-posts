# blog-posts 自动发布规范

当用户要求处理 Word 文档（`.docx`）并发布到本仓库时，严格执行以下步骤：
1. 将 `.docx` 转换为排版规范的 Markdown（`.md`）文件，放入 `posts/` 目录（若不存在则新建），文件名为 `YYYY-MM-DD-英文或拼音短标题.md`。
2. 若 Word 中包含图片，自动提取所有图片至 `posts/images/<文章短标题>/` 目录，并在 Markdown 中使用相对路径 `./images/<文章短标题>/xxx.png` 正确引用。
3. 转换与自检完成后，自动在仓库根目录执行 `git add .`、`git commit -m "publish: <文章标题>"` 和 `git push` 推送至 GitHub。
4. 推送完成后，向用户汇报生成的 Markdown 路径、提取的图片数量以及 GitHub 仓库最新提交状态。