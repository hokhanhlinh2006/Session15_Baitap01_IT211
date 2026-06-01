Phần 1 - Phân tích logic: Mặc dù đã có Spring Security, tại sao tài khoản 'user'
(giả sử có, nhưng không phải ADMIN) vẫn có thể truy cập được '/admin/orders' sau khi đăng nhập?
Hãy giải thích nguyên nhân gốc rễ dựa trên cấu hình SecurityFilterChain hiện tại.

Phần 1: Phân tích logic

Trong cấu hình hiện tại:

.authorizeHttpRequests(authorize -> authorize
.requestMatchers("/").permitAll()
.anyRequest().authenticated()
)

hệ thống chỉ kiểm tra xem người dùng đã đăng nhập hay chưa mà không kiểm tra vai trò của người dùng.

Khi tài khoản user đăng nhập thành công, Spring Security xem người dùng đã được xác thực (authenticated). 
Sau đó request đến đường dẫn /admin/orders sẽ khớp với quy tắc:

.anyRequest().authenticated()

Do không có quy tắc nào yêu cầu vai trò ADMIN đối với đường dẫn /admin/**, nên bất kỳ người dùng nào đã đăng nhập, 
kể cả người dùng có vai trò USER, đều có thể truy cập trang quản trị.

Nguyên nhân gốc rễ là cấu hình SecurityFilterChain thiếu quy tắc phân quyền dựa trên vai trò (hasRole("ADMIN")) cho nhóm đường dẫn /admin/**.