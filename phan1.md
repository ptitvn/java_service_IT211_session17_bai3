Phần 1 – Phân tích logic
@Secured: chỉ kiểm tra role (ví dụ ROLE_PO, ROLE_SM). Nó không hỗ trợ biểu thức động, không thể kiểm tra điều kiện phức tạp dựa trên dữ liệu đầu vào (như taskId, username).

@PreAuthorize: hỗ trợ SpEL (Spring Expression Language), cho phép viết biểu thức linh hoạt, gọi service method để kiểm tra quyền dựa trên dữ liệu.

Với yêu cầu “chỉ người tạo ra một tác vụ mới được phép xóa tác vụ đó”, ta cần kiểm tra dữ liệu động (ai là creator của
task). Vì vậy @PreAuthorize là lựa chọn đúng, vì nó cho phép gọi taskService.isTaskOwner(taskId, username) hoặc so sánh với getTaskCreator(taskId) ngay trong annotation.