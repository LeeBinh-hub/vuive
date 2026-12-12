# Máy Galton

Trang demo máy Galton: bi rơi qua hàng đinh, tính điểm theo cột, thống kê lãi/lỗ.

Bản chạy trực tiếp: https://claude.ai/artifact/9vwy8c3qumrB8cr2Jh6wh9

## Xuất kết quả

Trong tab **Thống kê**, bấm **Xuất kết quả (JSON)**. Trình duyệt sẽ hỏi lưu file `galton-<thời gian>.json`. File này chứa toàn bộ kết quả của phiên chơi đó.

Để xem kết quả từ máy khác, bạn đưa file JSON lên repo này (ví dụ thư mục `galton/results/`) rồi commit và push.

## Định dạng file JSON

| Trường | Ý nghĩa |
| --- | --- |
| `app` | Tên ứng dụng: "Máy Galton" |
| `exportedAt` | Thời điểm xuất file (ISO 8601, UTC) |
| `rows` | Số hàng đinh (6, 8, 10, 12 hoặc 14) |
| `rate` | Giá trị quy đổi 1 điểm ra đồng (giả định, người chơi tự nhập) |
| `costPerBall` | Chi phí mỗi bi trả tiền (đồng), hiện là 1000 |
| `ballsTotal` | Tổng số bi đã rơi tới đích, gồm cả bi thả nhanh |
| `ballsPaid` | Số bi trả tiền và có tính điểm |
| `pointsTotal` | Tổng điểm đã nhận từ các bi trả tiền |
| `binCounts` | Số bi ở từng cột đích, từ cột ngoài trái đến cột ngoài phải |
| `balls` | Danh sách từng bi trả tiền (xem bên dưới) |

Mỗi phần tử trong `balls`:

| Trường | Ý nghĩa |
| --- | --- |
| `n` | Số thứ tự bi trong phiên |
| `col` | Cột đích của bi, 0 là cột giữa, âm là bên trái, dương là bên phải |
| `pts` | Điểm bi nhận được, bằng 10 × (1 + \|col\|) |
| `drop` | Vị trí thả, từ -lim đến +lim (0 là giữa) |

Lưu ý: bi thả nhanh (1000 bi) không tính điểm và không có trong `balls`. Chúng chỉ được cộng vào `ballsTotal` và `binCounts`.

## Đọc kết quả

Ví dụ bằng Python, tính tổng điểm và số bi theo cột:

```python
import json
with open("galton/results/galton-xxx.json", encoding="utf-8") as f:
    d = json.load(f)
print(d["ballsPaid"], "bi trả tiền,", d["pointsTotal"], "điểm")
```
