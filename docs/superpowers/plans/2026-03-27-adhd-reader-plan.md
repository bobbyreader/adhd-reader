# ADHD 专注阅读器 — 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal：** 构建一个纯前端单文件 ADHD 友好阅读器，支持 URL 抓取/文本粘贴、沉浸阅读模式、文字高亮+笔记、Obsidian 同步

**Architecture：** 纯 HTML 单文件应用，内嵌 CSS/JS。DOMPurify 做 XSS 防护 + 内容净化。LocalStorage 存储进度/笔记/设置。File System Access API 实现 Obsidian 同步（SaaS/Firefox 提供 fallback）

**Tech Stack：** HTML5 + CSS3 + Vanilla JS，DOMPurify（CDN），allorigins.io（CORS 代理）

---

## 文件结构

```
E:\我的实验\adhd-reader\
├── index.html          # 单文件应用（CSS/JS 内嵌）
├── docs/
│   └── superpowers/
│       └── plans/
│           └── 2026-03-27-adhd-reader-plan.md
└── README.md           # 使用说明（MVP 完成后）
```

---

## 任务分解

---

### 任务 1: 项目骨架 — 单文件 HTML 入口

**文件：**
- 创建: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 创建 HTML 骨架**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ADHD 专注阅读器</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: system-ui, sans-serif; }
  </style>
</head>
<body>
  <div id="app"></div>
  <script>
    // MVP 阶段先放空，等任务 2 再填入
    console.log('ADHD Reader loaded');
  </script>
</body>
</html>
```

- [ ] **Step 2: 用浏览器打开验证页面空白但无报错**

直接双击打开 `index.html` 或启动简易服务器验证

- [ ] **Step 3: 提交**

```bash
git init -b main 2>/dev/null || true
git add index.html && git commit -m "chore: scaffold single-file ADHD reader shell"
```

---

### 任务 2: 首页 — 输入界面

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 实现首页 UI（粘贴区 + 三个入口按钮）**

```html
<!-- 在 #app 内替换 -->
<style>
  #home {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 2rem;
    background: #faf8f5;
  }
  #home h1 { font-size: 1.8rem; margin-bottom: 2rem; color: #333; }
  #url-input {
    width: 100%;
    max-width: 500px;
    padding: 12px 16px;
    border: 2px solid #ddd;
    border-radius: 8px;
    font-size: 1rem;
    margin-bottom: 1rem;
  }
  #url-input:focus { border-color: #666; outline: none; }
  .btn-row { display: flex; gap: 0.75rem; flex-wrap: wrap; justify-content: center; }
  .btn {
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    font-size: 0.95rem;
    cursor: pointer;
    background: #333;
    color: #fff;
  }
  .btn:hover { background: #555; }
  .drop-zone {
    margin-top: 2rem;
    padding: 2rem;
    border: 2px dashed #ccc;
    border-radius: 8px;
    color: #888;
    text-align: center;
  }
  .drop-zone.dragover { border-color: #666; background: #f0f0f0; }
  .settings-btn {
    position: fixed;
    bottom: 1rem;
    right: 1rem;
    background: transparent;
    color: #888;
    font-size: 0.85rem;
  }
</style>

<div id="home">
  <h1>ADHD 专注阅读器</h1>
  <input id="url-input" placeholder="粘贴 URL 或文章内容..." />
  <div class="btn-row">
    <button class="btn" id="btn-paste">📄 粘贴文本</button>
    <button class="btn" id="btn-fetch">🔗 抓取链接</button>
    <button class="btn" id="btn-upload">📁 上传文件</button>
  </div>
  <div class="drop-zone" id="drop-zone">
    或拖拽 .html / .txt / .md 文件到这里
  </div>
  <button class="btn settings-btn" id="btn-settings">⚙️ 设置</button>
</div>
<div id="reader" style="display:none"></div>
<input type="file" id="file-input" accept=".html,.txt,.md" style="display:none" />
```

- [ ] **Step 2: 绑定粘贴文本按钮 — 直接将 #url-input 的内容送入阅读模式**

```javascript
// 在 <script> 中添加
document.getElementById('btn-paste').onclick = () => {
  const text = document.getElementById('url-input').value.trim();
  if (text) enterReader(text, 'paste');
};
document.getElementById('url-input').onkeydown = (e) => {
  if (e.key === 'Enter') document.getElementById('btn-paste').click();
};
```

- [ ] **Step 3: 绑定上传按钮**

```javascript
document.getElementById('btn-upload').onclick = () => document.getElementById('file-input').click();
document.getElementById('file-input').onchange = (e) => {
  const file = e.target.files[0];
  if (file) readFile(file);
};
```

- [ ] **Step 4: 绑定拖拽**

```javascript
const dz = document.getElementById('drop-zone');
dz.ondragover = (e) => { e.preventDefault(); dz.classList.add('dragover'); };
dz.ondragleave = () => dz.classList.remove('dragover');
dz.ondrop = (e) => {
  e.preventDefault();
  dz.classList.remove('dragover');
  const file = e.dataTransfer.files[0];
  if (file) readFile(file);
};
```

- [ ] **Step 5: 添加桩函数（防止 Task 2 事件绑定时引用未定义函数）**

```javascript
// 在 Task 1 的 <script> 中添加这些桩函数（等后续任务填入真实实现）
function enterReader(content, type, url) {} // 桩函数，等 Task 4 实现
function readFile(file) {}                   // 桩函数，等 Task 9 实现
```

- [ ] **Step 6: 提交**

```bash
git add index.html && git commit -m "feat: add home page UI with URL/paste/upload inputs"
```

---

### 任务 3: 内容抓取 — URL 抓取 + 净化

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 添加 DOMPurify CDN**

在 `<head>` 添加：
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/dompurify/3.0.6/purify.min.js"></script>
```

- [ ] **Step 2: 实现 fetchUrl 函数**

```javascript
async function fetchUrl(url) {
  const proxy = 'https://api.allorigins.io/raw?url=' + encodeURIComponent(url);
  const resp = await fetch(proxy);
  if (!resp.ok) throw new Error('抓取失败');
  const html = await resp.text();
  return purifyHTML(html);
}
```

- [ ] **Step 3: 实现 purifyHTML 净化函数**

```javascript
function purifyHTML(html) {
  // 用 DOMPurify 基础净化
  let clean = DOMPurify.sanitize(html, { RETURN_DOM: true, USE_TEMPLATE: false });

  // 移除干扰元素
  const tagsToRemove = ['script', 'style', 'iframe', 'nav', 'footer', 'aside',
                        'header', 'form', 'button', 'input', 'advertisement', 'ad', 'sidebar'];
  tagsToRemove.forEach(tag => {
    clean.querySelectorAll(tag).forEach(el => el.remove());
  });

  // 提取 body 内容
  const body = clean.querySelector('body') || clean;
  return body.innerHTML;
}
```

- [ ] **Step 4: 绑定抓取链接按钮**

```javascript
document.getElementById('btn-fetch').onclick = async () => {
  const url = document.getElementById('url-input').value.trim();
  if (!url) return;
  try {
    const content = await fetchUrl(url);
    enterReader(content, 'url', url);
  } catch (err) {
    alert('抓取失败: ' + err.message);
  }
};
```

- [ ] **Step 5: 提交**

```bash
git add index.html && git commit -m "feat: add URL fetch with allorigins.io proxy and HTML purification"
```

---

### 任务 4: 阅读模式 — 基础布局 + 进度条

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 定义 enterReader 和退出函数**

```javascript
let currentSource = null; // { type: 'paste'|'url'|'file', content, url?, title? }

function enterReader(content, type, url) {
  currentSource = { type, content, url };
  document.getElementById('home').style.display = 'none';
  document.getElementById('reader').style.display = 'block';
  renderReader();
}

function exitReader() {
  document.getElementById('reader').style.display = 'none';
  document.getElementById('home').style.display = 'flex';
  currentSource = null;
}
```

- [ ] **Step 2: renderReader — 输出阅读区 HTML**

```javascript
function renderReader() {
  const reader = document.getElementById('reader');
  const title = currentSource.url
    ? new URL(currentSource.url).hostname
    : currentSource.type === 'paste' ? '粘贴内容' : '文件';

  reader.innerHTML = `
    <style>
      #reader { min-height: 100vh; background: #faf8f5; }
      #progress-bar {
        position: fixed; top: 0; left: 0; height: 3px;
        background: #4a9eff; width: 0%; z-index: 100;
        transition: width 0.1s;
      }
      #reader-content {
        max-width: 680px; margin: 0 auto; padding: 3rem 1.5rem;
        font-size: 18px; line-height: 1.9; color: #333;
        font-family: 'Source Han Serif CN', 'Noto Serif SC', serif;
        height: calc(100vh - 60px); overflow-y: auto;
      }
      #reader-content h1 { font-size: 1.6rem; margin: 1.5rem 0 1rem; }
      #reader-content h2 { font-size: 1.3rem; margin: 1.2rem 0 0.8rem; }
      #reader-content p { margin: 0.8rem 0; }
      #reader-content img { max-width: 100%; border-radius: 4px; }
      #focus-mode {
        position: fixed; top: 0; left: 0; right: 0; bottom: 0;
        background: #faf8f5; z-index: 50; display: none;
      }
      #focus-mode.active { display: block; }
      #focus-mode .focus-content {
        max-width: 680px; margin: 0 auto; padding: 4rem 1.5rem;
        font-size: 20px; line-height: 2;
      }
      #focus-mode .focus-edge-top,
      #focus-mode .focus-edge-bottom {
        position: absolute; left: 0; right: 0; height: 60px;
        cursor: pointer;
      }
      #focus-mode .focus-edge-top { top: 0; }
      #focus-mode .focus-edge-bottom { bottom: 0; }
      #reader-toolbar {
        position: fixed; bottom: 0; left: 0; right: 0;
        background: #fff; border-top: 1px solid #eee;
        padding: 0.5rem 1rem; display: flex; gap: 0.5rem;
        justify-content: center; z-index: 90;
      }
      .toolbar-btn {
        padding: 6px 14px; border: 1px solid #ddd;
        border-radius: 4px; background: #fff; cursor: pointer; font-size: 0.85rem;
      }
      .toolbar-btn:hover { background: #f5f5f5; }
      #exit-focus { position: fixed; bottom: 3rem; right: 1rem; font-size: 0.8rem; color: #888; display: none; z-index: 95; }
      #exit-focus.visible { display: block; }
    </style>

    <div id="progress-bar"></div>
    <div id="focus-mode">
      <div class="focus-edge-top" onclick="toggleFocusMode()"></div>
      <div class="focus-content" id="focus-content"></div>
      <div class="focus-edge-bottom" onclick="toggleFocusMode()"></div>
    </div>

    <div id="reader-content">${currentSource.content}</div>

    <div id="reader-toolbar">
      <button class="toolbar-btn" id="btn-focus">专注 F</button>
      <button class="toolbar-btn" id="btn-notes">笔记</button>
      <button class="toolbar-btn" id="btn-sync">📤 同步 Obsidian</button>
      <button class="toolbar-btn" id="btn-settings">⚙️</button>
      <button class="toolbar-btn" id="btn-back">← 返回</button>
    </div>
    <div id="exit-focus">按 Esc 退出专注模式</div>
  `;

  setupReaderEvents();
}
```

- [ ] **Step 3: setupReaderEvents — 绑定工具栏事件 + 滚动进度**

```javascript
function setupReaderEvents() {
  // 返回
  document.getElementById('btn-back').onclick = exitReader;

  // 滚动 → 更新进度（监听 #reader-content 的滚动，而非 window）
  const content = document.getElementById('reader-content');
  const bar = document.getElementById('progress-bar');
  content.addEventListener('scroll', () => {
    const scrollTop = content.scrollTop;
    const docHeight = content.scrollHeight - content.clientHeight;
    const pct = docHeight > 0 ? (scrollTop / docHeight * 100) : 0;
    bar.style.width = pct + '%';
    // 不在这里调用 saveProgress()，避免滚动时频繁写入。saveProgress 由 setInterval 统一处理
  }, { passive: true });

  // 专注模式
  document.getElementById('btn-focus').onclick = toggleFocusMode;

  // 键盘快捷键
  document.onkeydown = (e) => {
    if (e.key === 'Escape' && document.getElementById('focus-mode').classList.contains('active')) {
      toggleFocusMode();
    }
    if (e.key === 'f' && !e.ctrlKey && !e.metaKey && document.activeElement.tagName !== 'INPUT') {
      toggleFocusMode();
    }
  };
}
```

- [ ] **Step 4: toggleFocusMode 函数**

```javascript
function toggleFocusMode() {
  const fm = document.getElementById('focus-mode');
  const btn = document.getElementById('btn-focus');
  const exit = document.getElementById('exit-focus');
  fm.classList.toggle('active');
  if (fm.classList.contains('active')) {
    document.getElementById('focus-content').innerHTML = document.getElementById('reader-content').innerHTML;
    btn.textContent = '退出专注';
    exit.classList.add('visible');
  } else {
    btn.textContent = '专注 F';
    exit.classList.remove('visible');
  }
}
```

- [ ] **Step 5: 提交**

```bash
git add index.html && git commit -m "feat: add reader mode with progress bar and focus mode"
```

---

### 任务 4.5: 章节导航

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 提取 H1/H2 标题列表**

```javascript
function extractHeadings(content) {
  const parser = new DOMParser();
  const doc = parser.parseFromString(content, 'text/html');
  const headings = [];
  doc.querySelectorAll('h1, h2').forEach((el, i) => {
    headings.push({ level: el.tagName.toLowerCase(), text: el.textContent.trim(), index: i });
  });
  return headings;
}
```

- [ ] **Step 2: 在阅读模式工具栏添加目录按钮，显示侧边目录浮层**

在 `renderReader` 的 `#reader-toolbar` 中添加：
```html
<button class="toolbar-btn" id="btn-toc">📖 目录</button>
```

- [ ] **Step 3: 渲染目录浮层面板**

```javascript
function toggleTOC() {
  const existing = document.getElementById('toc-panel');
  if (existing) { existing.remove(); return; }

  const headings = extractHeadings(currentSource.content);
  if (headings.length === 0) { alert('未检测到章节标题'); return; }

  const panel = document.createElement('div');
  panel.id = 'toc-panel';
  panel.style.cssText = `
    position: fixed; left: 0; top: 0; bottom: 0; width: 220px;
    background: #fff; border-right: 1px solid #ddd;
    padding: 1rem; overflow-y: auto; z-index: 155;
  `;
  panel.innerHTML = `<h3 style="margin-bottom:0.5rem">📖 目录</h3>
    ${headings.map((h, i) => `
      <div onclick="scrollToHeading(${i})"
        style="padding:4px 0;cursor:pointer;font-size:0.85rem;color:#555;
               padding-left:${h.level === 'h2' ? '12' : '0'}px">
        ${h.text || '(无标题)'}
      </div>
    `).join('')}
  `;
  document.body.appendChild(panel);
}

// 全局滚动函数
window.scrollToHeading = (index) => {
  const headings = document.querySelectorAll('#reader-content h1, #reader-content h2');
  if (headings[index]) {
    headings[index].scrollIntoView({ behavior: 'smooth', block: 'start' });
  }
  document.getElementById('toc-panel')?.remove();
};
```

- [ ] **Step 4: 绑定目录按钮**

```javascript
document.getElementById('btn-toc').onclick = toggleTOC;
```

- [ ] **Step 5: 提交**

```bash
git add index.html && git commit -m "feat: add chapter navigation with H1/H2 TOC panel"
```

---

### 任务 5: 高亮 + 笔记系统

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 数据存储 — LocalStorage 读写**

```javascript
const STORAGE_KEY_NOTES = 'adhd-reader-notes';
const STORAGE_KEY_PROGRESS = 'adhd-reader-progress';
const STORAGE_KEY_SETTINGS = 'adhd-reader-settings';

function loadNotes() {
  return JSON.parse(localStorage.getItem(STORAGE_KEY_NOTES) || '[]');
}
function saveNotes(notes) {
  localStorage.setItem(STORAGE_KEY_NOTES, JSON.stringify(notes));
}

function loadProgress() {
  return JSON.parse(localStorage.getItem(STORAGE_KEY_PROGRESS) || '{}');
}
function saveProgress() {
  if (!currentSource) return;
  const scrollTop = document.getElementById('reader-content')?.scrollTop || 0;
  const progress = loadProgress();
  progress[currentSource.url || 'paste-' + Date.now()] = {
    url: currentSource.url,
    title: currentSource.title || '未命名',
    scrollTop,
    timestamp: Date.now()
  };
  localStorage.setItem(STORAGE_KEY_PROGRESS, JSON.stringify(progress));
}
```

- [ ] **Step 2: 高亮选中文字**

```javascript
// 在 setupReaderEvents 中添加文字选中事件
document.getElementById('reader-content').onmouseup = (e) => {
  const sel = window.getSelection();
  const text = sel.toString().trim();
  if (!text) return;
  showHighlightPopup(text, sel.getRangeAt(0).getBoundingClientRect());
};
```

- [ ] **Step 3: showHighlightPopup — 选中后弹出颜色选择**

```javascript
function showHighlightPopup(text, rect) {
  // 移除已有的 popup
  document.querySelector('.highlight-popup')?.remove();

  const popup = document.createElement('div');
  popup.className = 'highlight-popup';
  popup.style.cssText = `
    position: fixed; top: ${rect.bottom + 8}px; left: ${rect.left}px;
    background: #fff; border: 1px solid #ddd; border-radius: 6px;
    padding: 8px; display: flex; gap: 6px; z-index: 200;
    box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  `;
  ['#fff59d', '#90caf9', '#f48fb1'].forEach(color => {
    const btn = document.createElement('button');
    btn.style.cssText = `width:24px;height:24px;background:${color};border:2px solid ${color};border-radius:50%;cursor:pointer;`;
    btn.onclick = () => {
      applyHighlight(text, color);
      popup.remove();
    };
    popup.appendChild(btn);
  });
  document.body.appendChild(popup);

  // 点击外部关闭
  setTimeout(() => {
    document.onclick = (e) => {
      if (!popup.contains(e.target)) { popup.remove(); document.onclick = null; }
    };
  }, 0);
}
```

- [ ] **Step 4: applyHighlight — 应用高亮 + 记录笔记**

```javascript
function applyHighlight(text, color) {
  const notes = loadNotes();
  const note = {
    id: Date.now().toString(),
    url: currentSource.url || 'paste',
    highlightText: text,
    startOffset: 0, endOffset: 0,
    color,
    note: '',
    createdAt: Date.now()
  };
  notes.push(note);
  saveNotes(notes);

  // 在内容中用 mark 标签高亮
  const content = document.getElementById('reader-content');
  const html = content.innerHTML;
  // 简单替换（生产级需要更精确的 range 处理）
  content.innerHTML = html.replace(text, `<mark style="background:${color}">${text}</mark>`);
}
```

- [ ] **Step 5: 笔记面板 UI**

```javascript
function toggleNotes() {
  const existing = document.getElementById('notes-panel');
  if (existing) { existing.remove(); return; }

  const notes = loadNotes().filter(n => n.url === (currentSource.url || 'paste'));
  const panel = document.createElement('div');
  panel.id = 'notes-panel';
  panel.style.cssText = `
    position: fixed; right: 0; top: 0; bottom: 0; width: 320px;
    background: #fff; border-left: 1px solid #ddd;
    padding: 1rem; overflow-y: auto; z-index: 150;
    display: flex; flex-direction: column; gap: 0.5rem;
  `;

  panel.innerHTML = `<h3 style="margin-bottom:0.5rem">📝 笔记</h3>
    ${notes.length === 0 ? '<p style="color:#888;font-size:0.85rem">选中文字即可添加高亮笔记</p>' : ''}
    ${notes.map(n => `
      <div style="padding:0.5rem;border-radius:4px;background:${n.color}22;border-left:3px solid ${n.color}">
        <p style="font-size:0.85rem;color:#555">"${n.highlightText.slice(0,50)}..."</p>
        <textarea placeholder="写笔记..." rows="2" style="width:100%;margin-top:4px;border:1px solid #ddd;border-radius:4px;resize:none;font-size:0.85rem"
          data-id="${n.id}">${n.note}</textarea>
      </div>
    `).join('')}
  `;

  document.body.appendChild(panel);

  // 笔记内容变化自动保存
  panel.querySelectorAll('textarea').forEach(ta => {
    ta.oninput = () => {
      const notes2 = loadNotes();
      const idx = notes2.findIndex(n => n.id === ta.dataset.id);
      if (idx >= 0) { notes2[idx].note = ta.value; saveNotes(notes2); }
    };
  });
}
```

- [ ] **Step 6: 绑定笔记按钮**

```javascript
document.getElementById('btn-notes').onclick = toggleNotes;
```

- [ ] **Step 7: 提交**

```bash
git add index.html && git commit -m "feat: add highlight system with color selection and notes panel"
```

---

### 任务 6: Obsidian 同步

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: syncToObsidian 函数**

```javascript
async function syncToObsidian() {
  const notes = loadNotes().filter(n => n.url === (currentSource.url || 'paste'));
  if (notes.length === 0) { alert('暂无笔记可同步'); return; }

  // 构建 Markdown 内容
  const title = currentSource.title || currentSource.url || '粘贴内容';
  const date = new Date().toLocaleDateString('zh-CN');
  const mdLines = [`# 读-${title}`, `> 来源: ${currentSource.url || '粘贴文本'}`, `> 日期: ${date}`, ''];
  notes.forEach(n => {
    mdLines.push(`## 高亮片段`);
    mdLines.push(`> "${n.highlightText}"`);
    if (n.note) { mdLines.push(''); mdLines.push(n.note); }
    mdLines.push('');
  });

  const filename = `读-${title.slice(0, 30)}-${date.replace(/\//g, '-')}.md`;
  const content = mdLines.join('\n');

  // 尝试 File System Access API
  if ('showDirectoryPicker' in window) {
    try {
      const dirHandle = await window.showDirectoryPicker({ writable: true });
      const fileHandle = await dirHandle.getFileHandle('adhd-reader/' + filename, { create: true });
      const writable = await fileHandle.createWritable();
      await writable.write(content);
      await writable.close();
      alert('已同步到 Obsidian！');
      return;
    } catch (err) {
      if (err.name !== 'AbortError') console.warn('File System Access 失败:', err);
    }
  }

  // Fallback: 下载文件
  downloadMarkdown(filename, content);
  alert('Obsidian 直接同步失败，文件已下载，请手动复制到 vault');
}

function downloadMarkdown(filename, content) {
  const blob = new Blob(['\uFEFF' + content], { type: 'text/markdown;charset=utf-8' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
  URL.revokeObjectURL(a.href);
}
```

- [ ] **Step 2: 绑定同步按钮**

```javascript
document.getElementById('btn-sync').onclick = syncToObsidian;
```

- [ ] **Step 3: 提交**

```bash
git add index.html && git commit -m "feat: add Obsidian sync via File System Access API with markdown download fallback"
```

---

### 任务 7: 自动保存进度 + 恢复阅读

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 页面加载时检测"继续上次"**

```javascript
// 在首页加载时检查
document.getElementById('btn-continue')?.remove(); // 防重复

window.onload = () => {
  const progress = loadProgress();
  const lastKey = Object.keys(progress).sort((a, b) => progress[b].timestamp - progress[a].timestamp)[0];
  if (lastKey && progress[lastKey]) {
    const last = progress[lastKey];
    const age = Date.now() - last.timestamp;
    if (age < 7 * 24 * 60 * 60 * 1000) { // 7 天内
      const btn = document.createElement('button');
      btn.className = 'btn';
      btn.id = 'btn-continue';
      btn.textContent = '▶️ 继续上次阅读';
      btn.style.cssText = 'margin-top:1rem;background:#4a9eff;';
      btn.onclick = () => {
        // 存储恢复标记
        sessionStorage.setItem('adhd-resume', JSON.stringify(last));
        enterReader(last.url || 'paste', last.url ? 'url' : 'paste', last.url || null);
      };
      document.querySelector('.btn-row').appendChild(btn);
    }
  }
};
```

- [ ] **Step 2: renderReader 中恢复滚动位置**

```javascript
// 在 renderReader 末尾添加
setTimeout(() => {
  const saved = sessionStorage.getItem('adhd-resume');
  if (saved) {
    sessionStorage.removeItem('adhd-resume');
    const data = JSON.parse(saved);
    const content = document.getElementById('reader-content');
    if (content && data.scrollTop) {
      content.scrollTop = data.scrollTop;
    }
  }
}, 100);
```

- [ ] **Step 3: 每 30 秒自动保存**

```javascript
// 在 setupReaderEvents 中添加
setInterval(saveProgress, 30000);
```

- [ ] **Step 4: 提交**

```bash
git add index.html && git commit -m "feat: auto-save reading progress every 30s and resume on reload"
```

---

### 任务 8: 设置面板

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: 设置 UI**

```javascript
function loadSettings() {
  try {
    return JSON.parse(localStorage.getItem(STORAGE_KEY_SETTINGS) || 'null') || {
      fontSize: 18, lineHeight: 1.9, fontFamily: 'serif', theme: 'light'
    };
  } catch {
    return { fontSize: 18, lineHeight: 1.9, fontFamily: 'serif', theme: 'light' };
  }
}

function toggleSettings() {
  const existing = document.getElementById('settings-panel');
  if (existing) { existing.remove(); return; }

  const s = loadSettings();
  const panel = document.createElement('div');
  panel.id = 'settings-panel';
  panel.style.cssText = `
    position: fixed; right: 0; top: 0; bottom: 0; width: 280px;
    background: #fff; border-left: 1px solid #ddd;
    padding: 1rem; z-index: 160;
  `;
  panel.innerHTML = `
    <h3 style="margin-bottom:1rem">⚙️ 设置</h3>
    <label style="display:block;margin-bottom:0.5rem">
      字号: <span id="fs-val">${s.fontSize}px</span>
      <input type="range" min="14" max="28" value="${s.fontSize}" id="fs-slider"
        style="width:100%" />
    </label>
    <label style="display:block;margin-bottom:0.5rem">
      行高: <span id="lh-val">${s.lineHeight}</span>
      <input type="range" min="1.4" max="2.8" step="0.1" value="${s.lineHeight}" id="lh-slider"
        style="width:100%" />
    </label>
    <label style="display:block;margin-bottom:0.5rem">
      字体:
      <select id="font-select" style="width:100%;padding:4px">
        <option value="serif" ${s.fontFamily==='serif'?'selected':''}>思源宋体</option>
        <option value="sans-serif" ${s.fontFamily==='sans-serif'?'selected':''}>思源黑体</option>
      </select>
    </label>
    <label style="display:block;margin-bottom:1rem">
      主题:
      <select id="theme-select" style="width:100%;padding:4px">
        <option value="light" ${s.theme==='light'?'selected':''}>浅色（米白）</option>
        <option value="dark" ${s.theme==='dark'?'selected':''}>深色</option>
      </select>
    </label>
    <button class="toolbar-btn" onclick="applySettings()" style="width:100%">应用</button>
  `;
  document.body.appendChild(panel);

  // 实时预览数值
  panel.querySelector('#fs-slider').oninput = (e) =>
    panel.querySelector('#fs-val').textContent = e.target.value + 'px';
  panel.querySelector('#lh-slider').oninput = (e) =>
    panel.querySelector('#lh-val').textContent = e.target.value;
}

function applySettings() {
  const s = {
    fontSize: parseInt(document.getElementById('fs-slider').value),
    lineHeight: parseFloat(document.getElementById('lh-slider').value),
    fontFamily: document.getElementById('font-select').value,
    theme: document.getElementById('theme-select').value
  };
  localStorage.setItem(STORAGE_KEY_SETTINGS, JSON.stringify(s));

  const content = document.getElementById('reader-content');
  const reader = document.getElementById('reader');
  if (content) {
    content.style.fontSize = s.fontSize + 'px';
    content.style.lineHeight = s.lineHeight;
    content.style.fontFamily = s.fontFamily === 'serif'
      ? "'Source Han Serif CN', 'Noto Serif SC', serif"
      : "'Source Han Sans CN', 'Noto Sans SC', sans-serif";
  }
  if (reader) {
    reader.style.background = s.theme === 'dark' ? '#1a1a1a' : '#faf8f5';
    if (content) content.style.color = s.theme === 'dark' ? '#e0e0e0' : '#333';
  }
  document.getElementById('settings-panel')?.remove();
}
```

- [ ] **Step 2: 绑定设置按钮**

```javascript
document.getElementById('btn-settings').onclick = toggleSettings;
```

- [ ] **Step 3: 提交**

```bash
git add index.html && git commit -m "feat: add settings panel for font size, line height, and font family"
```

---

### 任务 9: 文件读取支持

**文件：**
- 修改: `E:\我的实验\adhd-reader\index.html`

- [ ] **Step 1: readFile 函数**

```javascript
function readFile(file) {
  const reader = new FileReader();
  reader.onload = (e) => {
    let content = e.target.result;
    if (file.name.endsWith('.html')) {
      content = purifyHTML(content);
    }
    currentSource = { type: 'file', content, url: null, title: file.name };
    enterReader(content, 'file', null);
  };
  reader.readAsText(file);
}
```

- [ ] **Step 2: 修正 enterReader 支持无 url 场景**

```javascript
function enterReader(content, type, url) {
  currentSource = { type, content, url };
  document.getElementById('home').style.display = 'none';
  document.getElementById('reader').style.display = 'block';
  // 应用已保存的设置
  const s = loadSettings();
  document.documentElement.style.setProperty('--fs', s.fontSize + 'px');
  document.documentElement.style.setProperty('--lh', s.lineHeight);
  renderReader();
}
```

- [ ] **Step 3: 提交**

```bash
git add index.html && git commit -m "feat: add file upload support for html/txt/md with purification"
```

---

## 执行顺序

1. 任务 1 — 项目骨架
2. 任务 2 — 首页 UI
3. 任务 3 — URL 抓取 + 净化
4. 任务 4 — 阅读模式 + 进度条 + 专注模式
5. 任务 4.5 — 章节导航（新增）
6. 任务 5 — 高亮 + 笔记系统
7. 任务 6 — Obsidian 同步
8. 任务 7 — 自动保存进度
9. 任务 8 — 设置面板（含深色主题）
10. 任务 9 — 文件上传

---

## 验证计划

- [ ] 打开 `index.html`，首页正常显示
- [ ] 粘贴一段中文文本，进入阅读模式，进度条可见
- [ ] 按 F 进入专注模式，按 Esc 退出
- [ ] 专注模式下点击屏幕顶部/底部边缘，也可退出
- [ ] 选中一段文字，弹出颜色选择器，选择后文字高亮，笔记面板有记录
- [ ] 点击笔记输入内容，刷新页面，笔记保留（LocalStorage）
- [ ] 点击"同步 Obsidian"，触发文件下载或目录选择器
- [ ] 粘贴一个 URL，抓取并净化内容（需网络）
- [ ] 上传一个 .md 文件，内容正确显示
- [ ] 工具栏点击"目录"按钮，侧边出现 H1/H2 章节列表，点击跳转
- [ ] 设置中切换深色主题，背景和文字颜色变化
