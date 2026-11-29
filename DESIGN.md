# TreeCargo 高级交互设计说明

单文件应用（`index.html`），无依赖、无构建。以下按模块记录实现方式与核心代码。

---

## 1. 流体尺寸系统

**目标**：尺寸连续插值，无 `@media` 宽度断点；仅结构性变化用容器查询。

### 1.1 clamp 令牌

`:root` 中统一定义，360px 取下限、1200px 取上限，斜率 = (max−min)/8.4：

```css
--fl-page-x:clamp(14px,1.667vw + 8px,28px);
--fl-card-px:clamp(16px,1.667vw + 10px,30px);
--fl-card-r:clamp(20px,1.43vw + 14.9px,32px);
--fl-gap:clamp(10px,1.1vw + 6px,16px);
--fl-h1:clamp(17.5px,0.36vw + 16.2px,21px);
--fl-dock-icon:clamp(23px,0.24vw + 22.1px,26px);
--fl-dock-w:min(520px,calc(100vw - 2 * var(--fl-dock-gap)));
```

所有圆角、内边距、间隙、字号、图标尺寸都引用令牌；派生尺寸用 `calc()`（如 logo 圆角 `calc(var(--fl-logo) * .27)`）。

### 1.2 容器查询（只处理离散结构）

容器宿主：`.topbar`（`top`）、`.card`（`card`）、`.cfg-layer`（`cfg`）、`.preset`（`preset`）。

```css
@container card (max-width:600px){ /* 自测表降级为卡片、清单隐藏次要列 */ }
@container card (max-width:620px){ .tree-hint{display:none} }
@container top  (max-width:640px){ .theme-seg span{display:none} }
@container cfg  (max-width:720px){ /* 配置面板 → 底部抽屉 */ }
```

`main` 刻意**不设** `container-type`：`contain:layout` 会新建层叠上下文，打乱搜索下拉与 Dock 的层级。

### 1.3 auto-fit 列数

```css
.grid-2{grid-template-columns:repeat(auto-fit,minmax(min(100%,clamp(430px,44vw,480px)),1fr))}
.preset-row{grid-template-columns:repeat(auto-fit,minmax(min(100%,clamp(96px,22cqi,150px)),1fr))}
.kv{grid-template-columns:repeat(auto-fit,minmax(min(100%,clamp(116px,15cqi,150px)),1fr))}
```

`min(100%, …)` 防止超窄屏下限大于容器导致溢出。

### 1.4 性能约定

- `backdrop-filter` 值恒定（Dock 20px / 透镜 18px），不随视口变化。
- 动画只用 `transform` / `opacity` / `clip-path`。
- 两处 `resize` 监听用 rAF 合并读写布局。

---

## 2. 液态玻璃 Dock

### 2.1 三层结构

| 层 | 元素 | 作用 |
|---|---|---|
| Base | `.dock-track` | 灰色图标与文字，真实可点击按钮 |
| Lens | `.dock-lens` | 半透明高亮胶囊，跟随指针做液态形变 |
| Glow | `.dock-glow` | 蓝色图标副本，用 `clip-path` 只露出透镜区域 |

高亮层在 JS 中克隆按钮生成，去掉 ARIA 属性并设 `tabindex=-1`，避免辅助技术读到重复项：

```js
for(var c=0;c<bs.length;c++){
  var clone=bs[c].cloneNode(true);
  clone.removeAttribute('role');
  clone.removeAttribute('aria-selected');
  clone.removeAttribute('aria-controls');
  clone.setAttribute('tabindex','-1');
  glow.appendChild(clone);
}
```

玻璃质感：渐变半透明背景 + `backdrop-filter:blur(20px) saturate(185%)` + 三层阴影；`.dock{overflow:hidden}` 把拉伸的透镜裁在胶囊内。

### 2.2 透镜定位（连续跟随）

```css
--lens-w:calc((var(--fl-dock-w) - 2 * var(--fl-dock-px) - 6px)/4 + var(--fl-dock-px) + 2px);
.dock-glow{
  clip-path:inset(0px
    calc(100% - var(--lens-x) - var(--lens-w) * var(--lens-sx) / 2) 0px
    calc(var(--lens-x) - var(--lens-w) * var(--lens-sx) / 2) round var(--lens-radius));
  transition:clip-path 320ms cubic-bezier(.22,1,.36,1);
}
.dock-lens{
  width:var(--lens-w);
  transform:translate3d(var(--lens-x),0,0) translateX(-50%)
            scaleX(var(--lens-sx)) scaleY(var(--lens-sy));
}
```

透镜宽度与格子宽同源推导；实测透镜中心与图标中心偏差 0px（390/768/1280）。

拖拽中间帧要读取 Dock 的实际缩放，把屏幕坐标换算回未缩放坐标：

```js
function dockScale(){
  var t=getComputedStyle(dock).transform;
  return new DOMMatrixReadOnly(t).a || 1;
}
function placeLens(item){
  var m=metrics(), tr=item.querySelector('.dock-icon').getBoundingClientRect();
  setLensX((tr.left+tr.width/2-m.rect.left)/m.scale-dock.clientLeft,false);
}
```

### 2.3 液态拉伸（速度驱动）

采样指针速度写 `stretch`，rAF 衰减：

```js
var v=Math.abs(clientX-lastMoveX)/dt;
stretch=Math.max(stretch,Math.min(1,v/2.0));
function applyLensShape(){
  lensSx=edgeBase*(1+0.28*stretch);   // 横向拉长
  lensSy=1-0.11*stretch;              // 纵向压扁
  dock.style.setProperty('--lens-sx',lensSx.toFixed(4));
  dock.style.setProperty('--lens-sy',lensSy.toFixed(4));
}
function stretchTick(){
  stretch*=0.87;                      // 停手后自然回落
  applyLensShape();
  stretchRAF=requestAnimationFrame(stretchTick);
}
```

触到两端时 `edgeBase=0.955`，整体轻微压缩。松手先归位形状，再挂 `.is-releasing` 走果冻回弹：

```css
.dock.is-releasing .dock-lens{
  transition:transform 400ms cubic-bezier(.34,1.56,.64,1),opacity 220ms ease-out;
}
```

### 2.4 交互状态

- 按压：`--dock-s:1.045`，`transform-origin:50% 100%`。
- 长按 `DRAG_HOLD=130ms` 且横向位移 >6px 才进入拖拽；纵向滑动直接让位页面滚动。
- 拖拽中禁用透镜与高亮层的 transition，保证跟手；松手后抑制一次 `click`，避免误切页签。
- 键盘：`←/→/↑/↓/Home/End` 切页签，ARIA `tablist/tab/tabpanel` 完整。

---

## 3. 深浅色主题切换

### 3.1 三态与防闪白

`light` / `dark` / `auto`（读 `prefers-color-scheme`，并实时跟随系统变化）。`<head>` 内联脚本先落色，避免深色偏好下闪一帧白色：

```html
<script>
(function(){
  try{
    var m=localStorage.getItem('bintree.theme')||'light';
    var dark=m==='dark'||(m==='auto'&&window.matchMedia&&window.matchMedia('(prefers-color-scheme: dark)').matches);
    document.documentElement.setAttribute('data-theme',dark?'dark':'light');
    document.documentElement.style.colorScheme=dark?'dark':'light';
  }catch(e){}
})();
</script>
```

`paintTheme()` 更新 `data-theme`、每个分段按钮的 `aria-checked` 与 `tabIndex`；`applyThemeMode()` 负责写 localStorage。

深色变量用 `:root[data-theme="dark"]{ --bg:…; --card:…; --shadow:… }` 覆盖，玻璃层单独覆盖渐变与阴影。注意特异度：`:root[data-theme="dark"] .node .ball`（4 词）会压过 `.node.hl .ball`（3 词），需要在深色块中补齐 `.edge.active` / `.node.pv` / `.node.enter` 等覆盖。

### 3.2 SVG 置换滤镜液态遮罩（核心）

用 View Transitions 拍新旧两张快照，只给 `::view-transition-new(root)` 加动态 mask，从点击位置扩散单圈波纹；默认动画全部关掉：

```css
::view-transition-old(root),::view-transition-new(root){animation:none;mix-blend-mode:normal}
::view-transition-new(root){
  z-index:2;pointer-events:none;
  mask-image:var(--theme-wave-mask,none);
  mask-size:100% 100%;mask-mode:alpha;
}
```

每帧生成一张 data-URI SVG：180 点正弦路径（8 波 + 3 波低频调制，幅度上限 3.2px），经 `feTurbulence` + `feDisplacementMap(scale=3.6)` + 高斯模糊，得到柔和波浪边缘：

```js
var THEME_WAVE_MS=900;
function themeWaveMask(cx,cy,r,W,H,phase){
  var amp=r>2?Math.min(3.2,r*0.02):0;
  var N=180, pts=[];
  for(var i=0;i<N;i++){
    var a=i/N*Math.PI*2;
    var rr=r+Math.sin(a*8+phase)*amp+Math.sin(a*3-phase*0.72)*amp*0.42;
    pts.push((cx+Math.cos(a)*rr).toFixed(2)+' '+(cy+Math.sin(a)*rr).toFixed(2));
  }
  var svg="<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 "+W+" "+H+"'>"+
    "<defs><filter id='w' x='-8%' y='-8%' width='116%' height='116%'>"+
    "<feTurbulence type='fractalNoise' baseFrequency='0.012 0.02' numOctaves='1' seed='7' result='n'/>"+
    "<feDisplacementMap in='SourceGraphic' in2='n' scale='3.6' xChannelSelector='R' yChannelSelector='G'/>"+
    "<feGaussianBlur stdDeviation='1'/></filter></defs>"+
    "<path d='M"+pts.join('L')+"Z' fill='#fff' filter='url(#w)'/></svg>";
  return 'url("data:image/svg+xml,'+encodeURIComponent(svg)+'")';
}
```

扩散与清理：

```js
var rect=seg.getBoundingClientRect(), cx=rect.left+rect.width/2, cy=rect.top+rect.height/2;
var maxR=Math.hypot(Math.max(cx,W-cx),Math.max(cy,H-cy))+20;
var vt=document.startViewTransition(function(){ applyThemeMode(mode); });
vt.ready.then(function(){
  // 用空动画撑住伪元素时长，否则 View Transition 会提前结束
  hold=rootEl.animate({opacity:[1,1]},{duration:THEME_WAVE_MS,easing:'linear',fill:'both',
                       pseudoElement:'::view-transition-new(root)'});
  function frame(now){
    var p=Math.min(1,(now-t0)/THEME_WAVE_MS);
    var e=1-Math.pow(1-p,2.4);       // 前段跟手，末尾不拖沓
    rootEl.style.setProperty('--theme-wave-mask',themeWaveMask(cx,cy,maxR*e,W,H,p*Math.PI*1.15));
    if(p<1) raf=requestAnimationFrame(frame);
  }
  raf=requestAnimationFrame(frame);
});
vt.finished.then(cleanup,cleanup);   // 移除遮罩 + 取消 hold + 清引用
```

关键防护：

- `themeVtSeq` 序号 + `skipTransition()` 处理连点，旧动画的帧与清理直接退出。
- `prefers-reduced-motion` / 不支持 View Transitions / 同色切换 → 直接 `applyThemeMode()`。
- `try/catch` 包住 `startViewTransition`，失败也正常切主题并清遮罩。
- 550ms → 900ms 为最终时长（用户要求放慢）。

### 3.3 不干扰树图

遮罩只作用于 `::view-transition-new(root)` 这一层快照，且不修改树图 DOM、SVG 结构或遍历状态；动画结束后变量被移除，树图恢复原生渲染。

---

## 4. 树图微动效与倍速

```css
/* 双层水波纹：halo 与 ripple 相隔半个周期 */
.node.hl .halo{animation:haloPulse 1.8s ease-out infinite}
.node.hl .ripple{animation:haloPulse 1.8s ease-out .9s infinite}
@keyframes haloPulse{0%{opacity:.62;transform:scale(.92)}72%{opacity:0;transform:scale(1.88)}}

/* 边：描线入场 + 光流循环，pathLength=100 归一化 */
.edge.active{stroke-dasharray:100;animation:edgeDraw .38s ease-out both}
.edge.active + .edge-flow{opacity:.9;animation:edgeFlow 1.4s linear infinite}
@keyframes edgeFlow{from{stroke-dashoffset:0}to{stroke-dashoffset:-100}}
```

节点呼吸用 `filter:drop-shadow()` 关键帧；名称用 `paint-order:stroke` + 与背景同色的描边，防止连线穿过文字。`prefers-reduced-motion` 下全部动画关闭。

倍速控制（400ms/步为 1.0×）：

```js
var SPEED_BASE_MS=400, SPEED_MIN=0.5, SPEED_MAX=3.0;
function rawSpeedRate(){ /* step="any"，无挡位吸附 */ }
function speedRate(){ return Math.round(rawSpeedRate()*10)/10; }  // 生效按 0.1× 取整
function stepDelay(){ return Math.round(SPEED_BASE_MS/speedRate()); }
function paintSpeed(){
  var pct=(raw-SPEED_MIN)/(SPEED_MAX-SPEED_MIN)*100;  // 填充跟真实位置，不跳档
  el.style.setProperty('--sp-pct',pct.toFixed(2)+'%');
}
```

---

## 5. 卡片、页签与面板

弥散阴影（三层，深浅色各一套）：

```css
--shadow:0 24px 60px -30px rgba(31,41,55,.22),
         0 10px 28px -18px rgba(31,41,55,.12),
         0 2px 8px -4px rgba(31,41,55,.05);
.card{border-radius:var(--fl-card-r);box-shadow:var(--shadow);
      padding:var(--fl-card-py) var(--fl-card-px)}
```

页签切换：面板淡入 + 卡片错峰浮起，只用 transform/opacity：

```css
.tab-panel.active{animation:panelIn .44s cubic-bezier(.16,1,.3,1)}
.tab-panel.active > .card{animation:cardIn .52s cubic-bezier(.16,1,.3,1)}
.tab-panel.active > .card:nth-child(2){animation-delay:.05s}
```

节点配置面板：`.cfg-layer`（fixed、容器查询宿主）包住 absolute 的 mask 与 panel；窄容器时变底部抽屉。mask 必须显式 `pointer-events:auto`，否则继承 layer 的 `none` 会点不动。

### 5.1 后序汇总结果：进入视野才错峰入场

结果表渲染在「业务清单」页、位于首屏之下，如果按渲染时刻启动动画，等用户滑到那里动画早已播完。做法是渲染时只铺结构不播动画，用 `IntersectionObserver` 监听 `tbody`，进入可视区域后才加 `.agg-enter` 触发：

```css
#aggView tbody tr{opacity:0}            /* 未入场：占位但不可见 */
#aggView.agg-enter tbody tr{
  animation:aggRowIn .34s cubic-bezier(.16,1,.3,1) both;
  animation-delay:calc(var(--index,0) * 50ms);   /* 行索引由渲染时写入 */
}
@keyframes aggRowIn{from{opacity:0;transform:translateY(9px)}to{opacity:1;transform:none}}
```

```js
aggIO = new IntersectionObserver(function(es){
  if(es[0].isIntersecting){ box.classList.add('agg-enter'); aggIO.disconnect(); }
},{threshold:0,rootMargin:'0px 0px -8% 0px'});
aggIO.observe(box.querySelector('tbody'));
```

要点：

- `both` 而非 `backwards`——基础态 `opacity:0`，只有 forwards 才能把结束态保留住，否则动画一结束又变透明。
- `--index` 由渲染时写成 `<tr style="--index:n">`，间距 50ms，15 行约 0.7s 收尾。
- 表格边框改 `border-collapse:separate` + 单元格 `border-right/border-bottom`：折叠模式下最外侧边框由表格整体绘制，**不受行 `opacity` 影响**，未入场的行会露出「空网格」；顺带修掉了折叠模式把表格底边压成亚像素、最后一行缺一条横线的问题。
- `prefers-reduced-motion` 下行直接 `opacity:1`、无动画。

---

## 6. 自测结果表（视口溢出修复）

**问题**：长数字序列撑宽布局视口（390 → 825px），`position:fixed` 的 Dock 按被撑大的 ICB 定位，被顶到屏外。

**方案**：弃用 `<table>`，改 grid 伪表格（`role=table/row/cell`）；小容器降级为「一条结果一张卡」，用 `data-label` + `::before` 显示列名。

```css
.test-row{display:grid;
  grid-template-columns:46px minmax(150px,1fr) minmax(0,1.5fr) minmax(0,1.5fr) 62px}
@container card (max-width:600px){
  #testTable .test-row{display:block;border:1px solid var(--line);
    border-left:3px solid var(--green);border-radius:14px}
  #testTable .test-cell{display:grid;
    grid-template-columns:clamp(34px,8cqi,40px) minmax(0,1fr)}
  #testTable .test-cell::before{content:attr(data-label)}
}
```

长序列只在逗号后断行：`esc(v).replace(/,/g,',<wbr>')`，避免行首孤立逗号。卡片用 `var(--line)` / 半透明灰着色，深浅色都不会出现漏画的白色色块。

> 曾尝试 `<table>` + `overflow:auto` + `tr{display:block}`，Chrome 会把行背景按片段漏画，故改 grid。

---

## 7. 存档与导出（简要）

- 树序列化：`serializeNode/deserializeNode`，`localStorage['bintree.presets.v1']` 存 3 个预设，try/catch 降级内存。
- CSV 导出：`exportBizCSV()` 复用 `bizItems()`，UTF-8 BOM 开头，含汇总指标 + 明细，避免 Excel 中文乱码。

---

## 8. 踩坑记录

1. `[hidden]` 被 `display:flex` 覆盖 → 显式 `[hidden]{display:none}`。
2. `animation-fill-mode:both` 让无头截图整页 `opacity:0` → 去掉。
3. range 被全局 `input{border;padding}` 污染 → range 规则内显式清零。
4. 手机端媒体查询写在主规则前被覆盖 → 流体化后已移除。
5. 自测表宽内容撑视口 → 见 §6。
6. `main` 设 `container-type` 破坏层叠 → 见 §1.2。
7. 自建令牌名与引用名不一致使 `var()` 失效 → `getComputedStyle` 读取自定义属性为空可定位。
8. `gh api -f` 传嵌套对象开 Pages 报 422 → 改 `--input -` 传 JSON。

## 9. 验证手段

- CDP：`--remote-debugging-port` + Node 内置 WebSocket + `Emulation.setDeviceMetricsOverride` 采样几何与中间帧。
- 回归覆盖：320/360/390/480/560/600/640/700/719/721/768/900/1024/1200/1440 宽全部 `scrollWidth===clientWidth`；旧断点两侧差值 <0.1px。
- 交互回归：16 项自测、主题切换与遮罩清理、树图滚轮缩放、配置面板开关、四页签 Dock 对位，均无 JS 异常。
