1. Tại sao thiếu CascadeType.ALL lại gây ra lỗi TransientObjectException?
   Lỗi TransientObjectException: object references an unsaved transient instance xảy ra do cách Hibernate quản lý vòng đời của đối tượng:

Khi bạn tạo mới một Prescription và thêm các PrescriptionDetail vào danh sách details bằng từ khóa new, các đối tượng này đang ở trạng thái Transient (tạm thời, chưa được Hibernate quản lý và chưa có ID trong Database).

Khi bạn gọi lệnh session.save(prescription), Hibernate chuyển Prescription sang trạng thái Persistent để lưu vào DB.

Tuy nhiên, theo mặc định, Hibernate không tự động làm điều tương tự với các object con bên trong nó. Nó thấy Prescription đang cố gắng liên kết với những PrescriptionDetail "vô danh" (chưa được lưu), nên nó báo lỗi ngay lập tức để bảo vệ tính toàn vẹn dữ liệu.