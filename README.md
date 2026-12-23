# RTVT 实时语音翻译 SDK 1.0.5

本仓库提供 iOS 和 visionOS 静态库，以及一个 iOS [示例工程](RTVT_Test/RTVT_Test.xcodeproj)。登录后创建语音流，使用返回的 `streamId` 发送音频，通过 `RTVTProtocol` 接收识别、翻译和语音合成结果。

## 从 1.0.4 升级

- **最低系统版本已提高**。1.0.5 支持 iOS 15.0+ 和 visionOS 1.1+。仍需兼容 iOS 12–14 或 visionOS 1.0 的应用请先保留旧版。
- 单语言和多语言开流统一使用 `codecType:attrs:`。原单语言 `codecType:attribute:` 和未指定编码的多语言接口仍可调用，但编译时会提示废弃。
- 原来传 JSON 字符串的调用方请改传 `NSDictionary`。没有自定义属性时传 `nil`。多语言开流请显式传入与音频一致的 `PCM` 或 `OPUS`。
- `delegate` 为弱引用，请在使用期间持有代理对象。可通过 `[RTVTClient getSdkVersion]` 确认版本为 `iOS_RTVT_1.0.5`。

## SDK 集成

### 运行 Demo

在[云上曲率官网](https://www.ilivedata.com/)创建实时语音翻译项目。打开 `RTVT_Test/RTVT_Test.xcodeproj`，选择 `RTVT_Test` Scheme，在 [ViewController.mm](RTVT_Test/RTVT_Test/ViewController.mm) 的 `viewDidLoad` 中配置测试项目的 `projectId`、`endpoint` 和 `secretKey`。本地生成 token 仅用于演示，请勿提交密钥。正式应用应从自己的服务端获取 token 和对应时间戳。

在真机上运行时，请在 **Signing & Capabilities** 中选择自己的 Team，并按需修改 Bundle Identifier。

### 集成依赖

1. 将 [RTVT.xcframework](RTVT_Test/RTVT.xcframework) 和 [Fpnn.xcframework](RTVT_Test/Fpnn.xcframework) 添加到应用 Target，两者均为静态库，选择 **Do Not Embed**。
2. 在 **Other Linker Flags** 中保留 `$(inherited)` 并添加 `-ObjC`。链接 `libresolv.9.tbd`，使用 Objective-C++ 源文件（`.mm`）或显式链接 `libc++`。
3. 在调用处导入 `#import <RTVT/RTVT.h>`。输入音频为 16 kHz 单声道，支持 16 位 PCM 或 OPUS。
4. Demo 已将 [PrivacyInfo.xcprivacy](RTVT_Test/RTVT_Test/PrivacyInfo.xcprivacy) 加入应用的 **Copy Bundle Resources**。集成时请按应用实际情况核对隐私声明。若已有同名文件，请合并适用条目，避免重复复制。归档后检查最终 App 中的清单。

### 初始化
```objc
+ (nullable instancetype)clientWithEndpoint:(nonnull NSString * )endpoint
                                  projectId:(int64_t)projectId
                                   delegate:(id <RTVTProtocol>)delegate;
```
| 参数 | 类型 | 必需 | 说明 |
|:---:|:---:|:---:|---|
| endpoint | string | 必需 | 控制台提供的SDK接入地址  |
| projectId | int64  | 必需 | 项目id  |
| delegate | - | - | 代理参考以下引入内容 |

### 实现 RTVTProtocol 协议

```objc
/// 翻译最终结果
/// - Parameters:
///   - streamId: 翻译流id
///   - startTs: 识别对应语音开始时间
///   - endTs: 结束时间
///   - result: 翻译最终结果
///   - language: 目标语言
///   - recTs: 识别完成的服务器时间
-(void)translatedResultWithStreamId:(int64_t)streamId
                            startTs:(int64_t)startTs
                              endTs:(int64_t)endTs
                             result:(NSString * _Nullable)result
                           language:(NSString * _Nullable)language
                              recTs:(int64_t)recTs
                             taskId:(int64_t)taskId;

/// 识别最终结果
/// - Parameters:
///   - streamId: 翻译流id
///   - startTs: 识别对应语音开始时间
///   - endTs: 结束时间
///   - result: 识别最终结果
///   - language: 目标语言
///   - recTs: 识别完成的服务器时间
-(void)recognizedResultWithStreamId:(int64_t)streamId
                            startTs:(int64_t)startTs
                              endTs:(int64_t)endTs
                             result:(NSString * _Nullable)result
                           language:(NSString * _Nullable)language
                              recTs:(int64_t)recTs
                             taskId:(int64_t)taskId;


/// 翻译临时结果
/// - Parameters:
///   - streamId: 翻译流id
///   - startTs: 识别对应语音开始时间
///   - endTs: 结束时间
///   - result: 翻译临时结果
///   - language: 目标语言
///   - recTs: 识别完成的服务器时间
-(void)translatedTmpResultWithStreamId:(int64_t)streamId
                               startTs:(int64_t)startTs
                                 endTs:(int64_t)endTs
                                result:(NSString * _Nullable)result
                              language:(NSString * _Nullable)language
                                 recTs:(int64_t)recTs
                                taskId:(int64_t)taskId;


/// 识别临时结果
/// - Parameters:
///   - streamId: 翻译流id
///   - startTs: 识别对应语音开始时间
///   - endTs: 结束时间
///   - result: 识别临时结果
///   - language: 目标语言
///   - recTs: 识别完成的服务器时间
-(void)recognizedTmpResultWithStreamId:(int64_t)streamId
                               startTs:(int64_t)startTs
                                 endTs:(int64_t)endTs
                                result:(NSString * _Nullable)result
                              language:(NSString * _Nullable)language
                                 recTs:(int64_t)recTs
                                taskId:(int64_t)taskId;


/// 语音翻译
/// - Parameters:
///   - streamId: 翻译流id
///   - text: 翻译结果
///   - data: 结果音频数据 mp3 单声道 16000hz
///   - language: 目标语言
-(void)ttsResultWithStreamId:(int64_t)streamId
                        text:(NSString * _Nullable)text
                        data:(NSData*)data
                    language:(NSString * _Nullable)language;

/// 返回 YES 允许本次重连
- (BOOL)rtvtReloginWillStart:(RTVTClient *)client reloginCount:(int)reloginCount;
- (void)rtvtReloginCompleted:(RTVTClient *)client reloginCount:(int)reloginCount
               reloginResult:(BOOL)reloginResult error:(FPNError *)error;
- (void)rtvtConnectClose:(RTVTClient *)client;
```

### 登录

```objc
- (void)loginWithToken:(nonnull NSString *)token
                    ts:(int64_t)ts
               success:(RTVTLoginSuccessCallBack)loginSuccess
           connectFail:(RTVTLoginFailCallBack)loginFail;
```

| 参数 | 类型 | 必需 | 说明 |
|:---:|:---:|:---:|---|
| token | string | 必需 | 参考控制台基本信息中密钥内容计算生成token  |
| ts   | int64  | 必需 | 生成token对应的时间  |


### 开始实时语音翻译

登录成功后，根据目标语言数量选择一个开流方法。下面的 `client` 是已登录的 `RTVTClient`。开流成功后保存 `streamId`，再开始发送音频。

#### 单语言开流

以下示例识别普通话并翻译为英语。只需转写时，请设置 `transResult:NO` 并传入 `destLanguage:@""`。

```objc
NSDictionary<NSString *, id> *attrs = @{@"scene": @"demo"};
[client startStreamTranslateWithAsrResult:YES
                              transResult:YES
                               tempResult:YES
                                ttsResult:NO
                               ttsSpeaker:nil
                                   userId:nil
                              srcLanguage:@"zh-CN"
                             destLanguage:@"en"
                           srcAltLanguage:nil
                                codecType:PCM
                                    attrs:attrs
                                  success:^(int64_t streamId) {
    // 保存 streamId，使用 sendVoiceWithStreamId:... 发送 PCM 音频。
} fail:^(FPNError *error) {
    NSLog(@"开流失败 %d", error.code);
}];
```

#### 多语言开流

多语言模式在发送音频时通过 `destLanguages` 指定目标语言列表。以下示例使用 OPUS，音频需由调用方预先编码。

```objc
[client multi_startTranslateWithAsrResult:YES
                               tempResult:YES
                                   userId:nil
                              srcLanguage:@"zh-CN"
                           srcAltLanguage:nil
                                codecType:OPUS
                                    attrs:@{@"scene": @"meeting"}
                                  success:^(int64_t streamId) {
    // 保存 streamId，使用 multi_sendVoiceWithStreamId:... 发送音频和目标语言列表。
} fail:^(FPNError *error) {
    NSLog(@"开流失败 %d", error.code);
}];
```

#### 参数说明

| 参数 | 类型 | 说明 |
|---|---|---|
| `codecType` | `RTVTAudioDataCodecType` | 必传，使用 `PCM` 或 `OPUS`，须与上传音频一致 |
| `attrs` | `NSDictionary<NSString *, id> *` | 可选。键必须为字符串，整个字典必须能序列化为 JSON |
| `srcLanguage` | `NSString *` | 必传，语音识别语言 |
| `srcAltLanguage` | `NSArray<NSString *> *` | 可选，最多 3 个备选语种。指定后，服务端会用开头约 3 秒音频识别语种 |
| `userId` | `NSString *` | 可选，业务侧用户标识 |
| `asrResult` | `BOOL` | 是否返回识别结果 |
| `tempResult` | `BOOL` | 是否返回临时识别或翻译结果 |
| `transResult` | `BOOL` | 仅单语言，是否返回翻译结果 |
| `destLanguage` | `NSString *` | 仅单语言，开启翻译时须提供非空目标语言 |
| `ttsResult` | `BOOL` | 仅单语言，是否合成翻译结果音频 |
| `ttsSpeaker` | `NSString *` | 仅单语言，可选音色 |

SDK 将 `codecType` 写入请求字段 `codec`，将 `attrs` 字典序列化为 JSON 字符串。传 `nil` 时省略 `attrs`，传 `@{}` 时发送 `"{}"`。如果编码不受支持，或字典含非字符串键、`NSData`、`NSDate` 等无法序列化的值，SDK 会在调用线程执行 `fail`，返回错误码 `800003`，不会发起开流请求。

### 发送语音片段

```objc
-(void)sendVoiceWithStreamId:(int64_t)streamId
                   voiceData:(nonnull NSData*)voiceData
                         seq:(int64_t)seq
                          ts:(int64_t)ts
                     success:(RTVTAnswerSuccessCallBack)successCallback
                        fail:(RTVTAnswerFailCallBack)failCallback;
```
| 参数 | 类型 |  必需 | 说明 |
|:---:|:---:|:---:|---|
| streamId | int64_t |  必需 | 语音流id  |
| seq | int64_t  |  必需 | 语音片段序号（尽量有序）  |
| voiceData   | NSData * |  必需 | 20 ms 的 16 kHz 单声道 16 位 PCM 为 640 字节，OPUS 按实际编码长度发送 |
| ts   | int64_t  |  必需 | 音频帧对应时间戳（毫秒） |


```objc
-(void)multi_sendVoiceWithStreamId:(int64_t)streamId
                         voiceData:(nonnull NSData*)voiceData
                     destLanguages:(NSArray<NSString*>*)destLanguages
                               seq:(int64_t)seq
                                ts:(int64_t)ts
                           success:(RTVTAnswerSuccessCallBack)successCallback
                              fail:(RTVTAnswerFailCallBack)failCallback;
```
| 参数 | 类型 |  必需 | 说明 |
|:---:|:---:|:---:|---|
| streamId | int64_t |  必需 | 语音流id  |
| seq | int64_t  |  必需 | 语音片段序号（尽量有序）  |
| destLanguages | NSArray<NSString *> * | 必需 | 目标语言列表，例如 `@[@"en", @"ja"]` |
| voiceData   | NSData * |  必需 | 20 ms 的 16 kHz 单声道 16 位 PCM 为 640 字节，OPUS 按实际编码长度发送 |
| ts   | int64_t  |  必需 | 音频帧对应时间戳（毫秒） |

### 停止翻译
```objc
-(void)endTranslateWithStreamId:(int64_t)streamId
                        lastSeq:(int64_t)lastSeq
                        success:(RTVTAnswerSuccessCallBack)successCallback
                           fail:(RTVTAnswerFailCallBack)failCallback;

```
| 参数 | 类型 |  必需 | 说明 |
|:---:|:---:|:---:| ---|
| streamId | int64_t |  必需 | 翻译的语音流id  |
| lastSeq   | int64_t |  必需 | 最后的语音片段序号  |

### 结束
```objc
- (BOOL)closeConnect;
```
注意，使用结束时调用。下次使用需要先登录。

### 错误码
| 错误码 |  说明 |
|:---:|:---:|
| 800000 | 未知错误  |
| 800002   | 未验证的链接  |
| 800003   | 无效参数  |
| 800101   | 无效的系统时间  |
| 800102   | token非法，无效编码  |
| 800103   | 无效的pid  |
| 800105   | 不支持的语言  |
| 800106   | 备选语言过多  |
| 800107   | 翻译流到达上限  |
| 800200   | 流id不存在  |


### 何时重新开流

- 长时间未发送音频导致流过期时，收到错误码 `800200` 后请重新开流。
- 网络断开后，收到 `rtvtReloginCompleted` 且 `reloginResult == YES` 时请重新开流。后续音频使用新的 `streamId`。
