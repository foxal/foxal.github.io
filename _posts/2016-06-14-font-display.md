---
layout: post
title: Font display problem of Chinese characters in CJK languages
categories: tech
tags: [test, digital humanities]
#published: false
---

> The first post on my new site. Font test.

Currently, there is no good solution for simultaneous proper display of Chinese characters in Simplified Chinese, Traditional Chinese, Japanese and Korean in web browsers. Google's Noto CJK (or Adobe's Source Han) cover the CJK languages, but displaying Chinese characters correctly in browsers is another task yet to accomplish.

This zhihu question is about cross-platform display of Chinese character.
> [如何保证网页的字体在各平台都尽量显示为最高质量的黑体](https://www.zhihu.com/question/19911793)

The following table is for testing purpose.

Language | Texts
------------ | -------------
简体中文|为有源头活水来。篇章 乘坐　云
繁體中文|爲有源頭活水來。篇章 乘坐 雲
日本語|沢山　画面　所 来た　篇　乗る 雲
한국어|李世乭 문자 文字
English|first post.

My current font setting is:
```css
$font-serif: "PT Serif", Georgia, "Times New Roman", "Hiragino Sans GB", "Microsoft YaHei", "WenQuanYi Micro Hei", serif;
$font-sans: "Hiragino Sans GB", "Microsoft YaHei", "WenQuanYi Micro Hei", "PT Sans", Helvetica, Arial, sans-serif;
$font-font-awesome: FontAwesome;
```
