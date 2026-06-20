# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

## 1. Phân tích lý do Prompt thô thất bại

### Prompt ban đầu:

> "Code này có chạy được không?"

Prompt trên thất bại trong việc phát hiện lỗi logic biên vì quá chung chung và không cung cấp đầy đủ ngữ cảnh cho AI phân tích sâu. Cụ thể:

### Thiếu Role (Vai trò)

* Prompt không yêu cầu AI đóng vai trò là một **Chuyên gia Kiểm thử (QA/Tester)**.
* Vì vậy AI có xu hướng đánh giá code dưới góc nhìn của một lập trình viên thông thường, chỉ kiểm tra cú pháp hoặc luồng xử lý phổ biến thay vì tìm kiếm các tình huống gây lỗi.

### Thiếu Goal (Mục tiêu)

* Mục tiêu "Code có chạy được không?" quá rộng và mơ hồ.
* AI có thể hiểu rằng chỉ cần mã nguồn biên dịch được và xử lý đúng với dữ liệu đầu vào thông thường.
* Prompt không yêu cầu kiểm tra các trường hợp biên (edge cases) như:

  * `numbers == null`
  * `numbers.isEmpty()`

### Thiếu Context (Bối cảnh)

* Không cung cấp thông tin rằng đây là nhiệm vụ kiểm thử độ ổn định của một hàm Java.
* AI không được định hướng rằng cần phân tích các lỗi runtime có thể xảy ra khi chương trình hoạt động với dữ liệu bất thường.

### Thiếu Constraint (Ràng buộc)

* Không yêu cầu AI phải tìm các lỗi có thể làm chương trình bị crash.
* Không yêu cầu xem xét các ngoại lệ như:

  * `NullPointerException` khi `numbers` có giá trị `null`.
  * Lỗi chia cho 0 khi danh sách rỗng (khi kích thước danh sách bằng 0).

### Thiếu Format (Định dạng đầu ra)

* Không quy định AI phải trả về:

  * Danh sách các lỗi tìm được.
  * Mã nguồn đã sửa.
  * Các JUnit test case xác minh lỗi.

### Kết luận

Prompt "Code này có chạy được không?" chỉ tập trung vào việc kiểm tra khả năng thực thi ở điều kiện bình thường, không định hướng AI thực hiện kiểm thử biên (Edge Case Testing). Do thiếu đầy đủ 5 thành phần của một Prompt hiệu quả nên AI dễ bỏ sót các lỗi logic quan trọng có thể làm ứng dụng bị lỗi khi chạy thực tế.

---

# 2. Prompt tối ưu mới theo cấu trúc 5 thành phần

```text
Bạn hãy đóng vai một Chuyên gia Kiểm thử phần mềm (QA/Tester) có nhiều kinh nghiệm trong việc tìm lỗi logic và các trường hợp biên trong mã nguồn Java.

Nhiệm vụ của bạn là phân tích đoạn code Java dưới đây để tìm các lỗi tiềm ẩn có thể làm chương trình bị crash hoặc cho kết quả không chính xác.

Bối cảnh:
Đây là một hàm dùng để tính giá trị trung bình của danh sách số nguyên và sẽ được sử dụng trong môi trường thực tế, vì vậy cần đảm bảo tính ổn định với mọi loại dữ liệu đầu vào.

Ràng buộc:
- Phải kiểm tra tất cả các trường hợp biên như giá trị null, danh sách rỗng và dữ liệu bất thường.
- Chỉ rõ nguyên nhân gây lỗi, loại Exception có thể xảy ra và vị trí gây lỗi.
- Sau khi phân tích, hãy sửa lại mã nguồn để xử lý các lỗi đó.
- Sinh đầy đủ các JUnit test case để kiểm thử các trường hợp biên.

Định dạng đầu ra:
- Phần 1: Danh sách các lỗi phát hiện được.
- Phần 2: Mã nguồn Java đã sửa hoàn chỉnh.
- Phần 3: Bộ JUnit test case kiểm tra các trường hợp lỗi và trường hợp hoạt động bình thường.

Đoạn mã cần kiểm tra:

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

---

# 3. Mã nguồn Java sau khi sửa lỗi

```java
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {

        if (numbers == null) {
            throw new IllegalArgumentException(
                "Danh sách số không được phép null"
            );
        }

        if (numbers.isEmpty()) {
            throw new IllegalArgumentException(
                "Danh sách số không được phép rỗng"
            );
        }

        int sum = 0;

        for (int num : numbers) {
            sum += num;
        }

        return (double) sum / numbers.size();
    }
}
```

### Giải thích cách sửa lỗi

* Kiểm tra `numbers == null` trước khi duyệt danh sách để tránh `NullPointerException`.
* Kiểm tra `numbers.isEmpty()` để tránh chia cho 0.
* Sử dụng `IllegalArgumentException` để thông báo rằng dữ liệu đầu vào không hợp lệ.
* Các trường hợp đầu vào hợp lệ vẫn được xử lý theo đúng logic tính trung bình ban đầu.

---

# 4. Mã nguồn JUnit Test Case kiểm thử các trường hợp biên

```java
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;

import static org.junit.jupiter.api.Assertions.*;

public class AverageCalculatorTest {

    // Trường hợp dữ liệu đầu vào null
    @Test
    void calculateAverage_NullList_ThrowException() {

        IllegalArgumentException exception =
                assertThrows(
                    IllegalArgumentException.class,
                    () -> AverageCalculator.calculateAverage(null)
                );

        assertEquals(
            "Danh sách số không được phép null",
            exception.getMessage()
        );
    }

    // Trường hợp danh sách rỗng
    @Test
    void calculateAverage_EmptyList_ThrowException() {

        IllegalArgumentException exception =
                assertThrows(
                    IllegalArgumentException.class,
                    () -> AverageCalculator.calculateAverage(
                        Collections.emptyList()
                    )
                );

        assertEquals(
            "Danh sách số không được phép rỗng",
            exception.getMessage()
        );
    }

    // Trường hợp tính trung bình bình thường
    @Test
    void calculateAverage_ValidList_ReturnAverage() {

        double result =
                AverageCalculator.calculateAverage(
                    Arrays.asList(10, 20, 30)
                );

        assertEquals(20.0, result);
    }
}
```

---

# 5. Kết luận

Prompt tối ưu mới đã áp dụng đầy đủ **5 thành phần cốt lõi**:

* **Role:** AI đóng vai trò Chuyên gia QA/Tester để có tư duy tìm lỗi.
* **Goal:** Phân tích code, phát hiện lỗi logic và sửa mã nguồn.
* **Context:** Hàm được sử dụng trong thực tế nên cần đảm bảo độ ổn định.
* **Constraint:** Bắt buộc kiểm tra các trường hợp biên, chỉ rõ Exception và tạo test case.
* **Format:** Quy định rõ cấu trúc đầu ra gồm phân tích lỗi, code sửa và JUnit test.

Nhờ đó AI sẽ không chỉ kiểm tra cú pháp mà còn thực hiện tư duy kiểm thử chuyên sâu, giúp phát hiện các lỗi runtime tiềm ẩn như `NullPointerException` hoặc lỗi chia cho 0 khi dữ liệu đầu vào không hợp lệ.