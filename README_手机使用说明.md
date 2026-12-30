# 咒术工艺特效附属模组（手机优先工程）

## 目标环境
- Minecraft Java 版：1.20.1
- Forge：47.4.32
- Jujutsu Craft：v52
- Java：17
- 附属模组 ID：`jujutsucraft_addon`

## 这是什么
这是**开发工程骨架**，不是已经完成特效替换的模组。当前 Java 入口只负责让 Forge 识别附属模组；还没有替换领域/技能特效的代码。

## 手机云端编译（GitHub Actions）
工程已附带 `.github/workflows/build.yml`，上传到 GitHub 仓库后会自动编译：

1. 在 GitHub 登录账号，创建一个新的空仓库（Repository）。
2. 将本 ZIP 解压，进入 `JujutsuCraft_Addon` 文件夹。
3. 把文件夹内的**所有文件和文件夹**上传到仓库根目录。注意 `.github` 是隐藏目录，必须一并上传，否则不会自动编译。
4. 上传完成后打开仓库的 **Actions** 页面，进入 **Build Forge mod** 工作流，等待运行完成。
5. 打开成功的工作流记录，在页面底部 **Artifacts** 下载 `jujutsucraft-addon-build`。
6. 解压下载的 Artifact，里面的 `.jar` 才是给 Minecraft 使用的文件。把它放进该游戏实例的 `mods` 文件夹；不要把工程 ZIP 或 Artifact ZIP 直接放进 `mods`。

如果 GitHub 页面没有自动开始构建，可在 Actions 中选择 **Build Forge mod**，再点 **Run workflow**。

## 测试方式
1. 先备份当前实例的 `mods` 文件夹或至少备份存档。
2. 确认 `mods` 中有 Jujutsu Craft v52 及其所需依赖。
3. 放入编译出来的 `jujutsucraft-addon-0.1.0.jar`。
4. 使用 Minecraft 1.20.1 + Forge 47.4.32 启动。
5. 查看启动日志是否出现 `jujutsucraft_addon`，并确认游戏能进入主菜单/世界。

## 重要说明
- 当前工程尚未在本地成功编译验证；本运行环境没有 Gradle，且无法连接 Gradle 下载站点。因此 GitHub Actions 的首次构建结果仍需以实际运行记录为准。
- 即使空骨架 JAR 成功加载，也只证明附属模组与当前环境可同时启动，**不代表特效替换已经实现**。
- Jujutsu Craft v52 的 `mods.toml` 依赖 GeckoLib 与 PlayerAnimator。当前骨架没有直接调用这两个库的 API；后续分析原版特效调用点后，再按实际需要补充依赖和拦截代码。
- 不要把原版 `assets/jujutsucraft` 整个目录直接复制进附属模组。应先针对一个技能/领域做最小替换测试。
