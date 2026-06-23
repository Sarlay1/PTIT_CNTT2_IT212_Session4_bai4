# BÀI 4: PHÂN TÍCH & LỰA CHỌN (KỸ THUẬT PROMPT LẶP TỐI ƯU HÓA THUẬT TOÁN)

## Đáp án lựa chọn

**Phương án B**

---

# Phân tích tại sao phương án B là lựa chọn tối ưu nhất

Phương án B thể hiện đúng tinh thần của **Iterative Prompting** vì:

1. Đánh giá kết quả AI đã sinh.
2. Chỉ rõ vấn đề tồn tại.
3. Xác định nguyên nhân kỹ thuật.
4. Đưa ra yêu cầu cải tiến cụ thể.
5. Thiết lập các ràng buộc rõ ràng.

Nội dung:

> "Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

---

## 1. Chỉ rõ lỗi hiện tại

Phương án B không nói chung chung rằng:

> "Code chậm"

mà xác định chính xác:

```text
Thuật toán đệ quy Fibonacci có độ phức tạp O(2^N)
```

Ví dụ:

```java id="3wb6jn"
fib(50)
```

sẽ tạo ra hàng tỷ lời gọi hàm lặp lại.

Điều này giúp AI hiểu đúng nguyên nhân gốc rễ.

---

## 2. Chỉ rõ kỹ thuật cần áp dụng

Prompt yêu cầu:

```text
Dynamic Programming
```

và còn chỉ rõ:

```text
Tabulation
hoặc
Memoization
```

Điều này giúp AI không phải suy đoán hướng tối ưu.

AI sẽ tập trung vào:

* Cache kết quả
* Tránh tính toán lặp

---

## 3. Đưa ra mục tiêu hiệu năng cụ thể

Prompt quy định:

```text
O(2^N) → O(N)
```

AI biết chính xác mức tối ưu cần đạt.

Đây là yêu cầu định lượng rõ ràng thay vì cảm tính.

---

## 4. Có ràng buộc kỹ thuật

Prompt yêu cầu:

```java id="9yrgq8"
Giữ nguyên kiểu trả về long
```

Điều này giúp:

* Không phá vỡ API hiện có.
* Không làm thay đổi contract của hàm.

---

## 5. Thể hiện đúng quy trình Iterative Prompting

### Bước 1

Đánh giá phản hồi AI:

```java id="eg1n4i"
return fib(n - 1) + fib(n - 2);
```

---

### Bước 2

Nhận diện vấn đề:

```text
O(2^N)
```

---

### Bước 3

Tinh chỉnh Prompt:

```text
Dùng Dynamic Programming
Đưa về O(N)
Giữ nguyên kiểu trả về
```

Đây chính là quy trình chuẩn:

```text
Evaluate
→ Identify Problem
→ Refine Prompt
```

---

# Tại sao phương án A chưa đạt yêu cầu?

## Nội dung

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

---

## Nhược điểm

### Quá mơ hồ

Không nói:

* Chậm vì lý do gì.
* Độ phức tạp hiện tại là bao nhiêu.
* Mục tiêu tối ưu là gì.

---

### Không chỉ định kỹ thuật

AI có thể chọn:

* Dynamic Programming
* Matrix Exponentiation
* Fast Doubling
* Memoization
* Caching thủ công

hoặc nhiều cách khác.

Kết quả không ổn định.

---

### Không có ràng buộc

Không yêu cầu:

```java id="8h4zcd"
long
```

Không yêu cầu:

```text
O(N)
```

Không yêu cầu:

```text
Dynamic Programming
```

AI phải tự đoán.

---

## Kết luận

Prompt A tốt hơn prompt ban đầu nhưng vẫn thiếu độ chính xác kỹ thuật.

---

# Tại sao phương án C không đạt yêu cầu?

## Nội dung

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

---

## Nhược điểm

### Không giải quyết nguyên nhân gốc rễ

Vấn đề thực sự là:

```text
Đệ quy lặp lại rất nhiều phép tính
```

Ví dụ:

```java id="mqxq8l"
fib(40)
```

sẽ tính:

```java id="gmxpkd"
fib(39)
fib(38)
```

rồi tiếp tục lặp lại hàng triệu lần.

---

### Parallel không giảm độ phức tạp thuật toán

Dù chạy đa luồng:

```text
O(2^N)
```

vẫn là:

```text
O(2^N)
```

Chỉ giảm thời gian thực thi ở một mức độ nhất định.

Không giải quyết triệt để vấn đề.

---

### Stream API không phù hợp

Java Stream được thiết kế cho:

* Filter
* Map
* Reduce

Không phải công cụ tối ưu cho bài toán Fibonacci đệ quy.

Việc ép dùng Stream có thể:

* Khó đọc hơn.
* Khó bảo trì hơn.
* Không đạt hiệu quả mong muốn.

---

# So sánh các phương án

| Tiêu chí                           | A  | B | C |
| ---------------------------------- | -- | - | - |
| Chỉ rõ nguyên nhân chậm            | ❌  | ✅ | ❌ |
| Chỉ rõ độ phức tạp hiện tại        | ❌  | ✅ | ❌ |
| Chỉ rõ kỹ thuật tối ưu             | ❌  | ✅ | ❌ |
| Có mục tiêu O(N)                   | ❌  | ✅ | ❌ |
| Có ràng buộc kỹ thuật              | ❌  | ✅ | ❌ |
| Giải quyết tận gốc vấn đề          | ⚠️ | ✅ | ❌ |
| Đúng quy trình Iterative Prompting | ⚠️ | ✅ | ❌ |

---

