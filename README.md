# Marketing Repo

营销内容资产管理仓库——公众号文章、GEO内容、营销活动、自动化脚本。

## 目录说明

| 目录 | 用途 |
|------|------|
| `content/wechat/` | 公众号文章 markdown 源文件 |
| `content/geo/` | GEO 内容稿件 |
| `content/campaigns/` | 营销活动方案与素材 |
| `scripts/` | Claude Code 自动化脚本/工作流 |
| `config/` | 流水线配置模板 |
| `assets/` | 素材索引（大文件不直接入库，用索引引用） |

## 规范

- 每篇文章一个独立 `.md` 文件
- 文件名格式：`YYYY-MM-DD-简短标题.md`
- 提交信息用中文简要说明改动内容
- 大图片素材不上传，只维护索引
