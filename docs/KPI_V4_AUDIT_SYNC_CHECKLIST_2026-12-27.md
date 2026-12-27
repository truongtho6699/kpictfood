# CT FOOD KPI — Checklist kiểm toán và đồng bộ mã nguồn (2026-12-27)

> Tài liệu điều phối. **Không phải bản sao mã Production** và **không chứa dữ liệu nhân sự/lương**.

## Nguồn và trạng thái
- GitHub: `truongtho6699/kpictfood` — hiện có frontend mẫu và README mô tả Sheet/URL cũ.
- Nguồn dữ liệu hiện hành: Google Sheets KPI CT Food; phần lương mô phỏng V4, công theo báo cáo V4.
- Apps Script: scriptId phải xác minh từ môi trường sản xuất; dự án đã biết `1B3RYJq1BjH9mNDJ0a_Jpznho7s7e7YEcZZ9aSB1COntPF90QQ9Ly19yo`.
- Trạng thái kết nối: `connection_status` connected nhưng `read_project` và `list_deployments` thất bại vì không gia hạn được phiên Google. **Chưa xác minh HEAD và deployment đang chạy.**
- Vì repository public, không commit token/secret/hash mật khẩu/danh sách tài khoản/email cá nhân/dữ liệu tính lương, cũng không commit spreadsheet export.

## Quy tắc nghiệp vụ đã được xác nhận
1. P1 cố định, không tính tỷ lệ theo ngày công.
2. Ngày có ghi nhận báo cáo KPI được coi là ngày làm việc; lịch công chuẩn theo cấu hình.
3. P3 có thể tạm tính khi một phần KPI có kết quả. Quản lý duyệt thì tính lại và lưu kết quả duyệt/chốt.
4. Cơ cấu Cao Ánh Hồng theo V3/V4: P1 11.000.000, P2 đủ công 19.000.000, quỹ P3 39.000.000 (dữ liệu mô phỏng, không phải chi lương).

## Danh sách Issue
| Issue | Mức | Chủ đề |
| --- | --- | --- |
| #1 | P0 | P3 tạm tính theo tổng trọng số KPI giao |
| #2 | P0 | P3 sau duyệt và snapshot chốt |
| #3 | P0 | Đối soát 24 vị trí / chốt lương |
| #4 | P1 | Công theo báo cáo / ngoại lệ |
| #5 | P1 | KPI Trưởng phòng kinh doanh, đơn vị & trùng |
| #6 | P1 | Phân quyền API và dữ liệu lương |
| #7 | P1 | UAT Dashboard theo cấp |
| #8 | P1 | Đồng bộ Apps Script và quản trị phiên bản |
| #9 | P2 | Hiệu năng, hồi quy |

## Quy trình đồng bộ Apps Script → GitHub
- [ ] Kết nối lại Apps Script và xác nhận được `read_project`, `list_deployments`.
- [ ] Đọc đầy đủ từng file, manifest tên/filetype, revision, số phiên bản đang chạy.
- [ ] Xác minh ứng dụng Production và HEAD có khác nhau không; không tự chọn HEAD thay cho Production.
- [ ] Kiểm tra nội dung nhạy cảm và cấu hình hardcode; chuyển biến môi trường sang Script Properties.
- [ ] Tạo nhánh `sync/appsscript-source-2026-12`, đặt mã vào `apps-script/`, ghi chú nguồn/phiên bản.
- [ ] Rà soát diff và chạy kiểm thử tĩnh/tương đương UI/API; mở PR để review.
- [ ] Sau review mới merge; deployment phải được phê duyệt riêng, kiểm chứng version và có rollback.

## Nguyên tắc chốt Issue
- Có liên kết commit/PR và ảnh/bảng bằng chứng kiểm thử (đã loại thông tin nhạy cảm).
- Phân biệt trạng thái: đã tạo mã, đã kiểm thử, đã triển khai, đã xác minh.
- Chỉ đóng khi tiêu chí nghiệm thu đạt; không đóng do đã viết checklist.

## Điểm cần xác minh
- Bản V4 đã tính P3 tạm trong Sheets nhưng chưa xác minh mã Web App dùng đúng thuật toán.
- Việc duyệt KPI chưa chứng minh liên thông đến P3 cuối cùng.
- README nguồn cũ chưa được đổi sang mô tả Production vì chưa xác minh được deployment.
