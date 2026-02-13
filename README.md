# 股票可视化Web应用
这是一个基于Flask的Web应用程序，用于可视化股票市场数据，包括K线图和成交额图。它通过自定义模块获取和处理股票数据，主要默认聚焦于上证指数，但支持通过动态路由处理其他股票名称。

## 描述
该应用使用Flask作为后端框架，提供一个简单的Web界面来显示股票相关的图表。它集成了自定义的数据处理和可视化模块，用于导入、拆分和渲染股票数据成交互式图表。主要功能包括：
- 带有导航的主页。
- 多个 K 线图视图。
- 成交额（deal data）图表。
- 团队介绍页面。
此项目适用于教育目的、股票分析原型，或作为更高级金融可视化工具的基础。

## 功能
- 动态股票图表：为指定的股票名称生成K线图和折线图。
- 路由：处理GET请求，用于图表数据和HTML模版。
- 自定义模块：数据导入、拆分和可视化由独立的Python模块处理。
- 调试模式：开发时默认启动调试模式。

## 要求
- Python 3.x (测试于Python3.8)
- Flask (版本2.0+)
- 额外依赖:自定义模块所需的库，如文件“必要第三方软件包.txt”所示。

## 安装
1. 创建虚拟环境（推荐）：
   ```bash
   python -m venv venv
   source venv/bin/activate  # 在 Unix/macOS 上
   venv\Scripts\activate     # 在 Windows 上
   ```
2. 安装依赖:
   ```bash
   pip install -r requirements.txt
   ```

## 使用
1. 确保自定义模块 (DataProcessing.py、Visualization.py、getData.py) 位于项目目录或Python路径中。
2. 运行应用：
   ```bash
   python app.py
   ```
3. 在浏览器中打开 `http://127.0.0.1:5000/` 以访问主页。
4. 关键端点：
- `/` 或者 `/index` : 主页（渲染`index.html`）。
- `/kline`、`/kline1`、`/kline2`、`/kline3` : K线图页面(渲染相应的HTML模版)。
- `/get_kline/<stockName>`: 返回K线图的JSON数据（例如， `/get_kline/上证指数`）。
- `/deal_data`： 成交额页面(渲染 `deal_data.html`)。
- `/get_deal_data/<stockName>`: 返回成交额图表的JSON数据。
- `/team`: 团队介绍(渲染`team.html`)。

## 目录结构
```
stock-viz-flask/
├── app.py                  # 主 Flask 应用文件
├── DataProcessing.py       # 自定义数据导入和拆分模块
├── Visualization.py        # 自定义图表绘制模块
├── getData.py              # 自定义数据获取模块
├── templates/              # HTML 模板（例如，index.html、kline.html、deal_data.html、team.html）
├── static/                 # 静态文件（CSS、JS、图像——根据图表需要添加）
├── requirements.txt        # Python 依赖
├── data/                   # 数据存储目录（数据以Excel表格形式存储）
└── README.md               # 本文件
```

## 联系
如有问题，请联系我的邮箱：1730387093@qq.com