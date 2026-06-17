# Bài 3: Đọc hiểu & Dò lỗi qua Prompt

## Prompt mới do em thiết kế

```text
Hãy kiểm tra lỗi logic nghiệp vụ trong đoạn code Java dưới đây. Bối cảnh là hàm tính VAT 10% cho hóa đơn sản phẩm, nhưng amount không được là số âm hoặc bằng 0; nếu amount <= 0 thì cần chặn lỗi bằng cách báo ngoại lệ rõ ràng. Hãy sửa lại code Java để xử lý trường hợp biên này.

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}
```

## Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0");
        }

        return amount * 0.1;

    }

}
```
