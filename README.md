# 历史小说 AI 人物海报 · Historical Novel AI Posters

本仓库收录多套 AI 生成人物竖版海报，公开浏览与下载。

## 水浒传 · Water Margin

**108** 张竖版封面，分辨率 **720×1280**。

- 目录：`assets/shuihu/`
- 清单：`manifests/shuihu-full-manifest.json`

## 明朝那些事儿 · Ming Dynasty Those Things

**139** 张竖版海报，画幅 **3:4**（**864×1152**），明代史诗国风。

- 目录：`assets/mclxs/`
- 清单：`manifests/mclxs-full-manifest.json`
- 人物分组与风格说明：`assets/mclxs/README.md`

- 许可：公开浏览与下载，无保密要求。

## 克隆

```bash
git clone https://github.com/shiwan66/gen-image.git
```

## 海报文件

若 `assets/shuihu/` 尚未出现，可在 GitHub **Actions → Import poster tarball** 中运行工作流，填写公开可访问的 `shuihu-108-posters.tar.gz` 下载地址；工作流会用仓库 `GITHUB_TOKEN` 提交 108 张 PNG。

也可在本机执行：

```bash
git clone https://github.com/shiwan66/gen-image.git
cd gen-image
# 从 Cursor Project store 拷贝 batch01–11 后：
git add assets/shuihu && git commit -m "Add posters" && git push
```

## 授权

AI 生成图像；使用时请遵守各模型服务条款与所在地法律。
