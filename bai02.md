Phần 1 - Phân tích logic
1. Sự khác biệt cơ bản giữa HTTP POST và HTTP PUT

HTTP POST (Tạo mới): Được sử dụng để yêu cầu máy chủ tạo ra một tài nguyên mới. POST không có tính idempotent. Điều này có nghĩa là nếu bạn gửi cùng một yêu cầu POST 10 lần, máy chủ sẽ tạo ra 10 bản ghi hoàn toàn khác nhau (với 10 ID khác nhau).

HTTP PUT (Cập nhật/Thay thế): Được sử dụng để cập nhật hoặc thay thế toàn bộ một tài nguyên đã tồn tại tại một URI cụ thể. PUT có tính idempotent. Nghĩa là dù bạn có gửi yêu cầu PUT 1 lần hay 100 lần với cùng một dữ liệu, trạng thái của tài nguyên trên máy chủ vẫn chỉ thay đổi đúng 1 lần và kết quả cuối cùng không đổi (không đẻ thêm dữ liệu rác).

2. Tại sao đoạn code hiện tại gây lỗi trùng lặp dữ liệu?

Đoạn code ban đầu dồn cả hai chức năng Create và Update vào chung một hàm @PostMapping và xử lý logic bằng lệnh if-else. Điều này gây ra 2 lỗ hổng lớn:

Lỗi Logic trong Code: Ở nhánh else, nếu client gửi lên một customer có chứa id nhưng ID đó không tồn tại trong danh sách (existingCustomer.isEmpty()), code lại tự động thực hiện lệnh customers.add(customer). Thay vì báo lỗi, nó lại chèn thêm một bản ghi mới với cái ID lạ hoắc đó.

Lỗi do "Double-click" (Thiếu Idempotent): Vì dùng POST cho cả việc cập nhật, khi người dùng bấm nút "Lưu" quá nhanh nhiều lần do mạng lag, request đầu tiên có thể đang xử lý, request thứ 2 bay tới mang theo dữ liệu (có thể bị rớt mất ID do lỗi frontend). Hệ thống thấy không có ID, lập tức sinh ra ID mới và tạo thêm 1 bản ghi trùng tên, trùng email.

Phần 2 - Thực thi (Tái cấu trúc Mã nguồn)

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicLong;

@RestController
@RequestMapping("/api/customers")
public class CustomerController {
private List<Customer> customers = new ArrayList<>();
private AtomicLong nextId = new AtomicLong(1);

    static class Customer {
        private Long id; private String name; private String email;
        public Customer() {} 
        public Customer(Long id, String name, String email) { this.id = id; this.name = name; this.email = email; }
        public Long getId() { return id; }
        public void setId(Long id) { this.id = id; }
        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
        public String getEmail() { return email; }
        public void setEmail(String email) { this.email = email; }
    }

    // 1. API TẠO MỚI KHÁCH HÀNG (POST)
    @PostMapping 
    public ResponseEntity<Customer> createCustomer(@RequestBody Customer customer) {
        // Bỏ qua ID từ request (nếu có) để đảm bảo luôn tạo mới một định danh duy nhất
        customer.setId(nextId.getAndIncrement());
        customers.add(customer);
        return new ResponseEntity<>(customer, HttpStatus.CREATED); // Trả về 201 Created
    }

    // 2. API CẬP NHẬT THÔNG TIN KHÁCH HÀNG (PUT)
    // Sử dụng @PathVariable để xác định chính xác tài nguyên cần cập nhật trên URI
    @PutMapping("/{id}")
    public ResponseEntity<Customer> updateCustomer(@PathVariable Long id, @RequestBody Customer customerDetails) {
        Optional<Customer> existingCustomer = customers.stream()
                .filter(c -> c.getId().equals(id))
                .findFirst();

        if (existingCustomer.isPresent()) {
            Customer c = existingCustomer.get();
            // Chỉ cập nhật các trường được phép
            c.setName(customerDetails.getName());
            c.setEmail(customerDetails.getEmail());
            return new ResponseEntity<>(c, HttpStatus.OK); // Trả về 200 OK
        } else {
            // Khách hàng không tồn tại -> Trả về 404 Not Found theo đúng yêu cầu
            return new ResponseEntity<>(HttpStatus.NOT_FOUND); 
        }
    }

    // API Lấy thông tin (Giữ nguyên)
    @GetMapping("/{id}")
    public ResponseEntity<Customer> getCustomerById(@PathVariable Long id) {
        return customers.stream()
                .filter(c -> c.getId().equals(id))
                .findFirst()
                .map(c -> new ResponseEntity<>(c, HttpStatus.OK))
                .orElse(new ResponseEntity<>(HttpStatus.NOT_FOUND));
    }
}