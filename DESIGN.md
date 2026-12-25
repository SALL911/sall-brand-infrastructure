---
version: alpha
name: Sall 品牌基建學
description: 以形象照的墨綠背景與膚色暖調為基準的學術專刊風格
colors:
  primary: "#0c1813"
  secondary: "#52605a"
  tertiary: "#f07d2e"
  neutral: "#e8e9e3"
  surface: "#f2f2ed"
  on-surface: "#16201b"
  on-primary: "#e8ece6"
  on-primary-muted: "#a9b5ac"
  on-tertiary: "#1c0d02"
  highlight: "#d9a77f"
  data: "#9c4610"
typography:
  display:
    fontFamily: Noto Serif TC
    fontSize: 96px
    fontWeight: 900
    lineHeight: 1.18
    letterSpacing: 0.04em
  headline:
    fontFamily: Noto Serif TC
    fontSize: 40px
    fontWeight: 600
    lineHeight: 1.35
  body:
    fontFamily: Noto Sans TC
    fontSize: 16.5px
    fontWeight: 300
    lineHeight: 1.95
spacing:
  sm: 12px
  md: 28px
  lg: 56px
  xl: 104px
rounded:
  none: 0px
  sm: 4px
components:
  page:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.on-surface}"
  panel-light:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.secondary}"
  hero:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
  caption-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary-muted}"
  heading-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.highlight}"
  figure-number:
    backgroundColor: "{colors.neutral}"
    textColor: "{colors.data}"
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    rounded: "{rounded.sm}"
    padding: 13px
---

## Overview
知識型、冷靜、直接。讀者是企業主與研究者。版面像學術專刊：左欄標題、右欄內容、細線分隔。

## Colors
色彩取自形象照：墨綠黑背景 (primary)、膚色暖調 (highlight)、冷灰綠紙面 (neutral)。
橘色 (tertiary) 只給按鈕；淺底上的數字用較深的 data。

## Typography
標題用 Noto Serif TC，內文用 Noto Sans TC。不加裝飾性小標。

## Layout
最大寬 1160px；桌機為 300px 左欄加內容欄，860px 以下改單欄。

## Elevation & Depth
不用陰影。以深淺底色交替與 1px 細線分層。

## Shapes
版面直角；只有按鈕有 4px 圓角。

## Components
主按鈕：橘底深字。次按鈕：橘框、透明底。

## Do's and Don'ts
- 保留照片原色，只微調飽和度，不修臉部與身形。
- 頁面不使用動畫。
- 繁中為預設語言；右上角切換 EN，整頁同步翻譯，`?lang=en` 可直接開英文版。新增內容必須同時提供兩種語言。
- 不使用未查證的「第一、唯一、認證」。
