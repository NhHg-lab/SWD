# Assignment 2 - Question Bank Management Application

Ứng dụng mở rộng từ Assignment 1, sử dụng Node.js, Express, MongoDB,
EJS, Handlebars, Axios và Bootstrap 5.

## Chức năng

- CRUD câu hỏi tại `/questions`.
- CRUD quiz tại `/quizzes`.
- Xem chi tiết quiz cùng các câu hỏi liên quan.
- Thêm hoặc gỡ câu hỏi có sẵn khỏi một quiz.
- REST API của Assignment 1 được giữ tại `/api/questions` và `/api/quizzes`.
- Handlebars là template engine mặc định; các trang CRUD sử dụng EJS.
- Axios được dùng trong route giao diện để gọi REST API.
- Hỗ trợ API HTTPS khi cung cấp certificate qua biến môi trường.

## Cài đặt và chạy

```powershell
Copy-Item .env.example .env
npm install
npm start
```

Mặc định ứng dụng chạy tại `http://localhost:3000`. MongoDB cần hoạt động tại
`mongodb://127.0.0.1:27017/SimpleQuiz`, hoặc chỉnh `MONGODB_URI` trong `.env`.

## Cấu trúc

```text
Project/
|-- config/                 # MongoDB và Axios API client
|-- controllers/            # REST API controllers
|-- middleware/             # API/UI error handling
|-- models/                 # Mongoose schemas
|-- public/css/             # Static CSS
|-- routes/
|   |-- index.js            # Home UI route
|   |-- question.js         # Question UI routes
|   |-- quiz.js             # Quiz UI routes
|   |-- questionRoutes.js   # Question REST API
|   `-- quizRoutes.js       # Quiz REST API
|-- views/
|   |-- layouts/            # Handlebars layout
|   |-- partials/           # Header, footer and home page
|   |-- questions/          # Question EJS pages
|   `-- quiz/               # Quiz EJS pages
|-- app.js
`-- server.js
```

## Routes giao diện

| Method | Route | Chức năng |
| --- | --- | --- |
| GET | `/questions` | Danh sách câu hỏi |
| GET/POST | `/questions/new`, `/questions` | Tạo câu hỏi |
| GET | `/questions/:id` | Chi tiết câu hỏi |
| GET/PUT | `/questions/:id/edit`, `/questions/:id` | Sửa câu hỏi |
| DELETE | `/questions/:id` | Xóa câu hỏi |
| GET | `/quizzes` | Danh sách quiz |
| GET/POST | `/quizzes/new`, `/quizzes` | Tạo quiz |
| GET | `/quizzes/:id` | Chi tiết quiz |
| GET/PUT | `/quizzes/:id/edit`, `/quizzes/:id` | Sửa quiz |
| DELETE | `/quizzes/:id` | Xóa quiz |
| POST/DELETE | `/quizzes/:quizId/questions/:questionId` | Thêm/gỡ câu hỏi |

Các form HTML dùng `method-override` để gửi thao tác PUT và DELETE.

## HTTPS

Khi có certificate, đặt:

```dotenv
PORT=3443
SSL_KEY_PATH=certificates/localhost-key.pem
SSL_CERT_PATH=certificates/localhost-cert.pem
API_BASE_URL=https://127.0.0.1:3443/api
API_REJECT_UNAUTHORIZED=false
```

`API_REJECT_UNAUTHORIZED=false` chỉ phù hợp với certificate tự ký khi phát
triển cục bộ. Trong production phải dùng certificate hợp lệ và đặt giá trị
thành `true`.

## Kiểm tra

```powershell
npm run check
npm test
```

`npm run check` kiểm tra cú pháp tất cả file JavaScript. `npm test` chạy smoke
test cho Handlebars, toàn bộ trang EJS và các luồng CRUD/add/remove qua Axios.
