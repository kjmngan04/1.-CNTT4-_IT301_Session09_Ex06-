# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Chạy tay từng bước với mã hiện tại (nhánh `else` trong `enqueue` quên cập nhật `self.tail = node`):

- **Lần 1 (`enqueue("TK101")`)**: Hàng đang rỗng (`tail is None`) nên cả `head` và `tail` cùng trỏ tới nút `TK101`.
  ```text
  head ─┐
        ▼
  tail ─┴─► [TK101 | next=None]
  ```
- **Lần 2 (`enqueue("TK102")`)**: `tail` không `None`, thực hiện `self.tail.next = Node("TK102")`, nhưng **không dời `tail`**.
  ```text
  head ─┐
        ▼
  tail ─┴─► [TK101] ──► [TK102 | next=None]
  ```
- **Lần 3 (`enqueue("TK103")`)**: `tail` vẫn đang trỏ tới `TK101`, nên `self.tail.next = Node("TK103")` **ghi đè** liên kết `next` của `TK101` sang `TK103`.
  ```text
  head ─┐
        ▼
  tail ─┴─► [TK101] ──► [TK103 | next=None]

            [TK102 | next=None]   (mồ côi, không còn con trỏ nào trỏ tới)
  ```

- **Vị trí các con trỏ & nút**: Sau ba lần `enqueue`, cả `head` và `tail` vẫn trỏ tới `TK101`. Nút `TK102` bị tách rời khỏi chuỗi nút (không còn tham chiếu nào trỏ tới nó).
- **Vì sao `TK102` bị mất**: Do `enqueue` không cập nhật `self.tail = node` ở nhánh `else`, con trỏ `tail` bị kẹt mãi ở nút đầu tiên (`TK101`). Khi thêm `TK103`, lệnh `self.tail.next = node` ghi đè `TK101.next` từ `TK102` thành `TK103`, làm mất liên kết tới `TK102`. Trong khi đó `self._size` vẫn tăng lên `3`, nên khi `dequeue()` lần thứ 3 thì `head` đã là `None` và ném `IndexError("hàng đợi rỗng")`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

- **Sửa `enqueue`**: Bổ sung `self.tail = node` trong nhánh `else` để `tail` luôn trỏ tới nút mới thêm ở cuối hàng:
  ```python
  def enqueue(self, order):
      node = Node(order)
      if self.tail is None:
          self.head = node
          self.tail = node
      else:
          self.tail.next = node
          self.tail = node
      self._size += 1
  ```
- **Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn**:
  - Mã hiện tại của `peek()` đang trả về `self.tail.value` thay vì `self.head.value`.
  - Trước khi sửa `enqueue`, do `tail` bị kẹt ở `TK101` (trùng với `head`), lỗi của `peek()` bị che khuất và vô tình in đúng `"TK101"`.
  - Sau khi sửa `enqueue`, `tail` di chuyển đúng tới nút cuối (`TK103`), nên `peek()` trả về `"TK103"` (đơn vừa vào cuối hàng) thay vì `"TK101"` (đơn đầu hàng sắp được đóng gói).
- **Sửa `peek`**: Trả về giá trị của nút đầu hàng (`self.head.value`):
  ```python
  def peek(self):
      if self.head is None:
          raise IndexError("hàng đợi rỗng")
      return self.head.value
  ```

## 3. Hàng rỗng rồi thêm 2 đơn

Giả sử đã sửa `enqueue` và `peek`, nhưng **chưa sửa `dequeue`** (bắt đầu từ trạng thái có 3 đơn `TK101 -> TK102 -> TK103`):

| Bước | head | tail | Chuỗi nút |
| ---- | ---- | ---- | --------- |
| Ban đầu (sau 3 `enqueue`) | `TK101` | `TK103` | `TK101 -> TK102 -> TK103 -> None` |
| `dequeue()` → `"TK101"` | `TK102` | `TK103` | `TK102 -> TK103 -> None` |
| `dequeue()` → `"TK102"` | `TK103` | `TK103` | `TK103 -> None` |
| `dequeue()` → `"TK103"` | `None` | `TK103` (lỗi!) | `head` là `None`, nhưng `tail` vẫn trỏ tới nút cũ `TK103 -> None` |
| `enqueue("TK104")` | `None` | `TK104` | `head` vẫn `None`; `tail` nối `TK104` sau nút cũ: `(TK103) -> TK104 -> None` |
| `enqueue("TK105")` | `None` | `TK105` | `head` vẫn `None`; `(TK103) -> TK104 -> TK105 -> None` |
| `dequeue()` kế tiếp | `None` | `TK105` | Báo `IndexError("hàng đợi rỗng")` vì `self.head is None`, dù `_size == 2` |

- **Sau lần `dequeue` lấy `TK103`**: `head` thành `None`, còn `tail` vẫn trỏ tới nút `TK103` đã bị lấy ra.
- **Lần `enqueue("TK104")`**: Vì `self.tail is None` là `False` (`tail` đang là `TK103`), hàm đi vào nhánh `else`, gắn nút `TK104` vào sau nút `TK103` cũ (`self.tail.next = node`) và dời `tail` sang `TK104`, trong khi `head` vẫn là `None`. Do đó `TK104` và `TK105` không bao giờ lấy ra được bằng `dequeue()`.

## 4. Sửa dequeue; tail is None

- **Sửa `dequeue`**: Khi dời `self.head = self.head.next` mà `self.head` trở thành `None` (vừa lấy nút cuối cùng), phải đặt lại `self.tail = None`:
  ```python
  def dequeue(self):
      if self.head is None:
          raise IndexError("hàng đợi rỗng")
      value = self.head.value
      self.head = self.head.next
      if self.head is None:
          self.tail = None
      self._size -= 1
      return value
  ```
- **Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng**:
  - Hàng đợi cài bằng chuỗi nút duy trì bất biến (invariant): hàng rỗng **khi và chỉ khi** cả `head is None` và `tail is None`; hàng không rỗng **khi và chỉ khi** cả `head` và `tail` đều khác `None`.
  - Do `enqueue` thao tác trực tiếp trên `self.tail` (nếu rỗng thì khởi tạo cả `head` và `tail`, ngược lại nối vào `self.tail.next`), kiểm tra `self.tail is None` vừa xác định hàng rỗng vừa đảm bảo an toàn không truy cập `None.next` ở nhánh `else`. Điều kiện này chỉ đúng nếu `dequeue` giữ vững bất biến bằng cách đưa `tail` về `None` khi lấy phần tử cuối cùng.

## 5. Big-O; nếu không có tail

- **Độ phức tạp thời gian (Big-O) của 4 thao tác** (khi có cả `head` và `tail`):
  - `enqueue(order)`: **O(1)** — tạo nút mới và nối trực tiếp sau `tail`, không cần duyệt.
  - `dequeue()`: **O(1)** — lấy giá trị ở `head` và dời `head` sang `head.next`.
  - `peek()`: **O(1)** — đọc trực tiếp `head.value`.
  - `size()`: **O(1)** — trả về biến đếm `self._size`.
- **Nếu không có `tail`**: `enqueue(order)` sẽ tốn **O(n)** (với `n` là số đơn hiện có trong hàng), vì mỗi lần thêm đơn mới phải duyệt tuần tự từ `head` đi qua toàn bộ chuỗi nút để tìm nút cuối cùng (`node.next is None`) rồi mới gắn nút mới vào sau nó.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| ------- | ---------------- | ----------- |
| Hàng 1 đơn: `enqueue("TK1")`, `peek()`, `size()`, `dequeue()`, `size()` | `peek() == "TK1"`, `size() == 1`, `dequeue() == "TK1"`, `size() == 0`, `head is None`, `tail is None` | Đạt (khớp mong đợi) |
| Lấy hết rồi thêm lại: `enqueue("A")`, `dequeue()`, `enqueue("X")`, `enqueue("Y")`, `dequeue()`, `dequeue()` | Lần lấy đầu `"A"` (`tail is None`), hai lần lấy sau `"X"`, `"Y"`, `size() == 0` | Đạt (khớp mong đợi) |
| `peek()` khi rỗng: `q = PackingQueue()`, `q.peek()` (và `q.dequeue()`) | Ném `IndexError("hàng đợi rỗng")` | Đạt (khớp mong đợi) |
| Thêm xen kẽ lấy: `enqueue("A")`, `enqueue("B")`, `dequeue()`, `enqueue("C")`, `peek()`, `dequeue()`, `dequeue()` | Lần lấy 1 `"A"`, `peek() == "B"`, lần lấy 2 `"B"`, lần lấy 3 `"C"`, `size() == 0` | Đạt (khớp mong đợi) |

## 7. Vì sao test kiểm tra `q.tail is None` ngay sau khi lấy hết

- Trong `test_rong_roi_them_lai()`, ngay sau `q.dequeue()` lấy phần tử cuối cùng `"A"`, giá trị trả về `"A"` vẫn đúng nên lỗi quên đưa `tail` về `None` **chưa bộc lộ ngay tại thời điểm `dequeue()`**.
- Lỗi đó là một lỗi phá vỡ **bất biến trạng thái nội bộ (state invariant)** của cấu trúc dữ liệu: hàng đã rỗng (`head is None`, `_size == 0`) nhưng `tail` vẫn giữ tham chiếu treo tới nút `"A"` cũ.
- Kiểm tra `assert q.tail is None` giúp phát hiện lỗi **sớm và đúng nguyên nhân gốc** ngay sau `dequeue()`, thay vì đợi tới khi `enqueue()` rồi `dequeue()` lần sau mới phát nổ lỗi gián tiếp; đồng thời cũng đảm bảo nút cũ không bị giữ tham chiếu thừa gây rò rỉ bộ nhớ (memory leak).
