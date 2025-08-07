# Poe XAI Bot (English)

This is an Express.js-based Poe bot server that uses the x.ai (Grok) API to generate responses. This bot is intended as an example to demonstrate how to build a full-featured Poe bot according to the latest Poe Protocol Specification.

## Features

-   **Fully Poe Protocol Compliant**: Supports `query` and `settings` request types.
-   **Streaming Responses**: Streams responses in real-time via Server-Sent Events (SSE).
-   **Conversation Context**: Sends the full conversation history to the Grok API for contextual responses.
-   **Suggested Replies**: Provides suggested follow-up questions after each response.
-   **Detailed Error Handling**: Reports detailed error information to the Poe server.
-   **Configurable**: Declares its capabilities to Poe via the `settings` endpoint.

## Project Structure

```
.
├── api/
│   └── index.py        # Placeholder API for Vercel deployment
├── index.js            # Main Express.js server file
├── package.json        # Project dependencies and scripts
└── vercel.json         # Vercel deployment configuration file
```

-   `index.js`: This is the core of the project, containing all the logic for the Express server that handles requests from Poe and interacts with the x.ai API.
-   `api/index.py`: This is a placeholder Python API for Vercel deployment and is not used in this project.
-   `package.json`: Defines the project's dependencies (Express, Axios) and start scripts.
-   `vercel.json`: Vercel's configuration file, used to redirect all requests to the `index.js` server.

## Installation

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd poe-xai-bot
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

## Configuration

Before running the server, you need to set an environment variable to store your x.ai API key.

1.  **Get your X.AI API Key**:
    Obtain an API key from your x.ai developer account.

2.  **Set the environment variable**:
    You can create a `.env` file to store your API key.

    Create a file named `.env` in the project root and add the following content:
    ```
    XAI_API_KEY=your_xai_api_key_here
    ```

    *Note: `index.js` does not currently use `dotenv`, so you will need to load this variable manually when starting the server, or modify the code to support `dotenv`.*

    Alternatively, you can set the environment variable directly in the command line when starting the server:
    ```bash
    XAI_API_KEY=your_xai_api_key_here npm start
    ```

## Running the Server

To start the server, run the following command:

```bash
npm start
```

The server will start at `http://localhost:3000`.

## Deploying on Poe

To connect this bot to Poe, you need to create a server bot on Poe and set the server URL to the URL of your deployed application.

1.  **Deploy the application**:
    You can deploy this application to Vercel, Heroku, or any other platform that supports Node.js. For Vercel, you can use the provided `vercel.json` file for deployment.

2.  **Create a bot in Poe**:
    -   Go to the [Poe Creator Page](https://creator.poe.com/).
    -   Create a new server bot.
    -   In the server URL field, enter the URL of your deployed application.
    -   Poe will send a `settings` request to your server to verify it and get its capabilities.

## API Compliance Changelog

This repository has been updated to comply with the latest Poe API specification, including:

-   **Request Handler Refactoring**: Uses a `switch` statement to handle different request types.
-   **`settings` Endpoint**: Implemented the `settings` endpoint to declare bot capabilities.
-   **Full Conversation History**: The `query` handler now sends the full conversation history.
-   **Suggested Replies**: Sends `suggested_reply` events after a response.
-   **Improved Error Handling**: Includes `error_type` and `raw_response` in error events.

---

# Poe XAI 机器人 (中文)

这是一个基于 Express.js 的 Poe 机器人服务器，它使用 x.ai (Grok) 的 API 来生成响应。该机器人旨在作为一个示例，展示如何根据最新的 Poe 协议规范构建一个功能齐全的 Poe 机器人。

## 特性

-   **完全兼容 Poe 协议**: 支持 `query` 和 `settings` 请求类型。
-   **流式响应**: 通过服务器发送事件 (SSE) 实时流式传输响应。
-   **会话上下文**: 将完整的会话历史发送给 Grok API，以获得有上下文的响应。
-   **建议回复**: 在每次响应后提供建议的后续问题。
-   **详细的错误处理**: 向 Poe 服务器报告详细的错误信息。
-   **可配置**: 通过 `settings` 端点向 Poe 声明其功能。

## 项目结构

```
.
├── api/
│   └── index.py        # Vercel 部署的占位符 API
├── index.js            # Express.js 服务器主文件
├── package.json        # 项目依赖和脚本
└── vercel.json         # Vercel 部署配置文件
```

-   `index.js`: 这是项目的核心，包含了 Express 服务器的全部逻辑，用于处理来自 Poe 的请求并与 x.ai API 交互。
-   `api/index.py`: 这是一个用于 Vercel 部署的占位符 Python API，在本项目中未使用。
-   `package.json`: 定义了项目的依赖项 (Express, Axios) 和启动脚本。
-   `vercel.json`: Vercel 的配置文件，用于将所有请求重定向到 `index.js` 服务器。

## 安装

1.  **克隆代码库**:
    ```bash
    git clone <repository-url>
    cd poe-xai-bot
    ```

2.  **安装依赖**:
    ```bash
    npm install
    ```

## 配置

在运行服务器之前，您需要设置一个环境变量来存储您的 x.ai API 密钥。

1.  **获取 X.AI API 密钥**:
    从您的 x.ai 开发者帐户获取 API 密钥。

2.  **设置环境变量**:
    您可以创建一个 `.env` 文件来存储您的 API 密钥。

    在项目根目录下创建一个名为 `.env` 的文件，并添加以下内容:
    ```
    XAI_API_KEY=your_xai_api_key_here
    ```

    *注意: `index.js` 目前不使用 `dotenv`，所以您需要在启动服务器时手动加载此变量，或者修改代码以支持 `dotenv`。*

    或者，您可以在启动服务器时直接在命令行中设置环境变量:
    ```bash
    XAI_API_KEY=your_xai_api_key_here npm start
    ```

## 运行

要启动服务器，请运行以下命令:

```bash
npm start
```

服务器将在 `http://localhost:3000` 上启动。

## 在 Poe 上部署

要将此机器人连接到 Poe，您需要在 Poe 上创建一个服务器机器人，并将服务器 URL 设置为部署此应用程序的 URL。

1.  **部署应用**:
    您可以将此应用程序部署到 Vercel、Heroku 或任何其他支持 Node.js 的平台。对于 Vercel，您可以使用提供的 `vercel.json` 文件进行部署。

2.  **在 Poe 中创建机器人**:
    -   转到 Poe 的[创建者页面](https://creator.poe.com/)。
    -   创建一个新的服务器机器人。
    -   在服务器 URL 字段中，输入您部署的应用程序的 URL。
    -   Poe 将向您的服务器发送一个 `settings` 请求以验证并获取其功能。

## API 合规性更新日志

此代码库已更新，以符合最新的 Poe API 规范，包括:

-   **请求处理程序重构**: 使用 `switch` 语句处理不同的请求类型。
-   **`settings` 端点**: 实现了 `settings` 端点以声明机器人功能。
-   **完整的会话历史**: `query` 处理程序现在发送完整的会话历史。
-   **建议回复**: 在响应后发送 `suggested_reply` 事件。
-   **改进的错误处理**: 在错误事件中包含 `error_type` 和 `raw_response`。
