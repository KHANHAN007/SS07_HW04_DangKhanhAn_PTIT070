# BÀI 4: Phân tích & Lựa chọn

## Prompt yêu cầu thêm test case, kiểm thử logic

## Đáp án lựa chọn

**Phương án B**

## Phân tích lý do lựa chọn

Phương án B là prompt tối ưu nhất vì mô tả rõ vai trò, mục tiêu kiểm thử, công cụ sử dụng và các trường hợp biên cần bao phủ.

Prompt này tốt ở các điểm:

* **Vai trò rõ ràng:** AI được yêu cầu đóng vai **Senior QA Engineer**, phù hợp với nhiệm vụ thiết kế test case.
* **Mục tiêu cụ thể:** Viết unit test cho `PasswordValidator`, không yêu cầu viết lại logic chính.
* **Công cụ rõ ràng:** Sử dụng **JUnit 5**, `Assertions`, `@ParameterizedTest`, `@ValueSource`.
* **Bao phủ edge cases:** Prompt liệt kê rõ các trường hợp cần test như `null`, chuỗi rỗng, quá ngắn, quá dài, thiếu chữ hoa, thiếu số, thiếu ký tự đặc biệt.
* **Định dạng đầu ra rõ:** Yêu cầu mã nguồn Java JUnit 5 hoàn chỉnh kèm giải thích tiếng Việt.

Nhờ đó, AI có đủ thông tin để sinh ra bộ test có tính bao phủ tốt, dễ đọc và phù hợp với kiểm thử logic.

## Phân tích lý do loại trừ các phương án còn lại

### Phương án A

Phương án A quá chung chung. Prompt chỉ yêu cầu test mật khẩu hợp lệ và không hợp lệ nhưng không liệt kê cụ thể các trường hợp biên. Vì vậy, AI có thể chỉ tạo vài test đơn giản và bỏ sót lỗi quan trọng như mật khẩu `null`, độ dài 7 ký tự, 21 ký tự hoặc thiếu từng thành phần bắt buộc.

### Phương án C

Phương án C sai mục tiêu của đề bài. Đề bài yêu cầu viết test case để kiểm thử `PasswordValidator`, nhưng phương án C lại yêu cầu viết lại hàm validator bằng regex ngắn hơn. Việc viết lại code không thay thế được unit test và còn có nguy cơ tạo ra logic mới chưa được kiểm chứng.

## Mã nguồn JUnit 5 test class

```java id="liul2q"
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.assertFalse;
import static org.junit.jupiter.api.Assertions.assertTrue;

class PasswordValidatorTest {

    private final PasswordValidator passwordValidator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "StrongPass1#",
            "GoldUser2026$",
            "ValidPass99%"
    })
    @DisplayName("Mật khẩu hợp lệ phải trả về true")
    void shouldReturnTrue_whenPasswordIsValid(String password) {
        assertTrue(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @NullSource
    @ValueSource(strings = {
            "",
            " ",
            "       "
    })
    @DisplayName("Mật khẩu null hoặc rỗng phải trả về false")
    void shouldReturnFalse_whenPasswordIsNullOrBlank(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc1@xy",
            "A1@bcde"
    })
    @DisplayName("Mật khẩu dưới 8 ký tự phải trả về false")
    void shouldReturnFalse_whenPasswordIsTooShort(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefghijklmnopq1@xy",
            "VeryLongPassword123@XYZ"
    })
    @DisplayName("Mật khẩu trên 20 ký tự phải trả về false")
    void shouldReturnFalse_whenPasswordIsTooLong(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "abcdefg1@",
            "password2026#"
    })
    @DisplayName("Mật khẩu thiếu chữ hoa phải trả về false")
    void shouldReturnFalse_whenMissingUppercase(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "ABCDEFG1@",
            "PASSWORD2026#"
    })
    @DisplayName("Mật khẩu thiếu chữ thường phải trả về false")
    void shouldReturnFalse_whenMissingLowercase(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefgh@",
            "StrongPass#"
    })
    @DisplayName("Mật khẩu thiếu chữ số phải trả về false")
    void shouldReturnFalse_whenMissingDigit(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefg1",
            "StrongPass2026"
    })
    @DisplayName("Mật khẩu thiếu ký tự đặc biệt phải trả về false")
    void shouldReturnFalse_whenMissingSpecialCharacter(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcd 123@",
            "Pass word1#"
    })
    @DisplayName("Mật khẩu chứa khoảng trắng phải trả về false")
    void shouldReturnFalse_whenPasswordContainsWhitespace(String password) {
        assertFalse(passwordValidator.isValid(password));
    }

    @Test
    @DisplayName("Mật khẩu đúng 8 ký tự và đủ điều kiện phải hợp lệ")
    void shouldReturnTrue_whenPasswordHasMinimumValidLength() {
        assertTrue(passwordValidator.isValid("Abcdef1@"));
    }

    @Test
    @DisplayName("Mật khẩu đúng 20 ký tự và đủ điều kiện phải hợp lệ")
    void shouldReturnTrue_whenPasswordHasMaximumValidLength() {
        assertTrue(passwordValidator.isValid("Abcdefghijklmno12@#"));
    }
}
```

## Ghi chú

Bộ test trên tập trung kiểm tra đầy đủ các nhóm trường hợp:

* Mật khẩu hợp lệ.
* Mật khẩu null hoặc rỗng.
* Độ dài biên 8 và 20 ký tự.
* Quá ngắn và quá dài.
* Thiếu từng thành phần bắt buộc.
* Có khoảng trắng.

Nhờ dùng `@ParameterizedTest`, nhiều dữ liệu kiểm thử được gom lại gọn gàng, dễ mở rộng và dễ bảo trì.
