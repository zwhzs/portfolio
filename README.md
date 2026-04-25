# AI Portfolio | 个人项目作品集

> 一个展示个人 AI 项目与技术能力的现代化响应式作品展示网站。

**在线预览：** [https://zwhzs.github.io/portfolio](https://zwhzs.github.io/portfolio)

---

## 技术栈

- **HTML5** - 语义化标签构建页面结构
- **CSS3** - 自定义属性、Grid/Flexbox 布局、动画与过渡效果
- **JavaScript (ES6+)** - Canvas 粒子动画、滚动监听、交互逻辑
- **响应式设计** - 移动端适配与多设备兼容

---

## 开发历程

### V1.0 - 基础架构搭建（耗时：3天）

**目标：** 搭建项目基础结构与首屏视觉效果

**实现内容：**
- 采用 HTML5 语义化标签构建页面骨架
- 使用 CSS 自定义属性（CSS Variables）统一管理设计系统颜色
- 引入 Google Fonts 加载 Orbitron + Inter 双字体组合
- 首屏采用全屏 Hero Section，渐变背景营造科技感

**遇到的问题：**
- 背景渐变在高分辨率屏幕下出现色带
- 解决：添加多层径向渐变叠加，使用 `transparent` 过渡平滑

---

### V2.0 - Canvas 粒子动画系统（耗时：5天）

**目标：** 为首屏添加动态视觉效果，增强科技感

**实现内容：**
- 使用 HTML5 Canvas API 实现粒子动画背景
- 粒子之间距离小于阈值时自动连线，形成网络效果
- 添加鼠标交互：粒子随鼠标移动产生排斥/吸引效果
- 实现帧率控制，确保动画流畅不卡顿

**核心代码逻辑：**
```javascript
// 粒子类设计
class Particle {
  constructor(x, y) {
    this.x = x;
    this.y = y;
    this.vx = (Math.random() - 0.5) * 0.5;
    this.vy = (Math.random() - 0.5) * 0.5;
    this.radius = Math.random() * 2 + 1;
  }
  
  update() {
    // 边界检测与反弹
    // 鼠标交互计算
    // 位置更新
  }
  
  draw() {
    // Canvas 绘制粒子
  }
}

// 连线算法
function connectParticles() {
  // 双重循环计算粒子间距离
  // 距离小于阈值则绘制连线
  // 线透明度随距离变化
}
```

**遇到的问题：**
- 粒子数量过多导致 CPU 占用高，移动端卡顿
- 解决：根据屏幕尺寸动态调整粒子数量，PC端 80 个，移动端 40 个
- 使用 `requestAnimationFrame` 替代 `setInterval` 优化性能

---

### V3.0 - 项目展示卡片（耗时：4天）

**目标：** 设计美观的项目卡片，展示 6 个 AI 项目

**实现内容：**
- CSS Grid 布局实现自适应卡片网格（`auto-fit + minmax`）
- 卡片悬停效果：边框发光 + 上浮动画
- 使用 `::before` 伪元素实现渐变边框效果
- 图片容器添加扫光动画（shine effect）

**渐变边框实现技巧：**
```css
.product-card::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 20px;
  padding: 1px;
  background: linear-gradient(135deg, transparent 30%, cyan 50%, purple 70%, transparent 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.product-card:hover::before {
  opacity: 1;
}
```

**遇到的问题：**
- 渐变边框在 Safari 浏览器显示异常
- 解决：添加 `-webkit-mask-composite: xor` 和 `mask-composite: exclude` 前缀兼容

---

### V4.0 - 滚动动画与交互优化（耗时：3天）

**目标：** 添加页面滚动动画，提升用户体验

**实现内容：**
- 使用 Intersection Observer API 监听元素进入视口
- 添加 `.fade-in` 类实现渐入上移动画
- 平滑滚动：`scroll-behavior: smooth`
- 底部滚动指示器动画（鼠标图标 + 滚轮动画）

**技术亮点：**
```javascript
// Intersection Observer 实现滚动动画
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // 动画只触发一次
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
```

---

### V5.0 - 响应式适配（耗时：2天）

**目标：** 确保在移动设备上完美展示

**实现内容：**
- 使用 CSS Clamp 函数实现流体字体大小
- 媒体查询调整布局：PC端 3 列 → 移动端 1 列
- 触摸设备禁用 Canvas 鼠标交互，降低功耗
- 测试覆盖 iPhone、Android、iPad 多种设备

**关键断点：**
```css
@media (max-width: 768px) {
  .products-grid {
    grid-template-columns: 1fr;
  }
  
  section {
    padding: 60px 0;
  }
}
```

---

## 项目展示

### 1. 智能对话引擎
基于大语言模型的智能对话系统，支持多轮对话与上下文理解。

### 2. 智能推荐引擎
电商商品推荐系统，采用深度学习模型进行精准推荐。

### 3. VisionForge 视觉平台
智慧城市监控系统，支持实时目标检测与异常告警。

### 4. AI艺术创作平台
文生图创作平台，支持多种艺术风格生成。

### 5. AI Agent 框架
多Agent协作系统，实现智能任务分解与执行。

### 6. MLOps 部署平台
机器学习模型全生命周期管理平台。

---

## 性能优化

- **图片优化**：使用 WebP 格式，懒加载
- **CSS 优化**：使用 PurgeCSS 移除未使用样式
- **JS 优化**：Canvas 动画使用 requestAnimationFrame
- **加载优化**：Google Fonts 使用 `preconnect` 预连接

---

## 本地运行

```bash
# 克隆仓库
git clone https://github.com/zwhzs/portfolio.git

# 进入目录
cd portfolio

# 启动本地服务器
python -m http.server 8080

# 浏览器访问 http://localhost:8080
```

---

## 浏览器兼容性

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

---

## 联系作者

- **GitHub**: [@zwhzs](https://github.com/zwhzs)
- **邮箱**: 2381486909@qq.com

---

## 总结

本项目从零开始构建，历时约 2 周完成。通过这个项目，深入实践了：

- Canvas 动画开发与性能优化
- CSS 高级技巧（渐变边框、遮罩、混合模式）
- 现代布局技术（CSS Grid、Flexbox）
- 响应式设计与移动端适配
- 原生 JavaScript 交互开发

> 持续优化中，欢迎 Star ⭐ 和 Fork！
