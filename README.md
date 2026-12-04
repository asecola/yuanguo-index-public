# 元果影视 模块索引（只读发布）

本仓库是元果影视应用使用的模块索引，内容为**只读发布版**，由私有编辑源
`asecola/yuanguo-modules-index` 生成后同步推送，本仓库不接受直接编辑。

## 收录范围

仅收录 4 个非限制级模块，`adult` 字段一律为 `false`：

| 标识 | 名称 | 版本 | 下载坐标 |
| --- | --- | --- | --- |
| guipian | 鬼片 | 1.0.1 | guoapp-modules/guipian @ v1.0.1 |
| hanxiaoquan | 韩小圈 | 1.0.1 | guoapp-modules/hanxiaoquan @ v1.0.1 |
| ikanbot | 爱看机器人 | 1.0.5 | guoapp-modules/ikanbot @ v1.0.5 |
| sorani | 青空 | 1.0.2 | guoapp-modules/sorani @ v1.0.2 |

每条索引给出 `manifest.json` 与 `main.js` 的 SHA-256，应用下载后逐字节校验，不符即拒绝安装。

## 许可与第三方署名

- 本索引仓的脚本与许可文件沿用上游 `guoapp-modules/index` 的 GPL-3.0 许可，本仓库的
  `LICENSE` 即该许可证全文原文，未做任何改写。
- 索引条目里的 `repo` 与 `tag` 是各模块的真实发布坐标，指向其作者各自的公开仓库，
  相关模块代码的著作权归各自作者，按各自仓库许可分发。
- 编辑源的更新脚本会逐条校验：仓库必须落在上述 4 个模块标识的白名单内、且
  `manifest.adult` 必须严格为 `false`，任一不符即中止生成，不写 `index.json`、不提交。

## 同步方式

私有编辑源（`asecola/yuanguo-modules-index`）内容变更后，由运维把其 `index.json`
按原文同步到本仓库的 `main` 分支，并核对两份文件逐字节一致后再推。
