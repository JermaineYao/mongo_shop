# 陶釉坊 | Coloured Glaze Workshop — Backend API

陶釉坊商城前台與管理後台的共用 REST API，為個人開發作品。以 Node.js、Express 與 MongoDB 實作會員、商品、收藏、購物車及訂單等業務邏輯，並將資料處理與前端視覺設計分離。

## Features

- 會員及管理員相關帳號操作、登入／登出與密碼重設。
- JWT Cookie 身分驗證及受保護的 API 路由。
- 商品資料查詢與管理、分類及圖片相關操作。
- 收藏、購物車及訂單資料處理。
- Zod Schema 輸入驗證及 MongoDB 資料儲存。
- AWS S3 圖片儲存相關功能及 Email 密碼重設流程。

## Tech Stack

| Category                    | Technology                                                          |
| --------------------------- | ------------------------------------------------------------------- |
| Runtime                     | Node.js                                                             |
| Framework                   | Express 4                                                           |
| Database                    | MongoDB (Node.js Driver 6)                                          |
| Authentication              | JSON Web Token, Cookie Parser, bcryptjs                             |
| Validation                  | Zod 4, MongoDB Schema Validation                                    |
| Security-related middleware | Helmet, express-rate-limit, CORS, express-mongo-sanitize, xss-clean |
| Storage                     | AWS S3                                                              |
| Email                       | Nodemailer                                                          |
| Deployment                  | Vercel                                                              |

## System Architecture

```mermaid
flowchart LR
    A[Nuxt / Vue Storefront] --> C[Express REST API]
    B[React Admin Panel] --> C
    C --> D[(MongoDB)]
    C --> E[AWS S3]
    C --> F[Email Service]
```

```text
├── app.js          # Express 設定、Middleware、路由與錯誤處理
├── index.js        # 應用程式入口與資料庫連線
├── controller/     # 業務邏輯與身分驗證
├── route/          # REST API 路由
├── schema/         # Zod / MongoDB Schema
├── utils/          # DB、S3、Email、驗證與錯誤處理工具
├── views/          # Email 樣板
└── vercel.json     # Vercel 部署設定
```

## Getting Started

建議使用 Node.js 22 LTS 相容版本及 npm，並準備隔離的 MongoDB 測試資料庫。專案使用 Vercel Dev 作為開發入口，須另備 Vercel CLI 及適當的專案設定。

```bash
git clone https://github.com/JermaineYao/mongo_shop.git
cd mongo_shop
npm install
```

### Environment Variables

建立本機 `.env`，依自己的測試服務填入設定。下列為從原始碼確認的主要變數；所有值皆為示意，並非可直接使用的正式設定。

```dotenv
NODE_ENV=dev
DB=<your-test-mongodb-connection-string>
JWT_SECRET=<your-own-long-random-secret>
JWT_EXPIRES_IN=1h
URLF=http://localhost:3000
URLP=http://localhost:5173

S3_SECRET_KEY_ID=<your-test-access-key-id>
S3_SECRET=<your-test-secret-access-key>
S3_REGION=<your-bucket-region>
s3_BUCKET_NAME=<your-test-bucket-name>

EMAIL_FROM=<your-test-sender-email>
EMAIL_HOST=<your-smtp-host>
EMAIL_PORT=<your-smtp-port>
EMAIL_USERNAME=<your-test-smtp-username>
EMAIL_PASSWORD=<your-test-smtp-password>
```

`DB` 需指向隔離的測試 MongoDB；程式使用 `shop` 資料庫。CORS 來源需與前台及後台實際網址一致。S3 及 Email 功能需額外設定相應的測試服務。上述並非經完整重建驗證的設定清單，請依實際程式與部署環境調整。

### Start Development Server

```bash
npm run dev
```

如需配合商城前台預設 Proxy 的連接埠，可嘗試指定 Vercel Dev 連接埠：

```bash
npm run dev -- --listen 1000
```

依終端機顯示的網址操作。首次使用 Vercel CLI 可能需登入及設定專案。本機完整啟動、資料庫初始化與測試資料建置尚未重新驗證；不建議連接正式資料庫進行測試。

## API Example

```http
GET /api/v1/user/my_account
```

未登入時的實測回應：

```http
HTTP/1.1 401 Unauthorized
```

```json
{
  "status": "failed",
  "message": "未登入"
}
```

## Security & Data Validation

- 受保護的會員 API 使用 JWT 驗證，並查詢對應會員；會員查詢時排除密碼欄位。
- 手機號碼更新透過 Zod Schema 驗證，不合法資料的處理分支回傳 HTTP 400。
- Cookie 設有 HttpOnly，並依環境設定 Secure 與 SameSite。
- 已註冊 Helmet、Rate Limit、CORS 及資料清理相關 Middleware；完整防護效果仍需測試。
- JWT Secret、MongoDB 連線資訊、AWS 及 Email 憑證由環境變數提供，不應提交至版本控制。

本專案已進行指定會員資料頁面的 XSS、輸入驗證及未登入 API 存取測試。測試範圍有限；角色授權、CSRF、快取策略、Middleware 順序與完整後端驗收仍需確認，不宣稱已通過完整資安稽核。

## Related Repositories

- [Storefront — Nuxt / Vue](https://github.com/JermaineYao/mongo_shop_admin_front)
- [Admin Panel — React](https://github.com/JermaineYao/mongo_shop_admin_panel)
- [Backend API — Node.js / Express / MongoDB](https://github.com/JermaineYao/mongo_shop)

## Environment Variables

本專案透過環境變數管理資料庫連線、JWT 身分驗證、AWS S3 及郵件服務等相關設定。

基於資訊安全考量，Repository 不包含實際的環境變數設定及服務存取憑證。

若需於本機執行，請參考 `.env.example` 建立 `.env`，並自行設定測試環境所需的服務及憑證。

本專案亦提供已部署的線上展示環境，可直接透過商城前台進行功能體驗。

- Live Demo：https://mongo-shop-admin-front.vercel.app/

## Project Status

個人作品與產品原型，並非已完成完整商業營運及資安驗證的服務。
