# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

`KitchenQueue` được cài đặt theo nguyên tắc FIFO (First In, First Out): đơn được thêm trước sẽ được lấy ra trước. Vùng `_data` có đúng `capacity` ô và được giữ nguyên độ dài trong suốt thời gian hoạt động.

| Hàm / phương thức | Dữ liệu đầu vào | Kết quả khi hoạt động bình thường | Trường hợp biên / bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương (`int`, không nhận `bool`) | Tạo hàng chờ có đúng `capacity` ô; ban đầu `size = 0`, `front = 0`, mọi ô là `None` | Nếu là `0`, số âm, số thực, chuỗi hoặc kiểu không phải `int`: phát sinh `ValueError("Sức chứa phải là số nguyên dương")` (Bẫy 1 và 3 liên quan đến capacity) |
| `enqueue(code)` | `code`: mã đơn cần thêm (bài không yêu cầu kiểm tra định dạng mã) | Thêm mã vào cuối hàng và trả `True` | Nếu hàng đầy, trả `False` và không thay đổi `_data`, `_front`, `_size` (Bẫy 1). Khi các ô cuối đã hết nhưng đầu vùng có ô trống, ghi vào ô trống theo vòng tròn (Bẫy 2). Với capacity 1, vẫn thêm/lấy xen kẽ bình thường (Bẫy 3). |
| `dequeue()` | Không có tham số ngoài `self` | Trả mã đơn đầu hàng, xóa ô vừa lấy thành `None`, tăng vị trí đầu và giảm số lượng | Hàng rỗng trả `None`, không thay đổi trạng thái (Bẫy 1). Khi lấy hết, tất cả ô `_data` phải là `None` (Bẫy 4). Khi đầu hàng ở ô cuối, vị trí đầu quay về ô 0 (Bẫy 2 và 3). |
| `peek()` | Không có tham số ngoài `self` | Trả mã đơn đầu hàng nhưng không xóa hoặc thay đổi trạng thái | Hàng rỗng trả `None` (Bẫy 1). Khi hàng đã quay vòng, vẫn đọc đúng ô `_front`, không mặc định ô đầu là `_data[0]` (Bẫy 2). |
| `size()` | Không có tham số ngoài `self` | Trả số đơn đang chờ dưới dạng `int` | Hàng mới tạo hoặc đã lấy hết trả `0`; hàng đầy trả đúng `capacity` (Bẫy 1 và 4). |
| `is_full()` | Không có tham số ngoài `self` | Trả `True` nếu số đơn bằng sức chứa, ngược lại `False` | Hàng rỗng trả `False`; hàng đầy trả `True`; enqueue bị từ chối không làm thay đổi kết quả (Bẫy 1 và 3). |
| `to_list()` | Không có tham số ngoài `self` | Trả một list mới chứa các mã theo thứ tự FIFO, từ đầu hàng đến cuối hàng | Hàng rỗng trả `[]`. Khi dữ liệu nằm vòng qua cuối mảng, list kết quả vẫn phải theo thứ tự FIFO (Bẫy 2). Việc tạo list kết quả không làm thay đổi `_data` hay hàng chờ. |

## 2. Thiết kế hàng chờ vòng

### 2.1. Các thông tin cần lưu

Ngoài mảng cố định `_data`, lớp lưu thêm ba thuộc tính:

- `_capacity`: sức chứa cố định của mảng.
- `_front`: chỉ số ô đang chứa đơn đứng đầu hàng.
- `_size`: số đơn hiện đang chờ.

Không cần lưu riêng chỉ số cuối hàng vì có thể tính từ `_front` và `_size`. Nhờ đó, không cần dịch chuyển các phần tử khi thêm hoặc lấy đơn.

### 2.2. Minh họa Bẫy 2 với 3 ô

Quy ước: `A`, `B`, `C`, `D`, `E` là mã đơn. Bảng dưới đây thể hiện trạng thái vật lý của `_data`; `front` là chỉ số đầu hàng và `size` là số đơn đang chờ.

| Bước | Thao tác | `_data[0]` | `_data[1]` | `_data[2]` | `front` | `size` | Thứ tự hàng chờ (FIFO) |
|---|---|---|---|---|---:|---:|---|
| 0 | Ban đầu | `None` | `None` | `None` | 0 | 0 | `[]` |
| 1 | Thêm A, B, C | A | B | C | 0 | 3 | `[A, B, C]` |
| 2 | Lấy A | `None` | B | C | 1 | 2 | `[B, C]` |
| 3 | Lấy B | `None` | `None` | C | 2 | 1 | `[C]` |
| 4 | Thêm D | D | `None` | C | 2 | 2 | `[C, D]` |
| 5 | Thêm E | D | E | C | 2 | 3 | `[C, D, E]` |

Ở bước 4, D được ghi vào ô 0; ở bước 5, E được ghi vào ô 1. Hai ô trống ở đầu vùng lưu trữ được tái sử dụng. Mặc dù `_data` đang có thứ tự vật lý `[D, E, C]`, thứ tự hàng chờ vẫn là `[C, D, E]` vì `front = 2`.

## 3. Công thức tính chỉ số và cách quay vòng

Gọi:

- `C = capacity`: tổng số ô của mảng.
- `front`: chỉ số đơn đầu hàng.
- `size`: số đơn đang chờ.

**Ô ghi đơn mới (cuối hàng):**

```python
rear = (front + size) % C
```

Sau đó gán `_data[rear] = code` và tăng `size` lên 1. Công thức chỉ được dùng sau khi kiểm tra hàng chưa đầy.

**Ô đầu hàng sau khi lấy:**

```python
front = (front + 1) % C
```

Trước khi cập nhật `front`, phải đọc mã đơn tại `_data[front]` và gán ô đó thành `None`; sau đó giảm `size` đi 1. Nếu `front` đang ở ô cuối `C - 1`, phép modulo cho kết quả `(C - 1 + 1) % C = 0`, tức quay về ô đầu tiên.

**Duyệt theo thứ tự FIFO:** phần tử thứ `i` trong kết quả `to_list()` nằm ở:

```python
_data[(front + i) % C]
```

với `i` chạy từ `0` đến `size - 1`. Cách duyệt này chỉ đọc các ô, không làm thay đổi hàng chờ.

**Khi hàng đầy hoặc rỗng:** `enqueue()` kiểm tra `size == C` trước khi ghi; nếu đầy thì trả `False` ngay. `dequeue()` và `peek()` kiểm tra `size == 0`; nếu rỗng thì trả `None`. Những trường hợp này không thay đổi chỉ số hoặc dữ liệu.

## 4. So sánh với list và `pop(0)`

Với list Python, `pop(0)` loại bỏ phần tử đầu tiên và phải dịch các tham chiếu còn lại sang trái để lấp ô trống. Nếu list có 50 phần tử trước khi lấy, cần dịch 49 tham chiếu. Nếu thực hiện 200.000 lần lấy ở trạng thái luôn có 50 phần tử, tổng số tham chiếu phải dịch là:

```text
200.000 × 49 = 9.800.000 tham chiếu
```

Riêng kịch bản benchmark có sẵn trong tệp này không giữ hàng ở mức 50: mỗi vòng thêm một đơn rồi lấy ra khi hàng vượt 40, nên trước mỗi lần `pop(0)` có 41 phần tử. Có 199.960 lần lấy, mỗi lần dịch 40 tham chiếu:

```text
199.960 × 40 = 7.998.400 tham chiếu
```

Với hàng chờ vòng, mỗi lần `dequeue()` chỉ đọc một ô, gán ô đó thành `None`, cập nhật `front` và `size`. Không có phần tử nào bị dịch chuyển, nên thao tác lấy luôn là `O(1)`. `enqueue()` cũng chỉ tính một chỉ số, ghi một ô và tăng bộ đếm nên là `O(1)`.

## 5. Nếu sau này chuyển sang mảng động

Nếu hàng đầy và cần tăng sức chứa, có thể tạo mảng mới lớn hơn (ví dụ gấp đôi). Không được sao chép nguyên xi `_data` theo thứ tự chỉ số vật lý vì `front` có thể khác 0.

Cách chép đúng là duyệt các vị trí logic theo thứ tự FIFO. Với mảng cũ có sức chứa `C`, đầu hàng `front` và số đơn `size`, tạo `new_data` rồi chép:

```python
for i in range(size):
    new_data[i] = old_data[(front + i) % C]
```

Sau khi chép, đặt `front = 0`, giữ nguyên `size`; ô ghi tiếp theo sẽ là `new_data[size]` (hoặc tính theo công thức modulo mới). Như vậy thứ tự đơn cũ trước, đơn mới sau được bảo toàn dù đầu hàng cũ không nằm ở ô 0. Việc mở rộng mảng không thuộc phiên bản bài này vì yêu cầu hiện tại là vùng lưu trữ cố định.

## 6. Bộ dữ liệu thử và kết quả thực tế

Các kết quả mong đợi được tính theo FIFO và công thức hàng chờ vòng trước khi chạy. Cột cuối là kết quả quan sát khi chạy các tình huống với phiên bản đã cài đặt.

| # | Dữ liệu / thao tác thử | Kết quả mong đợi | Kết quả chạy thật |
|---:|---|---|---|
| 1 | `capacity=2`; thêm A, B, C; lấy 3 lần; xem `peek`, `size`, `is_full`, `to_list` | Thêm `[True, True, False]`; hàng lúc đầy `[A, B]`; lấy `[A, B, None]`; sau cùng `peek=None`, `size=0`, `is_full=False`, list `[]` | Đúng: `enqueue=[True, True, False]`; lúc đầy `['A', 'B']`; lấy `['A', 'B', None]`; `peek=None`, `size=0`, `full=False`, `list=[]` |
| 2 | `capacity=3`; thêm A, B, C; lấy A, B; thêm D, E | Hàng FIFO `[C, D, E]`; dùng lại hai ô trống đầu vùng; mảng vật lý `[D, E, C]`; hàng đầy | Đúng: lấy `['A', 'B']`; thêm `[True, True]`; list `['C', 'D', 'E']`; `_data=['D', 'E', 'C']`, `front=2`, `size=3`, `full=True` |
| 3 | `capacity=1`; lặp 5 lần: thêm `k`, thử thêm 99, lấy một đơn | Mỗi lượt có kết quả `(True, False, k)`; sau 5 lượt hàng rỗng và `_data=[None]` | Đúng: `[(True, False, 0), (True, False, 1), (True, False, 2), (True, False, 3), (True, False, 4)]`; list `[]`, `_data=[None]` |
| 4 | `capacity=3`; thêm A, B, C rồi lấy hết | Lấy `[A, B, C]`; toàn bộ ô `_data` là `None`; `size=0`, `peek=None` | Đúng: lấy `['A', 'B', 'C']`; `_data=[None, None, None]`; `size=0`, `peek=None` |
| 5 | `capacity=4`; thêm X, Y, Z; lấy X; thêm W; lấy hết phần còn lại | Đơn lấy đầu là X; phần còn lại phải được lấy theo thứ tự `[Y, Z, W]`; hàng cuối `[]` | Đúng: lấy đầu `X`; phần còn lại `['Y', 'Z', 'W']`; list cuối `[]` |
| 6 | `capacity=50`; chạy 200.000 vòng: thêm `k`, nếu `size > 40` thì lấy một đơn | Đã nấu 199.960; còn 40 đơn; đầu hàng là 199.960; `_data` vẫn có đúng 50 ô | Đúng: đã nấu `199960`; `size=40`; `peek=199960`; `len(_data)=50`; list có 40 đơn |
| 7 | Khởi tạo với `0`, `-3`, `2.5`, `'3'`, `True` | Mỗi giá trị đều phát sinh đúng `ValueError("Sức chứa phải là số nguyên dương")` | Đúng: cả 5 trường hợp đều phát sinh `ValueError` với đúng thông báo |
| 8 | `capacity=2`, chưa thêm đơn; gọi `size`, `is_full`, `peek`, `dequeue`, `to_list` | `size=0`, `is_full=False`, `peek=None`, `dequeue=None`, list `[]`; `_data=[None, None]` | Đúng: các kết quả lần lượt `0`, `False`, `None`, `None`, `[]`; `_data=[None, None]` |

Kết quả kiểm thử tự động trên bộ test đi kèm:

```text
$ pytest -q
........                                                                 [100%]
8 passed
```

Kết quả chạy tệp chính:

```text
Thêm 4 đơn: [True, True, True, False]
Nấu: GF1 | đầu hàng: GF2 | hàng: ['GF2', 'GF3']
Thêm GF5: True | hàng: ['GF2', 'GF3', 'GF5'] | đầy: True
Nấu hết: ['GF2', 'GF3', 'GF5', None] | còn: 0
200.000 đơn, đã nấu: 199960 | đang chờ: 40 | đầu hàng: GF199960
```

## 7. Độ phức tạp

Gọi `C` là `capacity`, `n` là số đơn hiện có (`0 <= n <= C`).

| Thao tác | Thời gian | Bộ nhớ phụ | Giải thích |
|---|---:|---:|---|
| `enqueue(code)` | `O(1)` | `O(1)` | Kiểm tra đầy, tính một chỉ số, ghi một ô, tăng bộ đếm. |
| `dequeue()` | `O(1)` | `O(1)` | Đọc một ô, xóa tham chiếu, cập nhật hai thuộc tính. |
| `peek()` | `O(1)` | `O(1)` | Đọc ô đầu hàng, không duyệt mảng. |
| `size()` | `O(1)` | `O(1)` | Trả trực tiếp bộ đếm `_size`. |
| `is_full()` | `O(1)` | `O(1)` | So sánh `_size` với `_capacity`. |
| `to_list()` | `O(n)` | `O(n)` | Duyệt `n` đơn theo thứ tự vòng và tạo list kết quả mới. |

Khởi tạo tạo `_data` gồm đúng `C` ô nên tốn `O(C)` thời gian và `O(C)` bộ nhớ cho vùng lưu trữ. Các thuộc tính phụ `_capacity`, `_front`, `_size` chỉ chiếm `O(1)` bộ nhớ. Trong toàn bộ vòng đời hàng chờ, độ dài `_data` luôn bằng `capacity`; không có thao tác thêm, xóa hoặc chèn ô vào mảng. `to_list()` tạo một list kết quả theo đúng yêu cầu trả về, nhưng không thay đổi kích thước hay nội dung vùng `_data`.
