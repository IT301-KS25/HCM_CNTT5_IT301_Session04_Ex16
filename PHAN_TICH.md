# Phân tích và thiết kế: số cách chọn hộp quà

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| choose_count_v1(n, k) | n: int, k: int | Số cách chọn (int, có thể rất lớn) | Bẫy 1: k = 0 hoặc k = n trả về 1. Bẫy 2: k < 0 hoặc k > n trả về 0. Bẫy 4: C(300,150) là số 89 chữ số, vẫn đúng vì chỉ cộng số nguyên. Bẫy 5: quá chậm ở 40 chọn 20 |
| choose_count_v2(n, k) | n: int, k: int | Như v1 | Như v1. Bẫy 5: C(300,150) tính trong khoảng 0,007 giây, không RecursionError |
| prize_message(n, k) | n: int, k: int | "Có X cách chọn k ô trong n ô." | n <= 0 hoặc k <= 0: "Dữ liệu trò chơi không hợp lệ." k > n: "Không đủ ô: cần chọn k ô nhưng chỉ có n ô." k = n: "Có 1 cách ..." |

## 2. Giải pháp 1: đệ quy thuần

Ý tưởng: Xét ô cuối cùng. Nếu chọn nó thì còn phải chọn k-1 ô trong n-1 ô, nếu không chọn thì chọn k ô trong n-1 ô. Số cách là tổng hai trường hợp.

Minh họa trên ví dụ ở mục 1 (5 ô chọn 2):

    C(5,2)
    ├─ C(4,1)
    │   ├─ C(3,0) = 1
    │   └─ C(3,1)  (*)
    │       ├─ C(2,0) = 1
    │       └─ C(2,1) (**)
    │           ├─ C(1,0) = 1
    │           └─ C(1,1) = 1
    └─ C(4,2)
        ├─ C(3,1)  (*) tính lại toàn bộ cây con (5 lời gọi)
        └─ C(3,2)
            ├─ C(2,1) (**) tính lại (3 lời gọi)
            └─ C(2,2) = 1

Bài toán con bị lặp: C(3,1) tính 2 lần, C(2,1) tính 3 lần. Tổng số lời gọi: 19.

Mã giả:

    hàm C(n, k):
        nếu k < 0 hoặc k > n: trả về 0
        nếu k == 0 hoặc k == n: trả về 1
        trả về C(n-1, k-1) + C(n-1, k)

Ba câu hỏi kiểm tra:
- Cơ sở: k = 0 hoặc k = n trả về 1; k < 0 hoặc k > n trả về 0.
- Phần ghép: C(n,k) = C(n-1,k-1) + C(n-1,k).
- Tiến về cơ sở: mỗi lần gọi n giảm 1, và k giảm 1 hoặc giữ nguyên, nên sau tối đa n - 1 bước thì k = 0 hoặc k = n.

Độ sâu call stack lớn nhất: khoảng n.

## 3. Giải pháp 2: đệ quy có nhớ (lru_cache)

Ý tưởng: Dùng cùng công thức nhưng lưu kết quả của mỗi cặp (n, k) vào bộ nhớ đệm. Lần sau gặp lại cặp đó thì lấy luôn, không tính lại. Số bài toán con khác nhau chỉ khoảng n * k nên không còn bùng nổ.

Minh họa trên 5 ô chọn 2: có 11 cặp khác nhau (5,2) (4,1) (4,2) (3,0) (3,1) (3,2) (2,0) (2,1) (2,2) (1,0) (1,1), mỗi cặp tính 1 lần. C(3,1) và C(2,1) gặp lại một lần mỗi cái nên lấy từ bộ nhớ (2 lần trúng). Tổng 13 lời gọi, trong đó 11 lần tính thật.

Mã giả:

    bộ_nhớ = {}
    hàm C(n, k):
        nếu (n, k) đã có trong bộ_nhớ: trả về giá trị đã lưu
        nếu k < 0 hoặc k > n: kết quả = 0
        ngược lại nếu k == 0 hoặc k == n: kết quả = 1
        ngược lại: kết quả = C(n-1, k-1) + C(n-1, k)
        lưu kết quả vào bộ_nhớ[(n, k)]
        trả về kết quả

Ba câu hỏi kiểm tra:
- Cơ sở: giống giải pháp 1.
- Phần ghép: giống giải pháp 1.
- Tiến về cơ sở: giống giải pháp 1.

Độ sâu call stack lớn nhất: khoảng n (n = 300 thì khoảng 300, dưới giới hạn mặc định 1000 của Python).

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 (lần tính thật) |
|---|---|---|---|---|
| n=16, k=8 | 0,001072 | 0,00001059 | 25.739 | 80 |
| n=18, k=9 | 0,004096 | 0,00001377 | 97.239 | 99 |
| n=20, k=10 | 0,015524 | 0,00001715 | 369.511 | 120 |
| n=22, k=11 | 0,060508 | 0,00002070 | 1.410.863 | 143 |

Phiên bản Python và máy đo: Python 3.12.3, Linux x86_64 (máy chạy thử; thay bằng máy của bạn).
Cách đo: GP1 lấy trung bình 3 lần, GP2 lấy trung bình 200 lần và gọi cache_clear() trước mỗi lần để không dùng lại kết quả cũ.

Nhận xét: mỗi lần n tăng 2 thì thời gian GP1 tăng khoảng 4 lần, còn GP2 gần như không đổi. Số lời gọi GP1 đúng bằng 2 * C(n,k) - 1 (ví dụ 5 chọn 2: 2 * 10 - 1 = 19).

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | O(C(n,k)), tức bậc mũ | O(n * k) |
| Bộ nhớ phụ, kể cả call stack (Big-O) | O(n) cho call stack | O(n * k) cho bộ nhớ đệm, call stack O(n) |
| Kết quả đo | n=22: 0,0605 giây, 1.410.863 lời gọi | n=22: 0,00002 giây, 143 lời gọi |
| Dễ đọc, dễ bảo trì | Rất ngắn, đúng với công thức | Gần như giống GP1, chỉ thêm @lru_cache |
| Phù hợp với bối cảnh | Không, 40 chọn 20 không ra kết quả trong 2 giây | Có, 300 chọn 150 mất khoảng 0,007 giây |

Giải pháp được chọn và lý do: chọn giải pháp 2 cho prize_message. Bản đồ lớn cần kết quả trong 2 giây, GP1 ở n = 22 đã mất 0,06 giây và còn nhân 4 sau mỗi 2 ô, nên 40 chọn 20 (khoảng 2,8 * 10^11 lời gọi) không thể chạy xong. GP2 chỉ tốn thêm một dòng decorator, giữ nguyên độ dễ đọc, và tính 300 chọn 150 chỉ với 22.800 lần tính thật. Giới hạn của GP2: call stack sâu O(n) nên n khoảng 1000 trở lên sẽ gặp RecursionError. Nếu sau này bản đồ lớn hơn thì nên chuyển sang vòng lặp.

## 6. Chạy tay (5 ô chọn 2)

| Bước | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Bài toán con bị tính lặp lại; tổng số lời gọi | C(3,1) tính 2 lần, C(2,1) tính 3 lần; tổng 19 lời gọi | Không tính lặp: 11 lần tính thật + 2 lần lấy từ bộ nhớ (C(3,1), C(2,1)); tổng 13 lời gọi |