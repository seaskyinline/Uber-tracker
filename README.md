# Uber 收入与车辆记录

## GitHub Pages 部署
1. 在 GitHub 新建一个仓库，例如 `uber-tracker`。
2. 将本项目内的 `index.html`、`manifest.webmanifest`、`sw.js`、`.nojekyll`、`icons/` 上传到仓库根目录。
3. 打开仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**，分支选择 `main`，目录选择 `/(root)`，保存。
5. 等待发布完成，使用 GitHub Pages 提供的网址打开。
6. 安卓 Chrome 菜单中选择“安装应用”或“添加到主屏幕”。

## 功能
- 每日 Uber Eats 收入、起止里程、私人里程、自动计算业务里程
- 每日加油金额与收据照片
- 保养维修日期、里程、项目、费用与收据照片
- 每周收入参考目标提醒、年度提前预警、季度与最近四个季度收入参考
- JSON 备份与恢复

## 数据与隐私
数据保存在当前浏览器的本地存储中，不会自动上传。GitHub Pages 网站公开可访问；请勿把个人记录或 JSON 备份上传到仓库。定期导出 JSON 备份。清除网站数据或更换设备前先备份。

## 注意
每周目标是个人管理参考值，不是 CRA 法定周门槛。GST 小供应商规则需结合单一日历季度及连续四个日历季度的应税供应额判断；本工具仅作收入监控，不替代税务判断。
