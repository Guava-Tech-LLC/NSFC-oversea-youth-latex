# 国家自然科学基金NSFC海外优青申请书正文模板（2024版）（自制非官方）

Forked from Ruzim/NSFC-application-template-latex

声明：
注意！！！非国家自然科学基金委官方模版！！！由个人根据官方MsWord模版制作。本模版的
作者尽力使本模版和官方模版生成的PDF文件视觉效果大致一样，然而，并不保证本模版有用，
也不对使用本模版造成的任何直接或间接后果负责。 强烈建议自己对照官方MsWord模板确认格式
和文字是否一致，尤其是蓝字部分。

本模版可以自由修改以满足用户自己的需要。但是如果要传播本模版，则只能传播未经修改的版本。
不得将本模版用于商用或获取经济利益。
使用本模版意味着同意上述声明。

## macOS 字体安装说明

本模板使用了以下 Windows 字体，在 macOS 上编译前需要先安装：

| 字体 | 用途 | macOS 安装方法 |
|------|------|----------------|
| **Calibri** | 拉丁文正文 | 安装 Microsoft Office for Mac，字体位于 `/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/Calibri.ttf`，拷贝到 `~/Library/Fonts/` |
| **KaiTi** (楷体) | 中文正文 | 从 Windows 系统拷贝或下载：https://github.com/dolbydu/font/blob/master/unicode/Kaiti.ttf |
| **SimHei** (黑体) | 标题 | 安装 Microsoft Office for Mac，字体位于 `/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/SimHei.ttf`，拷贝到 `~/Library/Fonts/` |

如果已安装 Microsoft Office，Calibri 和 SimHei 的字体文件可以通过以下命令找到：

```bash
# Calibri
cp "/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/Calibri.ttf" ~/Library/Fonts/
cp "/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/Calibrib.ttf" ~/Library/Fonts/
cp "/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/Calibrii.ttf" ~/Library/Fonts/
cp "/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/Calibriz.ttf" ~/Library/Fonts/

# SimHei
cp "/Applications/Microsoft Outlook.app/Contents/Resources/DFonts/SimHei.ttf" ~/Library/Fonts/

# KaiTi (楷体)
curl -o ~/Library/Fonts/KaiTi.ttf "https://raw.githubusercontent.com/dolbydu/font/master/unicode/Kaiti.ttf"
```

安装字体后无需重启，直接运行 `make` 编译即可。

## 编译

```bash
make
```
