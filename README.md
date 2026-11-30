```markdown
# Bài tập CTDL&GT – 211131
- Họ tên: Nguyễn Nam Phong
- MSV: 10125238
- Lớp: 10125O.1

| Buổi | Nội dung | Thư mục | Trạng thái |
|---|---|---|---|
| 01 | Đệ quy | Buoi01_DeQuy | Đã nộp |
| 02 | Danh sách | Buoi02_DanhSach | Đã nộp |
| 03 | Stack và Queue | Buoi03_Stack_Queue | Đã nộp |
| 04 | Cây | Buoi04_Cay | Đã nộp |
| 05 | Sắp xếp | Buoi05_SapXep | Chưa nộp |
| 06 | Tìm kiếm | Buoi06_TimKiem | Chưa nộp |
| BTL | Bài tập lớn | BaiTapLon | Chưa nộp |
```

Bài tập: Sắp xếp mảng (Sort an Array)

Họ tên: Nguyễn Nam Phong · MSV: 10125238

## 1. Xác định Input / Output
- **Input:** Một mảng số nguyên `nums` gồm $n$ phần tử ($1 \le n \le 50000$), giá trị mỗi phần tử nằm trong khoảng $[-50000, 50000]$.
- **Output:** Mảng `nums` đã được sắp xếp theo thứ tự tăng dần.
- **Ràng buộc:** Không dùng các hàm sắp xếp có sẵn, độ phức tạp thời gian phải đạt $O(n \log n)$ và tốn ít bộ nhớ phụ nhất có thể.

---

## 2. Xác định giải thuật
Để đảm bảo thời gian chạy luôn là $O(n \log n)$ và không tốn thêm bộ nhớ phụ, em chọn giải thuật **Heap Sort (Sắp xếp vun đống)**:
- Nếu dùng *Merge Sort*, thời gian chạy là $O(n \log n)$ nhưng lại cần thêm một mảng phụ kích thước $O(n)$.
- Nếu dùng *Quick Sort*, trường hợp xấu nhất có thể rơi vào $O(n^2)$ và tốn bộ nhớ ngăn xếp cho đệ quy.
- **Heap Sort** khắc phục được cả hai nhược điểm trên: luôn chạy trong $O(n \log n)$ ở mọi trường hợp và đổi chỗ trực tiếp trên mảng ban đầu nên bộ nhớ phụ chỉ tốn $O(1)$.

**Cách hoạt động gồm 2 bước chính:**
1. **Xây dựng Max-Heap:** Biến đổi mảng ban đầu thành một cây nhị phân hoàn chỉnh dạng đống lớn nhất (cha luôn lớn hơn hoặc bằng hai con), lúc này phần tử lớn nhất sẽ nằm ở đầu mảng (`nums[0]`).
2. **Sắp xếp:** Đổi chỗ phần tử đầu mảng (`nums[0]`) với phần tử cuối cùng của vùng chưa sắp xếp, thu hẹp kích thước đống đi 1 và vun đống lại (`Heapify`) để đưa số lớn nhất tiếp theo lên đầu. Lặp lại cho đến khi hết mảng.

---

## 3. Mã giả (Pseudocode)

```text
Hàm Heapify(mảng nums, kích thước n, vị trí i):
    Lặp:
        lonNhat = i
        trai = 2 * i + 1
        phai = 2 * i + 2

        Nếu trai < n và nums[trai] > nums[lonNhat] thì:
            lonNhat = trai

        Nếu phai < n và nums[phai] > nums[lonNhat] thì:
            lonNhat = phai

        Nếu lonNhat == i thì:
            Thoát vòng lặp

        Đổi chỗ nums[i] và nums[lonNhat]
        i = lonNhat

Hàm SortArray(mảng nums):
    n = độ dài của nums

    // Bước 1: Tạo Max-Heap từ các nút không phải nút lá
    Với i chạy từ (n / 2 - 1) giảm về 0:
        Heapify(nums, n, i)

    // Bước 2: Đưa dần phần tử lớn nhất về cuối mảng
    Với i chạy từ (n - 1) giảm về 1:
        Đổi chỗ nums[0] và nums[i]
        Heapify(nums, i, 0)

    Trả về nums
```

---

## 4. Demo chạy từng bước với mảng 5 phần tử
Xét mảng đầu vào: `nums = [4, 10, 3, 5, 1]` ($n = 5$).

**Bước 1: Xây dựng Max-Heap** (duyệt $i$ từ $5/2 - 1 = 1$ về $0$)
- **$i = 1$** (`nums[1] = 10`): Hai con là `nums[3] = 5` và `nums[4] = 1`. Vì `10` đã lớn nhất nên giữ nguyên mảng: `[4, 10, 3, 5, 1]`.
- **$i = 0$** (`nums[0] = 4`): Hai con là `nums[1] = 10` và `nums[2] = 3`. Số lớn nhất là `10` nên đổi chỗ `4` và `10` $\rightarrow$ `[10, 4, 3, 5, 1]`.
  - Xét tiếp tại vị trí mới của `4` (index `1`): có con trái `nums[3] = 5` lớn hơn `4` nên đổi chỗ `4` và `5` $\rightarrow$ `[10, 5, 3, 4, 1]`.
- Kết thúc Bước 1, ta được Max-Heap: `[10, 5, 3, 4, 1]`.

**Bước 2: Đưa lần lượt số lớn nhất về cuối mảng**
- **$i = 4$:** Đổi chỗ `nums[0]` (`10`) và `nums[4]` (`1`) $\rightarrow$ `[1, 5, 3, 4 | 10]`.
  - Vun đống lại 4 phần tử đầu (`[1, 5, 3, 4]`): `1` đổi chỗ với `5` thành `[5, 1, 3, 4]`, sau đó `1` đổi tiếp với `4` thành `[5, 4, 3, 1 | 10]`.
- **$i = 3$:** Đổi chỗ `nums[0]` (`5`) và `nums[3]` (`1`) $\rightarrow$ `[1, 4, 3 | 5, 10]`.
  - Vun đống lại 3 phần tử đầu (`[1, 4, 3]`): `1` đổi chỗ với `4` thành `[4, 1, 3 | 5, 10]`.
- **$i = 2$:** Đổi chỗ `nums[0]` (`4`) và `nums[2]` (`3`) $\rightarrow$ `[3, 1 | 4, 5, 10]`.
  - Vun đống lại 2 phần tử đầu (`[3, 1]`): `3 > 1` nên giữ nguyên `[3, 1 | 4, 5, 10]`.
- **$i = 1$:** Đổi chỗ `nums[0]` (`3`) và `nums[1]` (`1`) $\rightarrow$ `[1 | 3, 4, 5, 10]`.
- Phần chưa sắp xếp chỉ còn 1 phần tử nên dừng lại.

**Kết quả sau khi sắp xếp:** `[1, 3, 4, 5, 10]`.

---

## 5. Mã nguồn chạy chương trình (C#)

```csharp
using System;

namespace SortArrayDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            int[] demo = { 4, 10, 3, 5, 1 };
            int[] ex1 = { 5, 2, 3, 1 };
            int[] ex2 = { 5, 1, 1, 2, 0, 0 };

            Console.WriteLine("Demo 5 phần tử: " + string.Join(", ", SortArray(demo)));
            Console.WriteLine("Example 1: " + string.Join(", ", SortArray(ex1)));
            Console.WriteLine("Example 2: " + string.Join(", ", SortArray(ex2)));
        }

        static int[] SortArray(int[] nums)
        {
            int n = nums.Length;

            for (int i = n / 2 - 1; i >= 0; i--)
            {
                Heapify(nums, n, i);
            }

            for (int i = n - 1; i > 0; i--)
            {
                int temp = nums[0];
                nums[0] = nums[i];
                nums[i] = temp;

                Heapify(nums, i, 0);
            }

            return nums;
        }

        static void Heapify(int[] nums, int n, int i)
        {
            while (true)
            {
                int lonNhat = i;
                int trai = 2 * i + 1;
                int phai = 2 * i + 2;

                if (trai < n && nums[trai] > nums[lonNhat])
                {
                    lonNhat = trai;
                }

                if (phai < n && nums[phai] > nums[lonNhat])
                {
                    lonNhat = phai;
                }

                if (lonNhat == i)
                {
                    break;
                }

                int temp = nums[i];
                nums[i] = nums[lonNhat];
                nums[lonNhat] = temp;

                i = lonNhat;
            }
        }
    }
}
```

**Kết quả chạy:**
```text
Demo 5 phần tử: 1, 3, 4, 5, 10
Example 1: 1, 2, 3, 5
Example 2: 0, 0, 1, 1, 2, 5
```
