# BÀI 4: Phân tích & Lựa chọn Prompt viết Unit Test

## 1. Đáp án: B

---

## 2. Phân tích vì sao phương án B tối ưu

### 2.1 Rõ vai trò (Role Prompting)
- Đặt AI vào vai **Senior QA Engineer**
  → Tăng chất lượng:
- Tư duy kiểm thử đầy đủ
- Không bỏ sót edge case

---

### 2.2 Ràng buộc kỹ thuật cụ thể

- Yêu cầu rõ:
    - JUnit 5
    - Assertions
    - Parameterized Test

→ Tránh:
- AI dùng JUnit 4
- Viết test rời rạc, lặp code

---

### 2.3 Bao phủ Edge Cases đầy đủ

Prompt B liệt kê rõ:
- null
- empty
- khoảng trắng
- quá ngắn (7 ký tự)
- quá dài (21 ký tự)
- thiếu từng thành phần:
    - chữ hoa
    - chữ thường
    - số
    - ký tự đặc biệt

→ Đây là yếu tố quan trọng nhất trong kiểm thử

---

### 2.4 Tối ưu kiểm thử bằng Parameterized Test

- Dùng `@ParameterizedTest`, `@ValueSource`
  → Lợi ích:
- Giảm duplication
- Dễ mở rộng test
- Clean code hơn

---

### 2.5 Yêu cầu Output rõ ràng

- Code hoàn chỉnh
- Có giải thích tiếng Việt

→ Giúp:
- Dễ học
- Dễ nộp bài

---

## 3. Loại trừ các phương án khác

### Phương án A

Nhược điểm:
- Quá chung chung
- Không yêu cầu:
    - Parameterized Test
    - Edge cases cụ thể
- Nguy cơ:
    - Thiếu test
    - Test không đầy đủ
    - Viết nhiều test trùng lặp

→ Không đảm bảo chất lượng kiểm thử

---

### Phương án C

Sai hướng hoàn toàn:
- Né tránh viết test
- Viết lại logic bằng regex

Nguy cơ:
- Bug mới phát sinh
- Không verify logic cũ
- Vi phạm nguyên tắc:
  → “Code không test = code không đáng tin”

→ Không phù hợp mục tiêu bài toán

---

## 4. Mã nguồn JUnit 5 Test Class

```java
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.ValueSource;
import static org.junit.jupiter.api.Assertions.*;

public class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    // Test valid passwords
    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef1@",
            "StrongP@ss1",
            "Valid123#",
            "Test@1234A"
    })
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    // Test null & empty
    @ParameterizedTest
    @ValueSource(strings = {
            "",
            " ",
            "       "
    })
    void shouldReturnFalseForEmptyOrBlankPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    // Test too short
    @ParameterizedTest
    @ValueSource(strings = {
            "Ab1@",
            "A1@bc",
            "Abc1@2"
    })
    void shouldReturnFalseForTooShortPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    // Test too long
    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefghijklmnopqrstu1@", // 21 chars
            "VeryLongPassword12345@"
    })
    void shouldReturnFalseForTooLongPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    // Missing uppercase
    @ParameterizedTest
    @ValueSource(strings = {
            "abcdef1@",
            "password1@"
    })
    void shouldReturnFalseWhenMissingUppercase(String password) {
        assertFalse(validator.isValid(password));
    }

    // Missing lowercase
    @ParameterizedTest
    @ValueSource(strings = {
            "ABCDEF1@",
            "PASSWORD1@"
    })
    void shouldReturnFalseWhenMissingLowercase(String password) {
        assertFalse(validator.isValid(password));
    }

    // Missing digit
    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefg@",
            "Password@"
    })
    void shouldReturnFalseWhenMissingDigit(String password) {
        assertFalse(validator.isValid(password));
    }

    // Missing special character
    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdefg1",
            "Password123"
    })
    void shouldReturnFalseWhenMissingSpecialCharacter(String password) {
        assertFalse(validator.isValid(password));
    }

    // Test null separately
    @org.junit.jupiter.api.Test
    void shouldReturnFalseForNullPassword() {
        assertFalse(validator.isValid(null));
    }
}
```