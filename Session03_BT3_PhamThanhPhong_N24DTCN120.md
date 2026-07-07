# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

* **Họ và tên:** Phạm Thanh Phong
* **Mã sinh viên:** N24DTCN120
* **Lớp:** IT212 - AI Application in Action

---

## 1. Phân tích lý do thất bại của prompt thô

Prompt thô *"Code này có chạy được không?"* thất bại trong việc phát hiện lỗi logic biên vì các lý do sau:

1. **Thiếu định hướng vai trò (Role):** AI không được đặt vào vai trò một kiểm thử viên (QA) hay lập trình viên phản biện, nên nó chỉ hoạt động như một trình đọc cú pháp thông thường.
2. **Thiếu bối cảnh và ràng buộc (Context & Constraint):** Câu hỏi quá chung chung. AI chỉ kiểm tra xem mã nguồn có lỗi cú pháp (Syntax error) khiến nó không thể biên dịch hay không. Vì đoạn code này hoàn toàn đúng cú pháp Java, AI sẽ trả lời "Có, chạy được".
3. **Mặc định kịch bản tối ưu (Happy Path Bias):** Nếu không được yêu cầu kiểm tra các trường hợp biên cụ thể, AI có xu hướng ngầm định rằng dữ liệu đầu vào luôn hoàn hảo (danh sách luôn có phần tử và không bị null) để đưa ra câu trả lời nhanh chóng nhất.

---

## 2. Nội dung Prompt tối ưu mới thiết kế

```text
Hãy đóng vai trò là một Chuyên gia Kiểm thử Phần mềm (QA/Tester) sắc bén trong ngôn ngữ Java. Nhiệm vụ của bạn là phân tích đoạn code tính giá trị trung bình dưới đây để tìm ra các lỗi logic tiềm ẩn hoặc các trường hợp biên (edge cases) có thể làm sập chương trình hoặc trả về kết quả sai lệch.

Mã nguồn cần kiểm tra:
public class AverageCalculator {
    public static double calculateAverage(List<Integer> numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return (double) sum / numbers.size();
    }
}

Yêu cầu đầu ra:
1. Chỉ rõ các trường hợp biên (như đầu vào null hoặc danh sách rỗng) và hậu quả của từng trường hợp đối với hàm hiện tại.
2. Cung cấp mã nguồn Java đã được sửa đổi an toàn để xử lý triệt để các lỗi trên bằng cách kiểm tra điều kiện và ném ra ngoại lệ phù hợp.
3. Viết các JUnit 5 test case để kiểm thử cho cả trường hợp hoạt động bình thường (Happy Path) và các trường hợp biên lỗi đã chỉ ra.
```

---

## 3. Mã nguồn đã sửa và JUnit test case do AI sinh ra

### Phản hồi từ AI:
> Với vai trò là một QA chuyên nghiệp, tôi đã phân tích và phát hiện ra hai lỗi logic nghiêm trọng trong đoạn mã của bạn:
> 1. **Lỗi NullPointerException:** Nếu danh sách `numbers` truyền vào là `null`, việc gọi vòng lặp for-each và `numbers.size()` sẽ gây crash chương trình ngay lập tức.
> 2. **Lỗi Giá trị không xác định (Double.NaN):** Nếu danh sách `numbers` rỗng (size = 0), phép tính `(double) sum / numbers.size()` sẽ trở thành `0.0 / 0`. Trong Java, phép chia số thực cho 0 không ném lỗi `ArithmeticException` mà trả về kết quả đặc biệt là `Double.NaN` (Not a Number). Điều này khiến kết quả trung bình bị sai lệch logic nghiệp vụ.

### Mã nguồn Java đã sửa đổi (`AverageCalculator.java`):
```java
import java.util.List;

public class AverageCalculator {

    /**
     * Tính giá trị trung bình của danh sách số nguyên.
     * 
     * @param numbers Danh sách số nguyên đầu vào
     * @return double Giá trị trung bình
     * @throws IllegalArgumentException nếu danh sách null hoặc rỗng
     */
    public static double calculateAverage(List<Integer> numbers) {
        // Trường hợp biên 1: Danh sách đầu vào là null
        if (numbers == null) {
            throw new IllegalArgumentException("Danh sách số nguyên đầu vào không được phép null.");
        }

        // Trường hợp biên 2: Danh sách đầu vào rỗng (size = 0)
        if (numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách số nguyên đầu vào không được phép rỗng.");
        }

        double sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        
        return sum / numbers.size();
    }
}
```

### Mã nguồn JUnit 5 test case (`AverageCalculatorTest.java`):
```java
import org.junit.jupiter.api.Test;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class AverageCalculatorTest {

    // 1. Kiểm thử trường hợp hoạt động bình thường (Happy Path)
    @Test
    void testCalculateAverage_Success() {
        List<Integer> numbers = Arrays.asList(2, 4, 6, 8);
        double expectedAverage = 5.0;
        double actualAverage = AverageCalculator.calculateAverage(numbers);
        assertEquals(expectedAverage, actualAverage, 0.0001);
    }

    // 2. Kiểm thử trường hợp biên đầu vào là null
    @Test
    void testCalculateAverage_NullInput_ThrowsException() {
        IllegalArgumentException exception = assertThrows(
            IllegalArgumentException.class,
            () -> AverageCalculator.calculateAverage(null)
        );
        assertEquals("Danh sách số nguyên đầu vào không được phép null.", exception.getMessage());
    }

    // 3. Kiểm thử trường hợp biên danh sách trống
    @Test
    void testCalculateAverage_EmptyList_ThrowsException() {
        List<Integer> emptyList = Collections.emptyList();
        IllegalArgumentException exception = assertThrows(
            IllegalArgumentException.class,
            () -> AverageCalculator.calculateAverage(emptyList)
        );
        assertEquals("Danh sách số nguyên đầu vào không được phép rỗng.", exception.getMessage());
    }
}
```
