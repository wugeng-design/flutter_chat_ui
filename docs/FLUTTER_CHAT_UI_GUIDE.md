# Flutter Chat UI 库使用指南

> 基于 fork 版本 (arise-edx 分支) 的深度研究

## 核心架构

```
flutter_chat_ui (UI层)
├── Chat                    # 主容器，初始化所有 Providers
├── ChatAnimatedList        # 消息列表，监听 operationsStream
├── Composer                # 输入框
└── ChatMessage             # 单条消息包装

flutter_chat_core (核心层)
├── ChatController          # 抽象接口 (关键！)
│   └── InMemoryChatController  # 默认实现
├── Message (sealed union)  # 消息类型 (Freezed)
├── Builders                # 17+ 自定义点
└── ChatTheme               # 主题系统
```

## 关键设计理念

1. **后端无关** - ChatController 是纯抽象接口，可连接任何后端
2. **事件驱动** - UI 通过 `operationsStream` 被动更新
3. **高度可定制** - 17+ Builders 覆盖所有 UI 层
4. **类型安全** - Sealed Union + Pattern Matching

---

## ChatController 正确使用

### 基本操作

```dart
// 插入消息
await controller.insertMessage(message);

// 批量插入（历史消息）
await controller.insertAllMessages(messages, index: 0, animated: false);

// 更新消息状态
await controller.updateMessage(oldMsg, newMsg);

// 删除消息
await controller.removeMessage(message);

// 替换所有消息
await controller.setMessages(messages);
```

### ✅ 正确用法

```dart
// 1. 唯一的消息 ID
final msg = TextMessage(
  id: const Uuid().v4(),  // UUID - 完全唯一
  authorId: 'user_123',
  text: 'Hello',
  createdAt: DateTime.now().toUtc(),
);

// 2. 消息状态转换
await controller.insertMessage(msg.copyWith(status: MessageStatus.sending));
// 发送成功后
await controller.updateMessage(msg, msg.copyWith(
  status: MessageStatus.sent,
  sentAt: DateTime.now().toUtc(),
));

// 3. 加载历史消息（不动画）
await controller.insertAllMessages(
  olderMessages,
  index: 0,
  animated: false,  // 重要！消息不在视图范围内
);
```

### ❌ 错误用法

```dart
// 1. 重复的 ID - 导致动画异常、消息无法更新
TextMessage(id: '${Random().nextInt(1000)}', ...);

// 2. 在 build 中创建 Controller
Widget build(BuildContext context) {
  final controller = InMemoryChatController();  // 错！每次都创建新的
  return Chat(chatController: controller);
}

// 3. 历史消息使用动画
await controller.insertAllMessages(messages, animated: true);  // 不必要的开销
```

---

## Builders 系统 (17+ 自定义点)

### 消息类型 Builders (8个)

| Builder | 用途 |
|---------|------|
| `textMessageBuilder` | 文本消息 |
| `imageMessageBuilder` | 图片消息 |
| `fileMessageBuilder` | 文件消息 |
| `videoMessageBuilder` | 视频消息 |
| `audioMessageBuilder` | 音频消息 |
| `systemMessageBuilder` | 系统消息 |
| `customMessageBuilder` | 自定义消息 |
| `textStreamMessageBuilder` | AI 流式回复 |

### 包装层 Builders

| Builder | 用途 |
|---------|------|
| `chatMessageBuilder` | 消息外层包装（头像、分组） |
| `chatAnimatedListBuilder` | 整个列表 |
| `composerBuilder` | 输入框 |
| `scrollToBottomBuilder` | 回到底部按钮 |
| `emptyChatListBuilder` | 空列表 |
| `linkPreviewBuilder` | 链接预览 |

### 示例：自定义消息包装

```dart
Chat(
  builders: Builders(
    chatMessageBuilder: (context, message, index, animation, child, {
      bool? isRemoved,
      required bool isSentByMe,
      MessageGroupStatus? groupStatus,
    }) {
      return Row(
        crossAxisAlignment: CrossAxisAlignment.end,
        children: [
          // 头像（只在分组末尾显示）
          if (groupStatus?.isLast == true && !isSentByMe)
            Avatar(userId: message.authorId)
          else if (!isSentByMe)
            SizedBox(width: 40),

          SizedBox(width: 8),
          Expanded(child: child),  // 消息内容
        ],
      );
    },
  ),
)
```

---

## 消息类型扩展

### 方式 1: 使用 CustomMessage (推荐)

```dart
// 创建
final emojiMsg = CustomMessage(
  id: const Uuid().v4(),
  authorId: 'user_123',
  metadata: {
    'type': 'emoji',
    'emoji': '😀',
    'size': 48,
  },
  createdAt: DateTime.now().toUtc(),
);

// 渲染
Builders(
  customMessageBuilder: (context, message, index, {...}) {
    final type = message.metadata?['type'];
    return switch (type) {
      'emoji' => Text(message.metadata?['emoji'],
                      style: TextStyle(fontSize: 48)),
      'location' => LocationMap(...),
      _ => Text('Unknown'),
    };
  },
)
```

### 方式 2: Metadata 存储附加数据

```dart
// 文本消息 + 投票数据
final pollMsg = TextMessage(
  id: 'poll_123',
  authorId: 'user_456',
  text: 'What do you prefer?',
  metadata: {
    'poll_id': 'poll_789',
    'options': ['A', 'B', 'C'],
    'votes': {'A': 5, 'B': 3, 'C': 1},
  },
  createdAt: DateTime.now().toUtc(),
);
```

---

## 主题定制

```dart
Chat(
  theme: ChatTheme(
    colors: ChatColors(
      primary: Color(0xFF4169E1),        // 发送消息背景
      onPrimary: Colors.white,           // 发送消息文本
      surface: Colors.white,             // 背景
      onSurface: Color(0xFF101010),      // 前景文本
      surfaceContainer: Color(0xFFF5F5F5),  // 接收消息背景
    ),
    typography: ChatTypography(
      bodyLarge: TextStyle(fontSize: 18, fontWeight: FontWeight.w500),
      bodyMedium: TextStyle(fontSize: 16),
      bodySmall: TextStyle(fontSize: 14),
    ),
    shape: BorderRadius.circular(20),  // 气泡圆角
  ),
)
```

---

## 性能优化

### ChatAnimatedList 配置

```dart
ChatAnimatedList(
  // 分页
  onEndReached: _loadOlderMessages,
  onEndReachedThreshold: 500,

  // 动画
  insertAnimationDuration: Duration(milliseconds: 300),
  insertAnimationDurationResolver: (message) {
    if (message is SystemMessage) return Duration.zero;
    return null;
  },

  // 滚动行为
  shouldScrollToEndWhenSendingMessage: true,
  shouldScrollToEndWhenAtBottom: true,
  scrollToBottomAppearanceThreshold: 300,
)
```

### 最佳实践

1. **消息 ID 使用 UUID** - 避免重复
2. **历史消息禁用动画** - `animated: false`
3. **控制列表大小** - 超过 1000 条时裁剪
4. **合理使用缓存** - `UserCache`, `CrossCache`

---

## AriseEdx 集成建议

### 1. 自定义 XMPP Controller

```dart
class XmppChatController implements ChatController {
  final XmppConnection xmpp;
  final _operationsController = StreamController<ChatOperation>.broadcast();
  List<Message> _messages = [];

  @override
  Future<void> insertMessage(Message message, {int? index}) async {
    await xmpp.sendMessage(message);  // 发送到服务器
    _messages.add(message);
    _operationsController.add(ChatOperation.insert(message, _messages.length - 1));
  }

  // ... 其他方法
}
```

### 2. 消息状态流转

```
pending → sending → sent → delivered → read
                  ↘ failed
```

### 3. im_v1 对比改进

| 方面 | im_v1 | flutter_chat_ui v2 |
|------|-------|-------------------|
| 消息模型 | 自定义类 | Sealed Union (Freezed) |
| 控制器 | 单一实现 | 抽象接口 |
| 自定义 | 有限 | 17+ Builders |
| 性能 | 基础 ListView | SliverAnimatedList + DiffUtil |
| 流式文本 | 需自定义 | TextStreamMessage |
| 消息反应 | 无 | reactions 字段 |

---

## 关键文件位置

```
flutter_chat_ui/packages/
├── flutter_chat_ui/lib/src/
│   ├── chat.dart                 # 主容器
│   └── chat_animated_list/       # 列表组件
├── flutter_chat_core/lib/src/
│   ├── chat_controller/          # 控制器
│   ├── models/
│   │   ├── message.dart          # 消息类型 (545行)
│   │   └── builders.dart         # Builders 定义
│   └── theme/                    # 主题系统
└── examples/flyer_chat/          # 完整示例
```

---

**最后更新**: 2025-11-21
