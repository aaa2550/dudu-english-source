# 哇学社 · 句游英语学习网站源码

> GitHub 搜索关键词：**哇学社、句游、哇学社源码、句游源码、英语学习网站源码、双语视频、英语跟读**

哇学社（句游）是一套面向中文学习者的英语学习网站源码，覆盖课程学习、听写练习、词汇复习、双语视频跟读、文章精读、学习排行和运营管理后台。

这个目录用于对外介绍项目并集中展示真实页面截图。截图来自本地运行中的学员端页面，数据内容仅用于展示界面效果。

## 项目亮点

- 课程、教材、分级学习和学习进度集中管理
- 听写、拼词、学习、口语、打字五种练习模式
- 支持播放语音、答案提示、字母提示、标记、逐句练习和练习设置
- YouTube 双语视频导入、视频封面、中英文字幕时间轴同步
- 视频跟读支持字幕切换、倍速、逐句停顿、单句播放、上下句跳转和点击单词查词
- 英语文章支持英文、双语、三遍读、全文播放、逐句播放、查词、收藏、小测和阅读完成记录
- 错题复习、词汇学习、查单词、我的书架、金句收藏册
- 学习排行榜、限时挑战、每周联赛、学习搭子和会员服务
- React + TypeScript + Vite 学员端、React 管理端、Spring Boot 共享 API、MySQL、Redis、MinIO 和 Nginx

## 练习页功能

练习页按照学习场景提供以下功能：

1. **听写**：按单词输入，播放语音、答案提示、逐级字母提示、上一句/下一句、跳过和标记。
2. **拼词**：从乱序单词中组句，支持撤回、清空和提交校验。
3. **学习**：查看英文句子与中文，切换简易、分析和短语答案视图，点击单词查询音标、释义、图片和发音。
4. **口语**：点击开始录音，再次点击结束；静音时自动结束，并展示语音识别结果。
5. **打字**：逐字输入训练、屏幕键盘、按键提示、对错反馈、连击和句子进度。
6. **练习设置**：显示风格、界面模式、发音偏好、播放语速、自动播放次数、答对播放次数、分段练习、自动下一句、个性化和快捷键。

### 练习功能截图

![练习页总览](screenshots/01-practice-overview.jpg)

![听写模式](screenshots/01-practice-overview.jpg)

![拼词模式](screenshots/01-practice-word-order.jpg)

![学习模式](screenshots/01-practice-study.jpg)

![口语模式](screenshots/01-practice-speaking.jpg)

![打字模式](screenshots/01-practice-typing.jpg)

![练习设置](screenshots/01-practice-settings.jpg)

## 双语视频详情页

- 视频与中英文字幕按时间轴同步
- 中文、英文、中英字幕切换，默认跟随播放
- 点击字幕跳转到对应时间点，当前句高亮
- 0.5×、0.75×、1×、1.25×、1.5×、2×播放速度
- 上一句、下一句、前后 5 秒、单句播放、单句循环和逐句停顿
- 点击视频下方单词查询音标与翻译
- 保存视频进度，支持下载英文字幕和中文字幕

![双语视频详情页](screenshots/02-bilingual-video-detail.jpg)

## 文章阅读详情页

- 英文、双语、三遍读（盲听、精读、攻难句）
- 全文播放、暂停、继续、停止、重播和逐句播放
- 句子中文显示/隐藏、声音和语速偏好
- 点击单词或选中文本查询释义并播放发音
- 生词预习、已掌握标记、文章收藏、句子练习和单词练习
- 读后小测、完成记录、加入书架和“已读懂”状态

![文章阅读详情页](screenshots/03-reading-detail.jpg)

## 导航页截图

### 1. 首页

![首页](screenshots/01-home.jpg)

### 2. 我的课程

![我的课程](screenshots/nav-my-courses.jpg)

### 3. 课程中心

![课程中心](screenshots/nav-course-market.jpg)

### 4. 课程分类

![课程分类](screenshots/nav-course-guide.jpg)

### 5. 错题复习

![错题复习](screenshots/nav-mistake-book.jpg)

### 6. 词汇学习

![词汇学习](screenshots/nav-vocab-study.jpg)

### 7. 分级学习

![分级学习](screenshots/nav-difficulty-learning.jpg)

### 8. 查单词

![查单词](screenshots/nav-vocab-search.jpg)

### 9. 双语视频

![双语视频](screenshots/nav-bilingual-videos.jpg)

### 10. 英语阅读

![英语阅读](screenshots/nav-reading.jpg)

### 11. 学习排行

![学习排行](screenshots/nav-leaderboard.jpg)

### 12. 限时挑战

![限时挑战](screenshots/nav-challenge.jpg)

### 13. 每周联赛

![每周联赛](screenshots/nav-league.jpg)

### 14. 学习搭子

![学习搭子](screenshots/nav-friends.jpg)

### 15. 金句收藏册

![金句收藏册](screenshots/nav-collection.jpg)

### 16. 会员中心

![会员中心](screenshots/nav-upgrade.jpg)

### 17. 合伙人中心

![合伙人中心](screenshots/nav-partner.jpg)

## 管理后台

管理端提供数据统计、系统用户、订单管理、邀请查询、双语视频、建议反馈、合伙人内容、提现管理、系统设置、管理员账号和角色权限等模块。

双语视频后台支持 YouTube 链接批量创建任务、下载视频和字幕、查看任务进度与失败原因、分类管理、启用/停用和下架删除。

## 目录结构

```text
learner-portal-web/   学员端 React + TypeScript + Vite
admin-console/        管理端 React + TypeScript + Vite + Ant Design
platform-api/         Spring Boot 共享后端
database/sql/         MySQL 结构与增量脚本
WeChatProjects/       微信小程序端
object-storage/       MinIO 对象存储
gateway-nginx/        Nginx 网关
github-showcase/      GitHub 对外介绍与页面截图
```

## 本地启动

```bash
# 学员端
cd learner-portal-web
npm install
npm run dev

# 管理端
cd admin-console
npm install
npm run dev

# 后端（需要 JDK 17 与 Maven）
cd platform-api
mvn spring-boot:run
```

生产部署和数据库说明请查看仓库原有的技术文档与 `docs/tech/`。数据库脚本不会自动初始化或覆盖已有数据。

## 获取源码与合作联系

如果你需要源码授权、部署协助或定制开发，请添加微信：**dudu_english_source**。

下面二维码为页面展示占位图，发布项目时请替换成实际联系二维码：

![源码咨询微信二维码占位图](wechat-qr-placeholder.jpg)

## 许可说明

本项目源码的授权方式、商用范围和素材使用范围请以仓库维护者最终说明为准。项目中第三方依赖、字体、图片、视频和字幕素材分别遵循其原始许可证或来源平台规则。
