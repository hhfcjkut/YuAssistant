# 项目结构

## 基本信息

| 项 | 值 |
| --- | --- |
| 包名 | v2 起为 `com.tianluoshan.yktassista2`（旧版 `com.tianluoshan.yktassistant`） |
| 应用名 | 雨助手(全服版) |
| 版本 | versionName 2.0.0（versionCode 28） |
| 语言/平台 | Java / Android |
| DEX 数量 | 1 |
| 顶层类 | 含内部类/匿名类共 284 个 |
| 代码包 | 主要位于 `com.tianluoshan.yktassista2`（旧版为 `com.tianluoshan.yktassistant`） |

## 权限

- `android.permission.INTERNET`
- `android.permission.ACCESS_NETWORK_STATE`

## 清单组件

- 页面（10 个）：`StartActivity`、`MainActivity`、`LoginActivity`、`HomeActivity`、`WorksActivity`、`WorkDetailActivity`、`DiscussionActivity`、`VideoEditorActivity`、`ImageEditorActivity`、`SettingsActivity`
- 文件提供器：`AttachmentProvider`
- 未声明 Service / Receiver

## 代码分层

```text
com.tianluoshan.yktassistant
├── 页面层
│   ├── StartActivity / MainActivity       启动与入口
│   ├── LoginActivity                      登录页
│   ├── HomeActivity                       首页 / 功能入口
│   ├── WorksActivity / WorkDetailActivity 作业列表与详情
│   ├── DiscussionActivity                 讨论页
│   ├── VideoEditorActivity                视频编辑
│   ├── ImageEditorActivity                图片编辑
│   └── SettingsActivity                   设置页
├── 业务能力层
│   ├── AiSolver                           AI 答题/批处理流程
│   ├── AiClient                           对话接口客户端
│   ├── AiProviders                        AI 服务商配置
│   ├── ImageClient                        图片接口客户端
│   ├── ImageProviders                     图片服务商配置
│   └── SettingsStore                      本地设置存储
├── 数据模型层
│   ├── Course / VideoItem / WorkItem
│   └── Question
└── 界面组件与工具
    ├── BackdropView / ProgressBarView
    ├── CourseCardView / VideoRowView
    ├── Ui / TimeUtil
    └── AttachmentProvider
```

## 入口说明

- `StartActivity`：启动入口，负责进入主流程。
- `MainActivity`：主容器页面。
- `HomeActivity`：功能卡片入口，包含登录状态提示与退出/切换账号操作。
- 其余页面按功能拆分，页面职责见 [界面分工](ui-screens.md)。
