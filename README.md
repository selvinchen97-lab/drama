# Drama

Drama 是一个使用 SwiftUI 开发的 iOS 短剧 App，支持 iOS 17 及以上版本。项目包含首页、剧场、我的 3 个 Tab 页面，并围绕短剧浏览、剧集播放、横屏全屏播放和播放历史进行设计。

## 功能概览

- 首页：纵向滑动浏览短剧视频流。
- 完整短剧播放页：进入同一短剧的剧集流，支持上下切换剧集。
- 倍速播放：支持 0.75、1.0、1.25、1.5、2.0、3.0 倍速。
- 横屏全屏播放：当视频比例适合横屏展示时，可进入横屏全屏观看。
- 剧场：按类目浏览短剧封面，支持“找剧、漫剧、电影、电视剧”分类。
- 我的：展示登录入口和播放历史。
- 播放状态同步：首页预览、完整播放页、横屏全屏页共享播放进度。

## 技术栈

- SwiftUI
- iOS 17+
- AVKit / AVFoundation
- Combine
- 无第三方依赖

## 项目结构

```text
Drama/
├── DramaApp.swift              # App 入口
├── ContentView.swift           # 根 Tab 容器
├── HomeTabView.swift           # 首页视频流
├── TheaterTabView.swift        # 剧场页面
├── ProfileTabView.swift        # 我的页面和播放历史
├── DramaEpisodePagerView.swift # 完整短剧播放和横屏播放
├── PlaybackManager.swift       # 统一播放管理器
├── VideoCacheManager.swift     # 视频缓存管理
├── DramaAppViewModel.swift     # 应用数据状态
├── DramaAPIClient.swift        # 远程 API 请求
├── DramaModels.swift           # 数据模型
└── SharedUIComponents.swift    # 通用 UI 组件
```

## 数据接口

首页数据：

```text
https://zzz-pet.oss-cn-hangzhou.aliyuncs.com/api/drama.json
```

剧场数据：

```text
https://zzz-pet.oss-cn-hangzhou.aliyuncs.com/api/theater.json
```

接口中的封面和视频地址支持相对路径，项目会基于以下资源域名自动解析：

```text
https://zzz-pet.oss-cn-hangzhou.aliyuncs.com/
```

## 运行方式

1. 使用 Xcode 打开项目：

   ```text
   Drama.xcodeproj
   ```

2. 选择 `Drama` Scheme。

3. 选择 iOS 17 或更高版本的 iPhone 模拟器，优先使用 iPhone 17 模拟器。

4. 点击 Run 编译运行。

## 播放规则

- App 使用统一的 `PlaybackManager` 管理播放器状态。
- 首页预览、完整短剧播放页、横屏全屏页之间同步播放进度。
- 切换 Tab 或 App 进入非活跃状态时，会暂停当前播放。
- 不可见页面会暂停或释放播放器，避免多个视频同时工作。
- 倍速设置会应用到当前正在播放的视频。
- 退出横屏全屏后保留当前播放位置。

## 开发约束

- 必须使用 SwiftUI。
- 最低支持 iOS 17。
- 不引入第三方库。
- 使用 `ObservableObject` 时需要引入 Combine。
- API 字段结构以 `drama.json` 和 `theater.json` 当前约定为准。

## 相关文档

- [SPEC.md](./SPEC.md)：产品功能说明。
- [AGENTS.md](./AGENTS.md)：项目开发约束和交付要求。
