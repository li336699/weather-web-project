智能天气预报网页课程作业
一、项目简介
基于HTML5、CSS3、ES6原生JavaScript开发天气预报网页，调用OpenWeather免费天气API，完成3项基础功能、2项加分功能，页面适配移动端与电脑端。

二、开发技术栈
- HTML5：语义化页面结构搭建
- CSS3：Flex、Grid响应式布局、CSS动画
- JavaScript ES6：箭头函数、async/await、解构赋值
- Fetch API：原生异步请求天气接口
- Web API：Geolocation定位、localStorage本地存储

## 三、页面结构 HTML 代码说明
1. 响应式基础代码
```html
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

作用：统一中文编码，移动端自动适配屏幕宽度，实现响应式基础。

2. HTML5 语义化标签

```
<header class="page-header"></header>
<footer></footer>
```

作用：区分页面头部、页脚，文档结构清晰，符合作业 HTML5 规范。

3. 搜索模块 DOM

```
<div class="search-box">
    <input id="cityInput" placeholder="搜索城市名称">
    <span id="searchBtn">🔍</span>
</div>
```

作用：承载输入框与搜索按钮，实现城市搜索页面结构。

4. 天气动态渲染容器

```
<div class="forecast-row" id="forecastWrap"></div>
```

作用：空白容器，由 JS 动态生成 5 天天气卡片，不写静态页面，灵活渲染数据。

## 四、样式布局 CSS 代码说明

1. 全局样式重置

```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

作用：清除浏览器默认边距，统一盒模型，消除设备显示差异。

2. 渐变动画背景

```
body {
    background: linear-gradient(-45deg, #0F172A, #1A103D);
    animation: bgLoop 16s ease infinite;
}
@keyframes bgLoop{}
```

作用：纯 CSS 实现无限流动渐变背景，美化页面无需图片。

3. 响应式 Flex 横向布局

```
.forecast-row {
    display: flex;
    gap: 14px;
    overflow-x: auto;
}
```

作用：天气卡片横向排列，手机端支持左右滑动查看多日预报。

4. Grid 自适应布局

```
.stat-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
}
```

作用：页面卡片自动根据屏幕宽度调整列数，大屏多列、手机单列。

5. 磨砂玻璃卡片样式

```
background: rgba(30, 41, 59, 0.75);
backdrop-filter: blur(8px);
border-radius: 12px;
```

作用：半透明模糊卡片，现代化 UI 视觉效果。

## 五、交互逻辑 JavaScript 代码说明（ES6）

1. 加分功能：本地持久化缓存

```
window.addEventListener('load', () => {
    const lastCity = localStorage.getItem("lastWeatherCity");
    if(lastCity) forceSearch(lastCity);
})
```

作用：页面打开自动读取上次搜索城市，刷新页面不丢失记录。

2. 基础功能：城市搜索 + 非空校验

```
const forceSearch = (city) => {
    if(!city.trim()) showMsg("输入不能为空");
    else getWeatherData(city);
}
// 绑定两种搜索方式
searchBtn.onclick = ()=>forceSearch(cityInput.value);
cityInput.onkeydown = e=>e.key=="Enter"&&forceSearch(cityInput.value);
```

作用：支持点击、回车搜索，校验空白输入，满足作业基础需求。

3. 加分功能：浏览器定位
navigator.geolocation.getCurrentPosition(async (pos) => {
    const {latitude, longitude} = pos.coords;
    const res = await fetch(`天气接口?lat=${latitude}&lon=${longitude}`);
})
```

作用：调用浏览器定位 API，ES6 解构提取经纬度，自动查询本地天气。

4. 基础功能：Fetch 异步请求天气数据

```
async function getWeatherData(cityName) {
    const res = await fetch(`https://api.openweathermap.org/data/forecast?q=${cityName},CN`);
    const data = await res.json();
    // Set去重日期，只保留5天
    const dateSet = new Set();
}
作用：原生 Fetch 请求接口，async/await 简化异步代码，自动筛选 3-5 天预报数据。

5. 基础功能：动态渲染天气卡片

```
function renderForecastCard(list) {
    forecastWrap.innerHTML = list.map((item,idx)=>`
        <div class="day-card ${idx===0?'today-card':''}">
            <p>${item.main.temp_min}℃ / ${item.main.temp_max}℃</p>
        </div>
    `).join("");
}
作用：循环生成天气卡片，当日卡片高亮，动态展示温度、天气图标。