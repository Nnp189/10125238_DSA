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
# Bài tập: Sắp xếp mảng (Sort an Array)

Họ tên: Nguyễn Nam Phong · MSV: 10125238

## 1. Input / Output
- **Input:** Mảng số nguyên `nums` có $n$ phần tử ($1 \le n \le 50000$), giá trị mỗi phần tử từ $-50000$ đến $50000$.
- **Output:** Mảng `nums` sau khi sắp xếp tăng dần.
- **Yêu cầu:** Không dùng hàm sort có sẵn, độ phức tạp $O(n \log n)$ và tốn ít bộ nhớ phụ nhất.

## 2. Giải thuật
Em dùng **Heap Sort (Sắp xếp vun đống)**. Lý do chọn thuật toán này là vì nó luôn chạy trong $O(n \log n)$ ở mọi trường hợp và đổi chỗ trực tiếp trên mảng gốc nên chỉ tốn $O(1)$ bộ nhớ phụ (không tốn thêm mảng phụ $O(n)$ như Merge Sort và không sợ bị $O(n^2)$ như Quick Sort).

Cách làm gồm 2 bước:
1. **Tạo Max-Heap:** Biến đổi mảng thành đống lớn nhất (nút cha $\ge$ 2 nút con) để đưa phần tử lớn nhất lên đầu mảng (`nums[0]`).
2. **Sắp xếp:** Đổi chỗ `nums[0]` với phần tử cuối cùng của phần chưa sắp xếp, thu hẹp kích thước đống đi 1 rồi vun đống lại (`Heapify`). Lặp lại cho đến khi hết mảng.

## 3. Mã giả
```text
Hàm Heapify(nums, n, i):
    Lặp:
        max = i
        trai = 2 * i + 1
        phai = 2 * i + 2

        Nếu trai < n và nums[trai] > nums[max] thì max = trai
        Nếu phai < n và nums[phai] > nums[max] thì max = phai

        Nếu max == i thì thoát vòng lặp

        Đổi chỗ nums[i] và nums[max]
        i = max

Hàm SortArray(nums):
    n = độ dài mảng nums

    // Bước 1: Tạo Max-Heap
    Với i chạy từ (n / 2 - 1) về 0:
        Heapify(nums, n, i)

    // Bước 2: Đẩy dần số lớn nhất về cuối
    Với i chạy từ (n - 1) về 1:
        Đổi chỗ nums[0] và nums[i]
        Heapify(nums, i, 0)

    Trả về nums
```

## 4. Demo với mảng 5 phần tử
Cho mảng `nums = [4, 10, 3, 5, 1]` ($n = 5$).

**Bước 1: Tạo Max-Heap** (duyệt `i` từ `5/2 - 1 = 1` về `0`)
- `i = 1` (`nums[1] = 10`): Hai con là `5` và `1`, số `10` lớn nhất rồi nên giữ nguyên $\rightarrow$ `[4, 10, 3, 5, 1]`.
- `i = 0` (`nums[0] = 4`): Hai con là `10` và `3`. Số `10` lớn nhất nên đổi chỗ `4` với `10` $\rightarrow$ `[10, 4, 3, 5, 1]`. Xét tiếp số `4` ở vị trí 1, thấy con trái là `5 > 4` nên đổi chỗ tiếp $\rightarrow$ `[10, 5, 3, 4, 1]`.
- Xong bước 1, ta được Max-Heap: `[10, 5, 3, 4, 1]`.

**Bước 2: Sắp xếp**
- `i = 4`: Đổi `nums[0]` (`10`) với `nums[4]` (`1`) $\rightarrow$ `[1, 5, 3, 4 | 10]`. Vun đống lại 4 số đầu được `[5, 4, 3, 1 | 10]`.
- `i = 3`: Đổi `nums[0]` (`5`) với `nums[3]` (`1`) $\rightarrow$ `[1, 4, 3 | 5, 10]`. Vun đống lại 3 số đầu được `[4, 1, 3 | 5, 10]`.
- `i = 2`: Đổi `nums[0]` (`4`) với `nums[2]` (`3`) $\rightarrow$ `[3, 1 | 4, 5, 10]`. Vun đống lại 2 số đầu vẫn là `[3, 1 | 4, 5, 10]`.
- `i = 1`: Đổi `nums[0]` (`3`) với `nums[1]` (`1`) $\rightarrow$ `[1 | 3, 4, 5, 10]`. Còn 1 phần tử nên dừng.

**Kết quả:** `[1, 3, 4, 5, 10]`.

## 5. Code C# chạy chương trình
```csharp
using System;

class Program
{
    static void Main()
    {
        Console.OutputEncoding = System.Text.Encoding.UTF8;

        int[] demo = { 4, 10, 3, 5, 1 };
        int[] ex1 = { 5, 2, 3, 1 };
        int[] ex2 = { 5, 1, 1, 2, 0, 0 };

        Console.WriteLine("Demo: " + string.Join(", ", SortArray(demo)));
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
            int tam = nums[0];
            nums[0] = nums[i];
            nums[i] = tam;

            Heapify(nums, i, 0);
        }

        return nums;
    }

    static void Heapify(int[] nums, int n, int i)
    {
        while (true)
        {
            int max = i;
            int trai = 2 * i + 1;
            int phai = 2 * i + 2;

            if (trai < n && nums[trai] > nums[max])
                max = trai;

            if (phai < n && nums[phai] > nums[max])
                max = phai;

            if (max == i)
                break;

            int tam = nums[i];
            nums[i] = nums[max];
            nums[max] = tam;

            i = max;
        }
    }
}
```

**Kết quả chạy:**
```text
Demo: 1, 3, 4, 5, 10
Example 1: 1, 2, 3, 5
Example 2: 0, 0, 1, 1, 2, 5
```
