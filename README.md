# SANWEI AI STUDIO

SANWEI AI STUDIO 是一款 Windows 版 Photoshop AI 修图插件。可以从画布选区发起生成、调用 RunningHub 或 ComfyUI 工作流，在任务页预览结果并放回 Photoshop 图层。分享版内置 210 个提示词预设。

**[下载最新版 Windows x64 安装包](https://github.com/dantaphotograph-ux/sanwei-ai-studio/releases/latest)**。在发布页的 Assets 中下载文件名以 **Share-Windows.zip** 结尾的附件。

## 安装

需要 Windows x64、Photoshop 26.0 或更高版本、Adobe Creative Cloud 桌面应用及 Microsoft Edge WebView2 Runtime。

1. 保存文档并完全退出 Photoshop。
2. 将下载的 ZIP 完整解压到一个文件夹，双击其中的 CCX，通过 Creative Cloud 桌面应用完成安装。
3. 如果双击 CCX 没有打开安装器，右键同一文件夹里的 install-windows.bat，选择“以管理员身份运行”。如果提示找不到 Adobe 安装组件，请先修复 Creative Cloud 桌面应用。
4. 重新打开 Photoshop。点击 SANWEI 竖条即可展开浮窗，按住竖条字母区域可以拖动。若未看到竖条，在“增效工具”菜单中打开 SANWEI AI STUDIO 分享版。

## 第一次使用

- **生图平台**。进入“设置 → 接口连接”，添加你自己的服务商连接和 API Key，选择模型。打开图片并在画布上建立选区，在“生成”页输入提示词或选择预设，设置分辨率和张数，点击“开始生成”。
- **RunningHub**。选择 RunningHub 和对应站点，填入自己的 API Key，在“设置 → RunningHub 工作流管理”添加工作流。在“生成”页选择工作流并检查图像输入来源，然后运行。
- **ComfyUI**。先启动自己的 ComfyUI 服务并在其中保存工作流。在插件中选择 ComfyUI，填入服务实际使用的地址和端口，连接并在设置里的工作流管理中同步。回到生成页，选择工作流、填写节点参数并运行。
- **查看结果**。打开“任务”页，点击缩略图预览，点击“放回 PS”写入文档。启用自动回传后，结果会按设置放回原文档。任务卡的“详情”可以查看提示词、费用说明和阶段记录。

## v0.2.25 界面更新

- 生成、预设、任务、动作组和设置导航在页面滚动时保持可见。
- 任务卡默认显示模型或工作流、状态、费用和结果缩略图。收起详情时也可以一键复用提示词或工作流。

## 账号与费用

首次使用需自行配置账号和工作流。安装包内提供通用提示词规则，用户可以导入自己的 Skill。调用云端模型使用所配置账号的额度，任务卡会按服务提供的数据标记实际消耗或估算费用。插件的“设置 → 插件 → 使用说明”提供更多操作说明。
