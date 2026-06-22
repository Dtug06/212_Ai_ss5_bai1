# BÀI 1: PHÂN TÍCH & LỰA CHỌN (CHAIN-OF-THOUGHT PROMPTING)

## 1. Đáp án lựa chọn

**Phương án tối ưu: B**

---

## 2. Phân tích vì sao phương án B là lựa chọn tốt nhất

Phương án B áp dụng đầy đủ kỹ thuật **Chain-of-Thought (CoT)**, yêu cầu AI suy luận từng bước trước khi sinh mã nguồn. Điều này đặc biệt quan trọng đối với các bài toán nghiệp vụ có nhiều quy tắc như tính thuế thu nhập cá nhân.

### 2.1. Áp dụng đúng nguyên tắc Chain-of-Thought

Prompt yêu cầu AI thực hiện:

1. Phân tích thu nhập tính thuế.
2. Xác định các bậc thuế.
3. Chạy thử bằng ví dụ thực tế.
4. Cuối cùng mới viết mã.

Nhờ đó AI có thể:

* Hiểu đúng nghiệp vụ.
* Tránh sai công thức.
* Kiểm tra kết quả trước khi lập trình.
* Giảm nguy cơ sai ranh giới các bậc thuế.

---

### 2.2. Đáp ứng đầy đủ cấu trúc 5 thành phần của Prompt

| Thành phần    | Nội dung                               |
| ------------- | -------------------------------------- |
| Role          | Java Developer và chuyên gia tài chính |
| Task          | Viết class tính thuế TNCN              |
| Context       | Java 17, BigDecimal, biểu thuế         |
| Constraint    | Tránh sai số, đúng quy định            |
| Output Format | Phân tích → Dry-run → Viết code        |

Prompt càng đầy đủ thì kết quả AI càng chính xác.

---

### 2.3. Sử dụng BigDecimal

Tiền tệ không nên sử dụng:

* float
* double

Do có thể phát sinh sai số.

Ví dụ:

```java
0.1 + 0.2 = 0.30000000000000004
```

BigDecimal giúp:

* Chính xác số tiền.
* Đúng nghiệp vụ tài chính.
* Hạn chế lỗi làm tròn.

---

## 3. Phân tích loại trừ các phương án còn lại

### 3.1. Phương án A

```text
"Hãy viết hàm Java tính thuế thu nhập cá nhân lũy tiến theo biểu thuế Việt Nam hiện hành. Hãy tối ưu nhất."
```

#### Nhược điểm:

* Không có ngữ cảnh.
* Không chỉ định Java phiên bản nào.
* Không quy định kiểu dữ liệu.
* Không có quy trình suy luận.
* AI có thể viết code ngay.

Nguy cơ:

* Sai bậc thuế.
* Sai phép tính.
* Sai làm tròn.
* Khó kiểm tra.

---

### 3.2. Phương án C

```text
"Hãy đóng vai Senior Developer và sử dụng Stream API song song."
```

#### Nhược điểm:

* Tập trung vào hiệu năng thay vì tính đúng đắn.
* Thuế TNCN chỉ có 7 bậc nên không cần song song hóa.
* Stream API làm thuật toán khó hiểu hơn.
* Khó kiểm thử và bảo trì.

Nguy cơ:

* Logic phức tạp.
* Khó phát hiện lỗi.

---

## 4. Dry-run ví dụ

### Dữ liệu:

* Tổng thu nhập: 30.000.000 VNĐ
* Người phụ thuộc: 1
* Bảo hiểm: 0

### Giảm trừ:

* Bản thân: 11.000.000
* Người phụ thuộc: 4.400.000

Tổng giảm trừ:

```text
15.400.000 VNĐ
```

Thu nhập tính thuế:

```text
30.000.000 - 15.400.000
= 14.600.000 VNĐ
```

---

### Tính thuế:

#### Bậc 1:

```text
5.000.000 × 5%
= 250.000
```

#### Bậc 2:

```text
5.000.000 × 10%
= 500.000
```

#### Bậc 3:

```text
4.600.000 × 15%
= 690.000
```

Tổng thuế:

```text
1.440.000 VNĐ
```

---

## 5. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class PersonalIncomeTaxCalculator {

    private static final BigDecimal PERSONAL_DEDUCTION =
            new BigDecimal("11000000");

    private static final BigDecimal DEPENDENT_DEDUCTION =
            new BigDecimal("4400000");

    private static final BigDecimal INSURANCE_RATE =
            new BigDecimal("0.105");

    public static BigDecimal calculateTax(
            BigDecimal totalIncome,
            int dependents,
            boolean hasInsurance) {

        BigDecimal insurance = BigDecimal.ZERO;

        if (hasInsurance) {
            insurance = totalIncome.multiply(INSURANCE_RATE);
        }

        BigDecimal deductions =
                PERSONAL_DEDUCTION
                        .add(DEPENDENT_DEDUCTION.multiply(
                                BigDecimal.valueOf(dependents)))
                        .add(insurance);

        BigDecimal taxableIncome =
                totalIncome.subtract(deductions);

        if (taxableIncome.compareTo(BigDecimal.ZERO) <= 0) {
            return BigDecimal.ZERO;
        }

        return calculateProgressiveTax(taxableIncome);
    }

    private static BigDecimal calculateProgressiveTax(
            BigDecimal income) {

        BigDecimal tax = BigDecimal.ZERO;

        BigDecimal[] limits = {
                new BigDecimal("5000000"),
                new BigDecimal("10000000"),
                new BigDecimal("18000000"),
                new BigDecimal("32000000"),
                new BigDecimal("52000000"),
                new BigDecimal("80000000")
        };

        BigDecimal[] rates = {
                new BigDecimal("0.05"),
                new BigDecimal("0.10"),
                new BigDecimal("0.15"),
                new BigDecimal("0.20"),
                new BigDecimal("0.25"),
                new BigDecimal("0.30"),
                new BigDecimal("0.35")
        };

        BigDecimal previous = BigDecimal.ZERO;

        for (int i = 0; i < limits.length; i++) {

            if (income.compareTo(limits[i]) > 0) {

                BigDecimal amount =
                        limits[i].subtract(previous);

                tax = tax.add(
                        amount.multiply(rates[i]));

                previous = limits[i];

            } else {

                BigDecimal amount =
                        income.subtract(previous);

                tax = tax.add(
                        amount.multiply(rates[i]));

                return tax.setScale(
                        0,
                        RoundingMode.HALF_UP);
            }
        }

        BigDecimal remaining =
                income.subtract(limits[5]);

        tax = tax.add(
                remaining.multiply(rates[6]));

        return tax.setScale(
                0,
                RoundingMode.HALF_UP);
    }

    public static void main(String[] args) {

        BigDecimal income =
                new BigDecimal("30000000");

        BigDecimal tax =
                calculateTax(income, 1, false);

        System.out.println(
                "Thuế phải nộp: "
                + tax
                + " VNĐ");
    }
}
