# 星星人｜横屏评论片制作规范

独立于 MotionLab。先读 [执行指令](AGENTS.md)，再读 [风格基准](STYLE.md)。每轮复制 [审片表](REVIEW.md) 到项目输出目录，保留实际证据。

## 新项目接入

在项目根目录执行：

    git clone https://github.com/cheeryeee/youiz-xingxingren-style.git video-styles/xingxingren

将下面一段追加到项目根目录 AGENTS.md（Claude Code 用 CLAUDE.md），保留原有指令：

> 本项目视频制作默认采用星星人风格。每轮制作、修改、渲染前先读 video-styles/xingxingren/AGENTS.md、STYLE.md、REVIEW.md。先验证最难的 3D 镜头，再铺全片；按审片表给出证据。缺少文件时说明，不要声称已按规范执行。

开新会话使指令生效。更新规范用 `git -C video-styles/xingxingren pull --ff-only`。不支持自动读取的 AI 需将三份文件加入项目知识，并在项目指令中指定每次读取。

只存规范，不含原片、字体和音效。STYLE.md 的相对视频链接仅在原制作工作区可用；迁移时另行提供已授权的 V02。
