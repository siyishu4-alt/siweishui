# 四维水图档 · 云端测试版

此版本保留原 `index(1).html` 的页面、购物车、额度校验、白名单编辑和 JSON 备份界面，并将套图记录及预览图接入 Supabase，便于店主上传后顾客在其他设备读取。

## 当前测试版包含
- Supabase `archive_sets` 表保存套图资料。
- Storage `archive-images` bucket 保存图片文件；数据库只保存图片路径。
- 顾客端和后台启动时读取云端套图。
- 新增/编辑/删除套图时同步云端。
- 本地设置、购物车、白名单暂时仍保存在当前浏览器；后续再迁移到受保护的云端设置表。

## 配置
1. 在 Supabase SQL Editor 执行 `supabase.sql`。
2. 在 Supabase Storage 创建 Public bucket：`archive-images`。
3. 编辑 `config.js`，填入 Project URL 与 Publishable key。
4. 将整个文件夹上传到 GitHub，Vercel 导入该仓库即可部署（静态站点，无需 build command，Output Directory 留空或 `.`）。

## 重要安全说明
这是用于先完成“上传一张图—顾客端看到图”的联调测试版。为减少首次联调步骤，SQL 暂时允许匿名读写，原 HTML 的店主入口口令也仍在浏览器端校验，因此**不能用于正式营业或存放未公开原图**。正式上线前必须改为 Supabase Auth 店主登录、严格 RLS、私有原图/受控预览，以及把老客名单和订单清单移入云端。
