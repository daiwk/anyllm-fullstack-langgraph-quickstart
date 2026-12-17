# anyllm-fullstack-langgraph-quickstart

## 简介

基于[google-gemini/gemini-fullstack-langgraph-quickstart](https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart)

主要做了如下几个改动：
1. 支持本地llm(例如lm-studio启动一个qwen2.5-coder-7b-instruct),同时把gemini的api接口改成了openai形式的接口【这个代码全是codex帮改的】
2. 网页搜索使用 Google Custom Search JSON API。代码中的 DuckDuckGo（DDGS）调用已注释，不会自动回退。【这个代码是在codex改完的基础上，参考[https://github.com/leptonai/search_with_lepton/blob/main/search_with_lepton.py](https://github.com/leptonai/search_with_lepton/blob/main/search_with_lepton.py)里的google search api改的，只是我之前试过了google的所以复制了这个，当然里面还有别的search api，可以后续再试试】
3. 为了方便完全的本地调试，删掉了一些docker相关的东西

## 使用方式

> **Google 搜索 API 停用提醒：** [Google 已停止向新用户开放 Custom Search JSON API，并将于 2027 年 1 月 1 日停用该服务](https://developers.google.com/custom-search/v1/overview?hl=en#pricing)。本项目的网页搜索仍依赖该 API，即使模型在本地运行也是如此。下面的 Google 配置仅供已有 API 权限的用户在停用前使用；新用户请跳过申请，不要按这套配置尝试运行网页搜索。

1. python版本需要是3.11以上
2. **旧版 Google 搜索配置（仅限已有权限的用户）：** 使用现有的 API key 和搜索引擎 ID（CX），分别填入 `GOOGLE_SEARCH_API_KEY` 和 `GOOGLE_SEARCH_CX`。
3. LANGSMITH_API_KEY这个可选，去langchain官网可以搞到
4. 参考 `backend/.env.example` 创建 `backend/.env`，配置本地模型的 `OPENAI_API_BASE` 和 `OPENAI_API_KEY`。Google 搜索变量只填已有凭据，`LANGSMITH_API_KEY` 按需填写。
5. 去backend目录，执行```pip3 install .```
6. 安装node.js，去frontend目录，执行```npm install```
7. 回到主目录，执行```make dev```，打开```http://localhost:5173/app/```；网页搜索仍受上述 API 限制。

demo1

![](./demo.jpeg)

demo2

![](./demo2.jpeg)


## Star History

<a href="https://star-history.com/#daiwk/anyllm-fullstack-langgraph-quickstart&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=daiwk/anyllm-fullstack-langgraph-quickstart&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=daiwk/anyllm-fullstack-langgraph-quickstart&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=daiwk/anyllm-fullstack-langgraph-quickstart&type=Date" />
 </picture>
</a>

