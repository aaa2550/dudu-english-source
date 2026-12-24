# 哇学社 · 句游英语学习网站与微信小程序源码

> GitHub 搜索关键词：**哇学社、句游、哇学社源码、句游源码、英语学习网站源码、英语学习小程序源码、微信小程序、双语视频、英语跟读**

哇学社（句游）提供一套英语学习系统，**源码包含 Web 学员端、微信小程序、运营管理后台和共享后端**。学员可以在电脑上练听写、看双语视频，也可以打开微信小程序选课、查词、跟读和复习错题。

[查看微信小程序截图](#微信小程序) · [查看练习功能](#练习页功能) · [获取源码](#获取源码与合作联系)

本仓库展示功能与界面，完整源码请联系作者获取。截图中的课表和学习进度仅供演示。

## 项目亮点

- 课程、教材、分级学习和学习进度集中管理
- 听写、拼词、学习、口语、打字五种练习模式
- 支持播放语音、答案提示、字母提示、标记、逐句练习和练习设置
- YouTube 双语视频导入、视频封面、中英文字幕时间轴同步
- 视频跟读支持字幕切换、倍速、逐句停顿、单句播放、上下句跳转和点击单词查词
- 英语文章支持英文、双语、三遍读、全文播放、逐句播放、查词、收藏、小测和阅读完成记录
- 错题复习、词汇学习、查单词、我的书架、金句收藏册
- 学习排行榜、限时挑战、每周联赛、学习搭子和会员服务
- React + TypeScript + Vite 网页端、Taro + React 微信小程序、React 管理端、Spring Boot 共享 API、MySQL、Redis、MinIO 和 Nginx

## 练习页功能

练习页按照学习场景提供以下功能：

1. **听写**：按单词输入，播放语音、答案提示、逐级字母提示、上一句/下一句、跳过和标记。
2. **拼词**：从乱序单词中组句，支持撤回、清空和提交校验。
3. **学习**：查看英文句子与中文，切换简易、分析和短语答案视图，点击单词查询音标、释义、图片和发音。
4. **口语**：点击开始录音，再次点击结束；静音时自动结束，并展示语音识别结果。
5. **打字**：逐字输入训练、屏幕键盘、按键提示、对错反馈、连击和句子进度。
6. **练习设置**：显示风格、界面模式、发音偏好、播放语速、自动播放次数、答对播放次数、分段练习、自动下一句、个性化和快捷键。

### 练习功能截图

<p align="center"><img src="screenshots/01-practice-overview-sentence.jpg" alt="听写模式" width="100%" /></p>

<p align="center"><img src="screenshots/01-practice-word-order-sentence.jpg" alt="拼词模式" width="100%" /></p>

<p align="center"><img src="screenshots/01-practice-study-sentence.jpg" alt="学习模式" width="100%" /></p>

<p align="center"><img src="screenshots/01-practice-speaking-sentence.jpg" alt="口语模式" width="100%" /></p>

<p align="center"><img src="screenshots/01-practice-typing-sentence.jpg" alt="打字模式" width="100%" /></p>

<p align="center"><img src="screenshots/01-practice-settings-sentence.jpg" alt="练习设置" width="100%" /></p>

## 双语视频详情页

- 视频与中英文字幕按时间轴同步
- 中文、英文、中英字幕切换，默认跟随播放
- 点击字幕跳转到对应时间点，当前句高亮
- 0.5×、0.75×、1×、1.25×、1.5×、2×播放速度
- 上一句、下一句、前后 5 秒、单句播放、单句循环和逐句停顿
- 点击视频下方单词查询音标与翻译
- 保存视频进度，支持下载英文字幕和中文字幕

<p align="center"><img src="screenshots/02-bilingual-video-detail-bilingual.jpg" alt="双语视频播放中，中英文字幕同步显示" width="100%" /></p>

## 文章阅读详情页

- 英文、双语、三遍读（盲听、精读、攻难句）
- 全文播放、暂停、继续、停止、重播和逐句播放
- 句子中文显示/隐藏、声音和语速偏好
- 点击单词或选中文本查询释义并播放发音
- 生词预习、已掌握标记、文章收藏、句子练习和单词练习
- 读后小测、完成记录、加入书架和“已读懂”状态

<p align="center"><img src="screenshots/03-reading-detail-bilingual.jpg" alt="文章精读，中英文逐句对照" width="100%" /></p>

## 导航页截图

### 1. 首页

<p align="center"><img src="screenshots/01-home.jpg" alt="首页" width="100%" /></p>

### 2. 我的课程

<p align="center"><img src="screenshots/nav-my-courses-covers.jpg" alt="我的课程" width="100%" /></p>

### 3. 课程中心

<p align="center"><img src="screenshots/nav-course-market-covers.jpg" alt="课程中心" width="100%" /></p>

### 4. 课程分类

<p align="center"><img src="screenshots/nav-course-guide-covers.jpg" alt="课程分类" width="100%" /></p>

### 5. 错题复习

<p align="center"><img src="screenshots/nav-mistake-book.jpg" alt="错题复习" width="100%" /></p>

### 6. 词汇学习

<p align="center"><img src="screenshots/nav-vocab-study.jpg" alt="词汇学习" width="100%" /></p>

### 7. 分级学习

<p align="center"><img src="screenshots/nav-difficulty-learning.jpg" alt="分级学习" width="100%" /></p>

### 8. 查单词

<p align="center"><img src="screenshots/nav-vocab-search.jpg" alt="查单词" width="100%" /></p>

### 9. 双语视频

<p align="center"><img src="screenshots/nav-bilingual-videos.jpg" alt="双语视频" width="100%" /></p>

### 10. 英语阅读

<p align="center"><img src="screenshots/nav-reading.jpg" alt="英语阅读" width="100%" /></p>

### 11. 学习排行

<p align="center"><img src="screenshots/nav-leaderboard.jpg" alt="学习排行" width="100%" /></p>

### 12. 限时挑战

<p align="center"><img src="screenshots/nav-challenge.jpg" alt="限时挑战" width="100%" /></p>

### 13. 每周联赛

<p align="center"><img src="screenshots/nav-league.jpg" alt="每周联赛" width="100%" /></p>

### 14. 学习搭子

<p align="center"><img src="screenshots/nav-friends.jpg" alt="学习搭子" width="100%" /></p>

### 15. 金句收藏册

<p align="center"><img src="screenshots/nav-collection.jpg" alt="金句收藏册" width="100%" /></p>

### 16. 会员中心

<p align="center"><img src="screenshots/nav-upgrade.jpg" alt="会员中心" width="100%" /></p>

### 17. 合伙人中心

<p align="center"><img src="screenshots/nav-partner.jpg" alt="合伙人中心" width="100%" /></p>

## 微信小程序

微信小程序采用 **Taro + React + TypeScript** 开发，与网页端共用后端服务。底部设有「首页」「课程」「阅读」「视频」「我的」五个入口。

首页可以查看今日学习时长和待复习项，点「继续」回到上次学习的课程。下方还可以查单词、打开书架、查看学习排行，或进入分级学习、错题复习和限时挑战。

从左到右依次为学习首页、课程分类和双语阅读。预览图使用小程序页面模板、样式和演示数据在本地渲染。

<p align="center"><img src="screenshots/wechat-mini-home.png" alt="微信小程序 · 学习首页" width="32%" /> <img src="screenshots/wechat-mini-guide.png" alt="微信小程序 · 课程分类" width="32%" /> <img src="screenshots/wechat-mini-article.png" alt="微信小程序 · 双语阅读" width="32%" /></p>

## 管理后台

管理端提供数据统计、系统用户、订单管理、邀请查询、双语视频、建议反馈、合伙人内容、提现管理、系统设置、管理员账号和角色权限等模块。

双语视频后台支持 YouTube 链接批量创建任务、下载视频和字幕、查看任务进度与失败原因、分类管理、启用/停用和下架删除。

## 获取源码与合作联系

如需源码授权、部署协助或定制开发，请扫码添加微信，或搜索微信号 **165632152**。

<p align="center"><img src="wechat-contact.jpg" alt="微信 165632152 的好友二维码" width="320" /></p>

## 许可说明

本项目源码的授权方式、商用范围和素材使用范围请以仓库维护者最终说明为准。项目中第三方依赖、字体、图片、视频和字幕素材分别遵循其原始许可证或来源平台规则。
