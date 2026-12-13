# SWD392 – Software Architecture and Design

Bộ tài liệu ôn tập tương tác cho môn **SWD392 (Đại học FPT)**, chạy hoàn toàn trên trình duyệt và được deploy bằng GitHub Pages.

| Trang | Nội dung |
|---|---|
| [`index.html`](index.html) | Tổng quan 14 chương: quality attributes, tactics, styles, 4+1/C4, UML, SOLID, GRASP, 23 GoF, microservices, ATAM. Có hình minh họa động, 42 video YouTube, quiz và **chatbot offline** (Ctrl+K). |
| [`lab.html`](lab.html) | **Phòng mô phỏng kiến trúc**: 11 mô phỏng chạy thật (Layered, Client-Server, MVC, Pipe-and-Filter, Pub-Sub, Microservices + Circuit Breaker, Load Balancer + Heartbeat, Cache-Aside, CAP, Saga, CQRS). Có nút gây lỗi, tăng tải, ghi chú **song ngữ VI/EN**, ví dụ thực tế, mẹo thi. |
| [`systems-3d.html`](systems-3d.html) | **Hệ thống lớn 3D** (Three.js): Facebook (Web tier → TAO → MySQL), Netflix (AWS + Open Connect), sàn TMĐT ngày flash sale. Kịch bản mô phỏng, bấm vào từng thành phần để xem giải thích. |

## Chạy local
Mở `index.html` trực tiếp, hoặc chạy server tĩnh (cần cho trang 3D vì dùng ES modules):

```bash
python3 -m http.server 8000
# mở http://localhost:8000
```

## Ghi chú
- Mô hình Facebook và Netflix là **bản đơn giản hóa** dựa trên tài liệu kỹ thuật công khai, dùng cho mục đích học tập.
- Three.js (MIT License) được đóng gói trong `vendor/three/` để trang chạy không cần CDN.
