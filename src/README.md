# Loading Spinner 组件使用文档

一个纯 CSS 实现的加载动画（loading spinner）组件，支持三种尺寸变体和灵活的颜色覆盖。

---

## 快速开始

引入 CSS 文件，然后添加 HTML 元素即可：

```html
<link rel="stylesheet" href="spinner.css">

<div class="spinner"></div>
```

## 旋转动画实现

Spinner 使用 `@keyframes spin` 实现 **360° 无限线性旋转**：

```css
@keyframes spin {
  0%   { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.spinner {
  animation: spin 0.8s linear infinite;
}
```

组件本质是一个圆形 `border` 元素，其中 `border-top-color` 设为主色、其余三边设为轨道色，旋转时产生加载效果：

```css
.spinner {
  border: var(--spinner-border-width) solid var(--spinner-track-color);
  border-top-color: var(--spinner-color);
  border-radius: 50%;
}
```

---

## 尺寸变体

提供三种预设尺寸，通过附加修饰类控制：

| 变体类名 | 尺寸 | 边框宽度 |
|---|---|---|
| `.spinner--sm` | 20px | 2px |
| `.spinner--md` | 40px | 4px |
| `.spinner--lg` | 64px | 6px |

> 不添加任何变体类时，默认等同于 `md`。

### 用法

```html
<!-- 小号 -->
<div class="spinner spinner--sm"></div>

<!-- 中号（默认） -->
<div class="spinner spinner--md"></div>

<!-- 大号 -->
<div class="spinner spinner--lg"></div>
```

---

## 颜色覆盖

通过 **CSS 自定义属性（CSS Variables）** 覆盖颜色。

`<div class="spinner">` 使用了以下 `border-color` 相关变量：

| 变量名 | 说明 | 默认值 |
|---|---|---|
| `--spinner-color` | 旋转弧的颜色（主色） | `#3b82f6` |
| `--spinner-track-color` | 轨道背景色 | `#e5e7eb` |

### 内联样式覆盖

```html
<!-- 红色 spinner -->
<div class="spinner" style="--spinner-color: #ef4444;"></div>

<!-- 绿色 spinner + 浅绿轨道 -->
<div class="spinner" style="--spinner-color: #10b981; --spinner-track-color: #d1fae5;"></div>
```

### CSS 类覆盖

```css
.spinner-brand {
  --spinner-color: #7c3aed;
  --spinner-track-color: #ede9fe;
}
```

```html
<div class="spinner spinner-brand"></div>
```

### 通过父容器覆盖

```css
.dark-section {
  --spinner-color: #ffffff;
  --spinner-track-color: rgba(255, 255, 255, 0.2);
}
```

```html
<div class="dark-section">
  <div class="spinner"></div>  <!-- 自动继承父级变量 -->
</div>
```

---

## 完整示例

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <link rel="stylesheet" href="spinner.css">
</head>
<body>
  <!-- 默认 -->
  <div class="spinner"></div>

  <!-- 大号紫色 -->
  <div class="spinner spinner--lg" style="--spinner-color: #8b5cf6;"></div>

  <!-- 小号红色 -->
  <div class="spinner spinner--sm" style="--spinner-color: #ef4444;"></div>
</body>
</html>
```

---

## 注意事项

> **重要：** `<div class="spinner">` 的颜色依赖于 CSS 自定义属性 `--spinner-color` 和 `--spinner-track-color`。组件的 `spinner.css` 中已为 `.spinner` 类**预设了这些变量的默认值**，因此直接使用即可工作。但若你在项目中覆盖了 `.spinner` 的样式且移除了变量定义，需要确保在使用前重新定义这些 CSS 变量，否则 `border-color` 将回退为浏览器默认值，导致 spinner 不可见。
