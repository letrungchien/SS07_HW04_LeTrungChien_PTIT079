# BÀI 4: Phân tích & Lựa chọn (Prompt yêu cầu thêm Test Case, kiểm thử logic)

# Đáp án lựa chọn: **Phương án B**

---

# 1. Lý do lựa chọn phương án B

Phương án B là prompt tối ưu nhất vì nó mô tả đầy đủ:

* Vai trò của AI.
* Công nghệ kiểm thử.
* Ràng buộc kỹ thuật.
* Edge Cases cần kiểm thử.
* Định dạng đầu ra.

Prompt này giúp AI sinh ra bộ test có độ bao phủ cao và hạn chế bỏ sót các trường hợp biên.

---

# 2. Phân tích theo kỹ năng đặt Prompt kiểm thử

## 2.1 Xác định vai trò (Role)

```text id="tnl4xq"
Hãy đóng vai trò là một Senior QA Engineer.
```

AI sẽ suy nghĩ theo góc nhìn kiểm thử:

* Boundary Testing.
* Edge Cases.
* Test Coverage.
* Assertion.

---

## 2.2 Chỉ rõ công nghệ

Prompt yêu cầu:

* JUnit 5.
* Assertions.
* Parameterized Test.

AI không cần suy đoán framework.

---

## 2.3 Yêu cầu bao phủ Edge Cases

Prompt liệt kê cụ thể:

* null
* chuỗi rỗng
* khoảng trắng
* 7 ký tự
* 21 ký tự
* thiếu chữ hoa
* thiếu chữ thường
* thiếu số
* thiếu ký tự đặc biệt

Điều này giúp tăng độ bao phủ kiểm thử.

---

## 2.4 Sử dụng Parameterized Test

Ưu điểm:

* Giảm trùng lặp mã.
* Dễ mở rộng.
* Dễ bảo trì.
* Chạy nhiều dữ liệu trong một test.

---

## 2.5 Đầu ra rõ ràng

Prompt yêu cầu:

* Mã nguồn hoàn chỉnh.
* Giải thích tiếng Việt.

AI sẽ sinh đúng định dạng.

---

# 3. Loại trừ phương án A

Prompt:

```text id="p4dxw4"
Hãy viết unit test cho PasswordValidator.
```

## Nhược điểm:

* Không chỉ định JUnit.
* Không yêu cầu Parameterized Test.
* Không nêu Edge Cases.
* Không nói về độ bao phủ.

Nguy cơ:

* Thiếu test biên.
* Test không đầy đủ.
* Bỏ sót lỗi logic.

---

# 4. Loại trừ phương án C

Prompt:

```text id="9g4s4o"
Viết lại regex để khỏi viết unit test.
```

## Nhược điểm:

* Tránh kiểm thử thay vì thực hiện kiểm thử.
* Regex ngắn hơn không đảm bảo đúng.
* Không phát hiện lỗi biên.
* Không kiểm tra nghiệp vụ.

Unit test là bắt buộc trong phát triển phần mềm.

---

# 5. Giả sử PasswordValidator

```java id="8ij2oe"
public class PasswordValidator {

    public boolean isValid(String password) {

        if (password == null)
            return false;

        if (password.length() < 8 ||
            password.length() > 20)
            return false;

        if (!password.matches(".*[A-Z].*"))
            return false;

        if (!password.matches(".*[a-z].*"))
            return false;

        if (!password.matches(".*\\d.*"))
            return false;

        if (!password.matches(".*[@#$%].*"))
            return false;

        return true;
    }
}
```

---

# 6. Mã nguồn JUnit 5 hoàn chỉnh

```java id="mkz0w7"
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private PasswordValidator validator;

    @BeforeEach
    void setUp() {
        validator = new PasswordValidator();
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc123@#",
            "Password1@",
            "Hello2024$",
            "StrongPass9%"
    })
    void shouldAcceptValidPasswords(String password) {
        assertTrue(
                validator.isValid(password));
    }

    @ParameterizedTest
    @NullAndEmptySource
    void shouldRejectNullOrEmpty(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@abc"
    })
    void shouldRejectShortPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc12345678901234567@"
    })
    void shouldRejectLongPassword(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "password1@"
    })
    void shouldRejectWithoutUppercase(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "PASSWORD1@"
    })
    void shouldRejectWithoutLowercase(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password@"
    })
    void shouldRejectWithoutDigit(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Password1"
    })
    void shouldRejectWithoutSpecialCharacter(
            String password) {

        assertFalse(
                validator.isValid(password));
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Pass 123@"
    })
    void shouldRejectPasswordContainingSpaces(
            String password) {

        assertFalse(
                validator.isValid(password));
    }
}
```

---

# 7. Độ bao phủ kiểm thử

| Trường hợp           | Kiểm thử |
| -------------------- | -------- |
| Mật khẩu hợp lệ      | Có       |
| null                 | Có       |
| Chuỗi rỗng           | Có       |
| Quá ngắn             | Có       |
| Quá dài              | Có       |
| Thiếu chữ hoa        | Có       |
| Thiếu chữ thường     | Có       |
| Thiếu số             | Có       |
| Thiếu ký tự đặc biệt | Có       |
| Có khoảng trắng      | Có       |

---

