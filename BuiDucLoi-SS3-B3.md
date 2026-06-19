# Bài 3: Đọc hiểu & Dò lỗi qua Prompt

## 1. Vì sao prompt thô "Code này có chạy được không?" thất bại?

Prompt này thất bại vì nó **quá chung chung**, **không có bối cảnh kiểm thử rõ ràng**, và **không yêu cầu AI phân tích các trường hợp biên**.

### Lý do cụ thể:

1. **Thiếu vai trò rõ ràng**  
   AI không được yêu cầu đóng vai là người kiểm thử hay chuyên gia phân tích lỗi, nên nó thường chỉ trả lời theo cảm tính: “code có vẻ đúng cú pháp” hoặc “chạy được”.

2. **Thiếu mục tiêu phân tích lỗi**  
   Prompt không yêu cầu AI tìm các tình huống gây lỗi như danh sách rỗng, danh sách null, hoặc chia cho 0.

3. **Thiếu ngữ cảnh và ràng buộc**  
   AI không biết rằng đoạn code đang xử lý tính trung bình của danh sách số nguyên, nên dễ bỏ qua các điều kiện biên quan trọng.

4. **Thiếu định dạng đầu ra**  
   Nếu không yêu cầu AI trả về danh sách test case, phân tích lỗi, và code sửa lỗi, AI sẽ chỉ đưa ra câu trả lời mơ hồ.

### Hệ quả:

AI thường chỉ kiểm tra “cú pháp” mà bỏ qua “logic biên”, dẫn đến việc không phát hiện được:

- `numbers == null` → `NullPointerException`
- `numbers.isEmpty()` → chia cho 0 → `ArithmeticException`

---

## 2. Prompt tối ưu mới

````text
Bạn là một Chuyên gia Kiểm thử (QA/Tester) có kinh nghiệm phát hiện lỗi logic và kiểm thử các trường hợp biên trong Java.

Hãy phân tích đoạn code Java sau một cách cẩn thận và trả lời theo đúng yêu cầu:

```java
public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
````

Yêu cầu:

1. Xác định rõ các trường hợp biên có thể làm chương trình lỗi.
2. Chỉ ra lỗi logic cụ thể khi `numbers == null` và khi `numbers.isEmpty()`.
3. Viết mã nguồn Java đã sửa lỗi hoàn chỉnh sao cho:
   - nếu danh sách null thì ném ra `IllegalArgumentException`
   - nếu danh sách rỗng thì ném ra `IllegalArgumentException`
   - nếu danh sách hợp lệ thì tính trung bình đúng
4. Viết thêm JUnit test case để kiểm thử các trường hợp sau:
   - danh sách hợp lệ
   - danh sách rỗng
   - danh sách null
5. Trả kết quả theo đúng cấu trúc:
   - Phần A: Phân tích lỗi
   - Phần B: Code Java đã sửa lỗi
   - Phần C: JUnit test case
6. Giải thích ngắn gọn từng bước để người học dễ hiểu.

````

---

## 3. Đoạn code Java đã sửa lỗi và JUnit test case (AI sinh ra)

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không được null hoặc rỗng");
        }

        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
````

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    @Test
    void shouldReturnAverageForValidList() {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);

        double result = AverageCalculator.calculateAverage(numbers);

        assertEquals(3.0, result);
    }

    @Test
    void shouldThrowExceptionForEmptyList() {
        List<Integer> numbers = List.of();

        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(numbers)
        );

        assertEquals("Danh sách không được null hoặc rỗng", exception.getMessage());
    }

    @Test
    void shouldThrowExceptionForNullList() {
        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> AverageCalculator.calculateAverage(null)
        );

        assertEquals("Danh sách không được null hoặc rỗng", exception.getMessage());
    }
}
```
