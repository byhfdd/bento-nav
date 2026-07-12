# 暗黑科技风导航网站 - 技术架构文档

## 1. 架构设计

```mermaid
graph TB
    subgraph "前端层"
        A[Vue 3 应用]
        B[Composition API]
        C[响应式状态管理]
    end
    
    subgraph "构建层"
        D[Vite 构建工具]
        E[热更新开发服务器]
    end
    
    subgraph "样式层"
        F[Tailwind CSS]
        G[自定义 CSS 变量]
    end
    
    subgraph "数据层"
        H[sites.json 静态数据]
    end
    
    A --> B
    B --> C
    D --> A
    D --> E
    F --> A
    G --> F
    H --> A
```

## 2. 技术说明

- **前端框架**：Vue 3.4+ (Composition API)
- **构建工具**：Vite 5+
- **样式方案**：Tailwind CSS 3.4+
- **初始化方式**：`npm create vite@latest` + Vue 模板
- **后端**：无 (纯静态站点)
- **数据库**：无 (JSON 文件存储)
- **部署方式**：静态文件托管 (Vercel/Netlify/GitHub Pages)

## 3. 路由定义

| 路由 | 用途 |
|-----|------|
| `/` | 首页，显示所有网站卡片、分类筛选、搜索功能 |

## 4. 数据结构定义

### 4.1 sites.json 结构

```typescript
interface Site {
  title: string;        // 网站名称 (必填)
  url: string;          // 跳转链接 (必填)
  desc?: string;        // 简介 (选填)
  category?: string;    // 分类 (选填，默认归为"默认")
}

type SitesData = Site[];
```

### 4.2 示例数据

```json
[
  {
    "title": "GitHub",
    "url": "https://github.com",
    "desc": "全球最大的代码托管平台",
    "category": "开发工具"
  },
  {
    "title": "Stack Overflow",
    "url": "https://stackoverflow.com",
    "desc": "程序员问答社区",
    "category": "开发工具"
  },
  {
    "title": "Dribbble",
    "url": "https://dribbble.com",
    "desc": "设计师作品展示平台",
    "category": "设计资源"
  }
]
```

## 5. 组件架构

```mermaid
graph TD
    A[App.vue] --> B[HeaderSection]
    A --> C[CategoryFilter]
    A --> D[SearchBox]
    A --> E[SiteGrid]
    E --> F[SiteCard]
    
    B --> G[标题 + 副标题]
    C --> H[分类按钮列表]
    D --> I[搜索输入框]
    E --> J[响应式网格容器]
    F --> K[图标 + 标题 + 简介 + 标签]
```

## 6. 核心功能实现

### 6.1 数据加载与处理

```typescript
// 使用 Vite 的 import.meta.glob 或直接 import
import sitesData from './data/sites.json'

// 提取所有分类 (去重)
const categories = computed(() => {
  const cats = new Set(sitesData.map(site => site.category || '默认'))
  return ['全部', ...Array.from(cats)]
})

// 过滤逻辑
const filteredSites = computed(() => {
  return sitesData.filter(site => {
    const matchCategory = selectedCategory.value === '全部' || 
                         (site.category || '默认') === selectedCategory.value
    const matchSearch = !searchQuery.value || 
                       site.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
                       (site.desc && site.desc.toLowerCase().includes(searchQuery.value.toLowerCase()))
    return matchCategory && matchSearch
  })
})
```

### 6.2 响应式布局

```css
/* Tailwind CSS 实现 */
.grid-container {
  @apply grid gap-6;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
}

/* 手机端优化 */
@media (max-width: 640px) {
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
}
```

### 6.3 暗黑科技风样式

```css
/* CSS 变量定义 */
:root {
  --bg-primary: #0a0a0a;
  --bg-secondary: #1a1a1a;
  --accent-cyan: #00d4ff;
  --accent-blue: #0066ff;
  --text-primary: #ffffff;
  --text-secondary: #a0a0a0;
  --border-glow: rgba(0, 212, 255, 0.2);
}

/* 卡片悬停效果 */
.site-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 0 20px var(--border-glow);
  border-color: var(--accent-cyan);
}
```

## 7. 性能优化

- **代码分割**：单页面应用，无需路由分割
- **图片优化**：使用首字母图标或 favicon，避免大图加载
- **动画性能**：使用 CSS transform 和 opacity，避免重排
- **构建优化**：Vite 自动代码压缩、tree-shaking

## 8. 项目结构

```
/workspace
├── .trae/documents/          # 文档目录
├── src/
│   ├── data/
│   │   └── sites.json        # 网站数据
│   ├── components/
│   │   ├── HeaderSection.vue
│   │   ├── CategoryFilter.vue
│   │   ├── SearchBox.vue
│   │   ├── SiteGrid.vue
│   │   └── SiteCard.vue
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```
