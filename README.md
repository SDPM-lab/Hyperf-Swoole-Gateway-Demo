# Hyperf Swoole Gateway Demo

Demo service in microservice architecture

以 [Hyperf](https://hyperf.io) 3.0 與 Swoole 建立的 API Gateway 範例。Gateway 對外提供 HTTP 介面，收到 `GET /products` 時透過 Consul 找到名為 `ProducthService` 的商品服務，再以 RPC（`hyperf/rpc-multiplex`）呼叫該服務並回傳結果。本專案只包含 Gateway 端，不包含商品服務本身。

另有以 Swow 引擎實作的同類範例：[SDPM-lab/Hyperf-Swow-Gateway-Demo](https://github.com/SDPM-lab/Hyperf-Swow-Gateway-Demo)。

## 專案狀態

本專案最後一次更新為 2023-10-30，目前已不再維護，僅供參考與教學使用。

## 需求

- Docker 與 Docker Compose
- 一個可連線的 Consul，且已註冊名為 `ProducthService` 的服務（提供 `index` 方法）

映像以 `hyperf/hyperf:8.1-alpine-v3.18-swoole-v5.0` 為基底（PHP 8.1、Swoole 5.0）；`composer.json` 要求 PHP >= 8.0。

## 設定

Consul 位址寫在 `config/autoload/services.php`，啟動前請改成你自己的 Consul：

- `consumers[0].registry.address`：Gateway 從哪個 Consul 取得 `ProducthService` 的節點
- `drivers.consul.uri`：服務治理元件使用的 Consul 位址（預設為 `http://host.docker.internal:8500`）

其他與服務呼叫相關的設定（協定、負載平衡 `random`、逾時、連線池）也都在同一個檔案中。

## 指令

### 啟動環境

```bash
docker compose up --build
```

或

```bash
docker compose up -d
```

當你執行 `docker compose up` 後，將自動打開伺服器。服務名稱為 `hyperf-gateway`，容器內的 9501 埠會對應到本機的 `8080` 埠，啟動指令為 `php /opt/www/bin/hyperf.php start`。

`docker-compose.yml` 會把專案目錄掛載到容器內的 `/opt/www`，因此建置映像時安裝的 `vendor/` 會被覆蓋。若專案目錄中還沒有 `vendor/`，請先安裝依賴：

```bash
docker compose run --rm --entrypoint composer hyperf-gateway install
```

### 關閉開發環境

```bash
docker compose down
```

## API

| 方法 | 路徑 | 說明 |
| --- | --- | --- |
| `GET`、`POST`、`HEAD` | `/` | 回傳 `{"method": ..., "message": "Hello {user}."}`，`user` 參數預設為 `Hyperf` |
| `GET` | `/products` | 呼叫 `ProducthService` 的 `index` 方法，回傳 `{"products": ...}` |

```bash
curl http://localhost:8080/
curl http://localhost:8080/products
```

## 專案結構

```
app/
├── Controller/
│   ├── IndexController.php     # GET /
│   └── ProductController.php   # GET /products
└── JsonRpc/
    ├── ProductInterface.php    # 商品服務介面
    └── Product.php             # 商品服務的 RPC 客戶端（serviceName: ProducthService）
config/
├── routes.php                  # 路由
└── autoload/
    ├── server.php              # HTTP 伺服器（9501 埠）
    └── services.php            # 服務消費者與 Consul 設定
test/Cases/ExampleTest.php      # 範例測試
Dockerfile
docker-compose.yml
```

`composer.json` 中提供 `composer test`（PHPUnit）、`composer analyse`（PHPStan）與 `composer cs-fix` 等腳本。

## 授權

本專案以 Hyperf skeleton 為基礎，採用 MIT 授權，詳見 [LICENSE](LICENSE)。
