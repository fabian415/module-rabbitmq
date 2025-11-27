# Message MQTT/AMQP Project

這是一個整合了 Wails Vue 前端和 RabbitMQ MQTT/AMQP 訊息佇列的專案。

## 專案結構

- `frontend/` - Wails Vue 前端應用
- `examples/` - RabbitMQ MQTT/AMQP 範例程式碼
  - `host/` - 訊息發送端範例（AMQP 和 MQTT）
  - `client/` - 訊息接收端範例（AMQP 和 MQTT）

## RabbitMQ 範例

本專案包含完整的 RabbitMQ MQTT/AMQP 範例，詳細說明請參考 [examples/README.md](examples/README.md)。

### 快速開始

1. **啟動 RabbitMQ Broker：**
   ```bash
   docker-compose up -d
   ```

2. **執行範例：**
   - AMQP 範例：參考 `examples/README.md`
   - MQTT 範例：參考 `examples/README.md`

3. **訪問 Management UI：**
   - URL: http://localhost:15672
   - Username: `admin`
   - Password: `admin123`

## Wails 應用開發

### About

This is the official Wails Vue template.

You can configure the project by editing `wails.json`. More information about the project settings can be found
here: https://wails.io/docs/reference/project-config

### Live Development

To run in live development mode, run `wails dev` in the project directory. This will run a Vite development
server that will provide very fast hot reload of your frontend changes. If you want to develop in a browser
and have access to your Go methods, there is also a dev server that runs on http://localhost:34115. Connect
to this in your browser, and you can call your Go code from devtools.

### Building

To build a redistributable, production mode package, use `wails build`.
