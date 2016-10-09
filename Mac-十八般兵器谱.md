## 热身问题

1. 打开 QQ 你有几种方法？
2. 大家都是怎么进行知识搜集管理的？好用的团队协作工具？

装光盘镜像文件 （dmg）
hdiutil attach DarwinPorts-1.2-10.4.dmg
一般会自动装载到 /Volumes 下
cd /Volumes/DarwinPorts-1.2/
用系统管理员权限安装 目标文件夹 “/Application”
sudo installer -pkg DarwinPorts-1.2.pkg -target &quot;/Application&quot;
卸载 Dmg
hdiutil detach /Volumes/DarwinPorts-1.2/



## 概述

我使用的最后一个 Windows 操作系统是 win 7，然后就转到了 Mac，后边的 Windows 系统没再用过。转到 Mac 系统以后，自然而然地，在日常的使用中会对比这两种系统的优劣短长，下面略微谈下我的感受。

Windows 系统不同用户的区别主要在于桌面，不同用户桌面的整洁程度不一样，壁纸不一样，其它的诸如打开、关闭、操作各个软件的方式基本一样。好处是，学习成本低，换台电脑，操作方式也基本一样。另外，不得不说得是，把文档都放在桌面上是个很不好的习惯，相信不少人都经历过中毒等原因导致的系统崩溃，无奈之下重装系统，然后桌面上的文件、长期积累下来的浏览器书签等心血全部无可挽回地永远消失，代价相当地高昂，教训极端地惨重。

而 Mac 系统完全不一样，感觉每个人的 Mac 都是不一样的，它是个性化的，高度契合个人的使用习惯。你的触摸板，你的dock，你打开关闭软件的方式，你的快捷键设置等等，都是因人而异的。而且，Mac 是类 Unix 系统，天然地对开发人员属性友好。当然，换个角度看，Mac 的这些特点，也构成了一定高度的壁垒，想要使用的得心应手，还是需要付出一定的学习成本的。但我认为这些都是值得的，如果度过了最初的不熟悉，可能就再也回不去了。随着时间的推移，你和 Mac 之间的磨合会越来越顺滑，最终会达到人机合一、物我两忘的境界。

除了系统本身，其软件生态也是云泥之别。以 Windows 为基础的软件生态那是相当地恶劣，一直到现在，仍有无数的人还在深受各种病毒、弹窗广告和软件全家桶的危害，烦不胜烦，在可见的未来，看不到有任何好转的迹象。

而 Mac 生态，由于有了官方 app store 的存在，软件的质量和安全性有了一定的保证，所以我们经常会发现各种奇思妙想的软件和小工具，善加利用，能极大地提高生产效率。

**子曰：工欲善其事必先利其器**。马克思主义政治经济学认为，**生产工具是生产力发展水平的重要标志**。这些巧妙的工具不是一些人认为的“雕虫小技”，更不是什么“奇技淫巧”，而是我们手中的利剑，在通往未来的道路上，为我们披荆斩棘，助我们无往而不利。

## Google Chrome

1. 微度：[点击下载](https://chrome.google.com/webstore/detail/%E5%BE%AE%E5%BA%A6%E6%96%B0%E6%A0%87%E7%AD%BE%E9%A1%B5app/dlmmfcbpgflaeiipmbhelananakfcodj?utm_source=InfinityNewtab)
2. Inifinit：[点击下载](https://chrome.google.com/webstore/detail/infinity-new-tab/dbfmnekepjoapopniengjbcpnbljalfg?utm_source=InfinityNewtab)
3. Adblock Plus：[点击下载](https://chrome.google.com/webstore/detail/adblock-plus/cfhdojbkjhnklbpkdaibdccddilifddb?utm_source=InfinityNewtab)
4. Vimium：[点击下载](https://chrome.google.com/webstore/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb?utm_source=InfinityNewtab)
5. crxMouse Chrome Gestures：[点击下载](https://chrome.google.com/webstore/detail/crxmouse-chrome-gestures/jlgkpaicikihijadgifklkbpdajbkhjo?utm_source=InfinityNewtab)
6. Octotree：[点击下载](https://chrome.google.com/webstore/detail/octotree/bkhaagjahfmjljalopjnoealnfndnagc?utm_source=InfinityNewtab)
7. OneTab：[点击下载](https://chrome.google.com/webstore/detail/onetab/chphlpgkkbolifaimnlloiipkdnihall?utm_source=InfinityNewtab)
8. Postman：[点击下载](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop?utm_source=InfinityNewtab)
9. Vysor：[点击下载](https://chrome.google.com/webstore/detail/vysor/gidgenkbbabolejbgbpnhbimgjbffefm?utm_source=InfinityNewtab)
10. Search by Image：[点击下载](https://chrome.google.com/webstore/detail/search-by-image-by-google/dajedkncpodkggklbegccjpmnglmnflm?utm_source=InfinityNewtab)
11. 1Password：[点击下载](https://chrome.google.com/webstore/detail/1password-password-manage/aomjjhallfgjeglblehebfpbcfeobpgk?utm_source=InfinityNewtab)
12. 印象笔记·剪藏：[点击下载](https://chrome.google.com/webstore/detail/evernote-web-clipper/pioclpoplcdbaefihamjohnefbikjilc?utm_source=InfinityNewtab)
13. Clip to DEVONthink：[点击下载](https://chrome.google.com/webstore/detail/clip-to-devonthink/pjoafdokmbmkpolhcnmnkgaicbajigcc?utm_source=InfinityNewtab)

## Alfred

官网：https://www.alfredapp.com/

workflow 下载地址：

1. https://www.alfredapp.com/workflows/
2. http://www.alfredworkflow.com/


## 开发

### Dash

官网：https://kapeli.com/dash

### iTerm

oh-my-zsh	autojump

### iHosts

### SourceTree

### Sequel Pro 

### 团队协作

#### slack

### 抓包工具

#### Charles

#### Wireshark

## 窗口管理

### Window Tidy

### slate

github 下载地址：https://github.com/jigish/slate

### CatchMouse

github 下载地址：https://github.com/ROUND/CatchMouse

## Markdown编辑器

### Typora

### Mou

### MacDown

### Ulysses

### MWeb

### Cmd Markdown

## 知识管理

### Confluence

### SnippetsLab

### Quiver

### Evernote

### 有道云笔记

### DEVONthink

## PopClip

## licecap

## Jitouch

## Apptivate

## Unclutter

## Bartender

## Seil & Karabiner

## Keyboard Pilot

## 截图

## 欧路词典

## 1Password

## Caffeine & Amphetamine

## CleanMyMac

## Keycastr

## Automator

## XMind

## 视频播放器

### Mac Media Player

### mpv

