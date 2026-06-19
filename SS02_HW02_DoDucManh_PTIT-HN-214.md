# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## 1. Prompt sau khi tối ưu

```text
Hãy viết lớp Java tên là VNPayPaymentService để hỗ trợ xử lý thanh toán trực tuyến qua VNPay.

Yêu cầu bảo mật:

- Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn.
- Sử dụng biến môi trường (Environment Variable) để nạp khóa bí mật bằng hàm System.getenv().
- Tên biến môi trường sử dụng là VNPAY_HASH_SECRET.
- Nếu biến môi trường không tồn tại, bằng null hoặc chuỗi rỗng thì phải ném ra IllegalStateException với thông báo lỗi rõ ràng.
- Viết mã theo hướng an toàn và dễ bảo trì.
- Tạo phương thức getHashSecret() để lấy khóa bí mật từ biến môi trường.
- Thêm ví dụ phương thức createPayment() mô phỏng việc sử dụng khóa bí mật khi tạo giao dịch thanh toán.
- Trả về mã nguồn Java hoàn chỉnh nằm trong một khối code markdown.
```

## 2. Mã nguồn Java an toàn do AI sinh ra

```java
public class VNPayPaymentService {

    private static final String ENV_SECRET_KEY = "VNPAY_HASH_SECRET";

    /**
     * Lấy khóa bí mật từ biến môi trường.
     */
    private String getHashSecret() {
        String secret = System.getenv(ENV_SECRET_KEY);

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Missing required environment variable: " + ENV_SECRET_KEY
            );
        }

        return secret;
    }

    /**
     * Mô phỏng tạo giao dịch thanh toán VNPay.
     */
    public void createPayment(String orderId, double amount) {

        String hashSecret = getHashSecret();

        System.out.println("Creating VNPay payment...");
        System.out.println("Order ID: " + orderId);
        System.out.println("Amount: " + amount);

        // Thực tế sẽ dùng hashSecret để tạo chữ ký bảo mật
        System.out.println("Secret key loaded securely from environment variable.");
    }

    public static void main(String[] args) {

        VNPayPaymentService service = new VNPayPaymentService();

        service.createPayment("ORDER001", 100000);
    }
}
```

## Giải thích

Prompt mới đã loại bỏ hoàn toàn việc gửi API Key thật cho AI. Thay vì hardcode khóa bí mật trong mã nguồn, hệ thống sử dụng biến môi trường thông qua `System.getenv()`. Ngoài ra chương trình còn kiểm tra trường hợp biến môi trường bị thiếu hoặc rỗng và ném ra `IllegalStateException`, giúp đảm bảo an toàn khi triển khai và vận hành hệ thống.