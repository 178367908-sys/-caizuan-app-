# 彩钻盘存 APP —— 打包成安卓 APK 操作指南

本项目用 **Capacitor** 把网页应用包成安卓 APP，并用 **GitHub Actions 云端自动编译**出 `.apk`。
**你电脑不需要安装 Android Studio / Java / Node**，所有编译都在 GitHub 云端完成。

---

## 📦 项目里有什么
```
caizuan-app/
├── package.json              # 依赖清单
├── capacitor.config.json     # APP 配置(名称:彩钻盘存, 包名:com.caizuan.counter)
├── www/
│   └── index.html            # 彩钻计数器网页应用(核心)
├── .github/workflows/
│   └── build.yml             # 云端自动编译 APK 的配置
└── .gitignore
```

---

## 🚀 操作步骤（约 10 分钟）

### 第 1 步：在 GitHub 新建一个仓库
1. 登录 https://github.com
2. 右上角 **+** → **New repository**
3. 填写仓库名，例如 `caizuan-app`
4. 选 **Public**（公开，免费用 Actions）或 Private 均可
5. **不要**勾选 "Add a README"
6. 点 **Create repository**

### 第 2 步：把本项目上传到该仓库

**方式 A：网页拖拽上传（最简单，不用命令）**
1. 进入刚建的空仓库页面
2. 点 **uploading an existing file**
3. 把 `caizuan-app` 文件夹里的**所有内容**（包括 `.github` 文件夹）拖进去上传
   - ⚠️ 注意：要上传 `caizuan-app` 文件夹**里面的东西**，不是这个文件夹本身
   - ⚠️ `.github` 是隐藏文件夹，如果拖拽时看不到，用下面的命令方式
4. 点 **Commit changes**

**方式 B：用 git 命令上传（更可靠，推荐）**
在本项目目录打开命令行，依次执行（把 URL 换成你自己仓库的地址）：
```
cd caizuan-app
git init
git add .
git commit -m "彩钻盘存APP"
git branch -M main
git remote add origin https://github.com/你的用户名/caizuan-app.git
git push -u origin main
```

### 第 3 步：等待云端自动编译 APK
1. 推送成功后，进入 GitHub 仓库页面
2. 点顶部 **Actions** 标签
3. 会看到一个名为 **Build Android APK** 的任务正在运行（黄色转圈）
4. 等待约 **3-5 分钟**，变成绿色 ✅ 即编译成功
   - 若变红 ❌，点进去看日志，把报错发给我

### 第 4 步：下载 APK
1. 在 Actions 里点开那次成功的构建
2. 页面底部 **Artifacts** 区域，有一个 **caizuan-app-debug-apk**
3. 点它下载（是个 zip），解压得到 `app-debug.apk`

### 第 5 步：安装到安卓手机
1. 把 `app-debug.apk` 传到手机（微信/QQ/数据线）
2. 手机上点开它安装
3. 若提示"未知来源"，在设置里允许该来源安装即可
4. 桌面出现「彩钻盘存」图标，打开即可拍照计数 🎉

---

## ❓ 常见问题

**Q: Actions 编译失败变红？**
点进失败的构建看日志，通常是版本兼容问题，把报错截图/文字发我，我改 `build.yml` 后你重新 push 即可。

**Q: 手机装不上 / 提示未知来源？**
安卓需要允许"安装未知应用"：设置 → 应用 → 特殊权限 → 安装未知应用 → 允许你的文件管理器/浏览器。

**Q: 这是 debug 版能用吗？**
能，debug APK 功能完全一样，只是没做正式签名。个人使用完全没问题。若以后要上架应用商店，再做 release 签名。

**Q: 想改 APP 名字/图标？**
- 名字：改 `capacitor.config.json` 里的 `appName`
- 图标：后续可加，目前用默认图标

---

## 🔧 APP 功能说明
- **拍照 / 相册选择** 钻板照片
- 自动识别彩钻并**按颜色分别计数**（总数 + 每色数量）
- **自动模式**：适合浅色/米白背景钻板
- **彩色背景模式**：适合黑白格子/带数字的钻图纸背景
- 三个滑块微调：颜色数、灵敏度、颗粒分离
- 全部**本地离线**运算，不上传照片，保护隐私

算法已在真实照片验证：56 颗 8 色、20 颗红钻等场景均可准确计数。