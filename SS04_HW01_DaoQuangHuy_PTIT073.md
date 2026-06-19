# Bài 1: Phân tích & Lựa chọn Prompt

## Đáp án lựa chọn

**Chọn phương án B.**

## Phân tích lý do lựa chọn

Phương án B là prompt tối ưu nhất vì có đầy đủ 5 thành phần quan trọng của một prompt hiệu quả:

### 1. Vai trò

Prompt yêu cầu AI **đóng vai trò là một Java Senior Developer**.

Điều này giúp AI hiểu rằng câu trả lời cần theo hướng chuyên nghiệp, chú trọng chất lượng mã nguồn, khả năng bảo trì và nguyên tắc Clean Code.

### 2. Mục tiêu

Mục tiêu được nêu rất rõ:

> Tái cấu trúc logic rẽ nhánh lồng nhau phức tạp của class `DiscountService` thành các câu lệnh điều kiện bảo vệ.

AI không chỉ được yêu cầu "sửa code" chung chung, mà được định hướng cụ thể phải dùng **guard clauses / return sớm**.

### 3. Ngữ cảnh

Prompt nhắc trực tiếp đến class `DiscountService` và vấn đề của nó là logic rẽ nhánh lồng nhau phức tạp.

Ngữ cảnh này giúp AI hiểu đúng bài toán: đây không phải là viết lại nghiệp vụ mới, mà là tái cấu trúc đoạn mã cũ để dễ đọc hơn.

### 4. Ràng buộc

Phương án B đưa ra các ràng buộc quan trọng:

- Giữ nguyên logic nghiệp vụ tính chiết khấu ban đầu.
- Không thay đổi kiểu dữ liệu đầu vào/đầu ra.
- Sử dụng Java 11.

Những ràng buộc này giúp tránh việc AI tự ý thay đổi hành vi của chương trình hoặc dùng cú pháp không phù hợp với môi trường Java yêu cầu.

### 5. Định dạng đầu ra

Prompt yêu cầu:

- Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh.
- Kèm giải thích ngắn bằng tiếng Việt.

Đây là định dạng rõ ràng, dễ chấm điểm, dễ kiểm tra và dễ sử dụng lại.

## Mã Java sau khi tái cấu trúc bằng guard clauses

```java
public class DiscountService {

    public double calculateDiscount(String type, double amount, boolean isHoliday) {
        if ("VIP".equals(type) && amount > 1000 && isHoliday) {
            return amount * 0.25;
        }

        if ("VIP".equals(type) && amount > 1000) {
            return amount * 0.20;
        }

        if ("VIP".equals(type)) {
            return amount * 0.15;
        }

        if (amount > 500 && isHoliday) {
            return amount * 0.10;
        }

        if (amount > 500) {
            return amount * 0.05;
        }

        return 0;
    }
}
```

Đoạn mã trên loại bỏ các khối `if-else` lồng nhau, sử dụng return sớm để làm rõ từng trường hợp tính chiết khấu, đồng thời vẫn giữ nguyên logic nghiệp vụ ban đầu.

## Phân tích lý do loại trừ các phương án còn lại

### Phương án A

> "Tái cấu trúc code Java trên để nó đẹp hơn."

Phương án A quá chung chung và thiếu hầu hết các thành phần quan trọng:

- Không có vai trò cụ thể cho AI.
- Mục tiêu "đẹp hơn" rất mơ hồ, không nói rõ phải dùng guard clauses.
- Không nêu rõ ràng buộc phải giữ nguyên nghiệp vụ.
- Không nêu phiên bản Java.
- Không yêu cầu định dạng đầu ra cụ thể.

Nguy cơ lớn nhất là AI có thể tự ý thay đổi cấu trúc hoặc logic tính chiết khấu, ví dụ đổi sang `switch`, tạo class phụ, dùng map cấu hình hoặc sửa nhầm các mức phần trăm.

### Phương án C

> "Hãy sửa code Java này, bỏ bớt if-else lồng nhau đi và sử dụng cấu trúc Java Stream API để viết ngắn gọn nhất có thể."

Phương án C không phù hợp với bài toán vì:

- Yêu cầu dùng Java Stream API là không cần thiết cho logic điều kiện đơn giản.
- Stream API phù hợp hơn với xử lý tập hợp dữ liệu, không phù hợp để thay thế các nhánh nghiệp vụ rõ ràng như bài toán này.
- Mục tiêu "ngắn gọn nhất có thể" có thể làm mã khó đọc hơn.
- Không ràng buộc rõ việc bảo toàn logic nghiệp vụ.
- Không yêu cầu dùng guard clauses đúng như đề bài.

Nguy cơ của phương án C là AI có thể viết code phức tạp hơn, khó bảo trì hơn hoặc dùng Stream một cách gượng ép, làm sai tinh thần Clean Code.
