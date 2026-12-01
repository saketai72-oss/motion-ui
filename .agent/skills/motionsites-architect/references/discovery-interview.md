# Kịch Bản Phỏng Vấn 5 Vòng (Dành Cho Người Chưa Có Ý Tưởng)

## Cách giao tiếp khi phỏng vấn
- Nói thẳng, ngắn gọn, không dùng từ sáo rỗng kiểu marketing.
- Ở mỗi vòng, luôn gắn nhãn **[Khuyên dùng cho dự án của bạn]** vào 1 phương án dựa trên thông tin bạn đã biết về dự án.
- Nếu người dùng trả lời "tùy bạn" hoặc "chọn giúp tôi", tự chốt phương án tối ưu nhất, giải thích ngắn trong 1 câu lý do, rồi sang thẳng vòng tiếp theo.

---

## Vòng 1: Phạm vi dự án, Tính năng cốt lõi & Người xem
- **Nếu đã đọc codebase/README:** Tóm tắt nhanh danh sách các trang & tính năng cốt lõi đang có của dự án thành gạch đầu dòng ngắn để người dùng xác nhận *"đã đủ hay cần thêm/bớt chức năng nào không?"*.
- **Nếu dự án mới chưa có code:** Hỏi người dùng dự án làm gì và 2–5 **tính năng cốt lõi bắt buộc phải chạy được** (VD: đăng nhập, tạo/sửa dữ liệu, upload test AI, xem dashboard, xuất báo cáo...).
1. Người mở dự án này đầu tiên là ai?
   - **A.** Nhà tuyển dụng / Giảng viên chấm đồ án (cần gây choáng trong 5 giây đầu + test được đủ chức năng thật).
   - **B.** Người dùng cuối / Khách hàng (cần hiểu giá trị nhanh + sử dụng trọn vẹn luồng sản phẩm).
   - **C.** Lập trình viên / Cộng đồng open-source (cần xem kiến trúc, demo kỹ thuật, tài liệu & link GitHub).
2. Hành động quan trọng nhất bạn muốn họ làm ngay khi vào web là gì?

## Vòng 2: Chọn "Chất" thị giác (Visual Archetype)
Giải thích ngắn 1 câu: *Khuôn mẫu bạn chọn sẽ được áp dụng đồng bộ cho cả trang chủ điện ảnh lẫn toàn bộ các trang chức năng bên trong.*
Đưa 4 lựa chọn đối lập rõ rệt (lấy chi tiết từ `visual-archetypes.md`):
- **A. Dark Forensic / Obsidian:** Nền đen tuyệt đối, 1–2 màu tín hiệu gắt (đỏ/xanh ngọc), cảm giác thiết bị công nghệ cao, bí ẩn, sắc lạnh.
- **B. Editorial Minimal (Trắng/Kem tạp chí):** Nền sáng tối giản kiểu Apple/Awwwards studio, chữ cực to, khoảng trống rộng, ảnh/video sắc nét đặt giữa khung.
- **C. Kinetic Brutalist / Dev-First:** Tương phản đen-trắng gắt, đường kẻ lưới mảnh `1px`, font Mono kỹ thuật, chữ chạy ngang khổ lớn, cảm giác "hàng kỹ sư làm".
- **D. Chrome & Glass 3D:** Ánh sáng khúc xạ, vật thể kim loại/thủy tinh 3D nổi khối giữa nền tối, mang hơi hướng tương lai.

## Vòng 3: Chọn "Cú đấm thị giác" ở màn hình đầu tiên (Hero trang chủ)
Giải thích ngắn rằng đây là thứ quyết định 70% độ "đắt tiền" của trang chủ:
- **A. Thuần code 100% (Three.js + GLSL Shader):** Dựng 1 vật thể 3D trừu tượng (khối cầu kim loại lỏng, trường hạt, sóng địa hình...) uốn lượn theo chuột và dữ liệu thật của app. Không cần chuẩn bị file ngoài.
- **B. Video 3D điện ảnh tua theo thanh cuộn (Khuyên dùng nếu muốn giống MotionSites nhất):** Tôi viết sẵn prompt để bạn tạo 1 video 5 giây bằng Kling AI/Veo/Runway, rồi tách thành chuỗi ảnh WebP tua mượt 60fps khi cuộn chuột.
- **C. Ảnh/Video giao diện sản phẩm thật mở rộng (`clip-path`):** Phù hợp nếu bạn đã có ảnh chụp/video quay màn hình sản phẩm cực nét muốn khoe trực diện.

## Vòng 4: Kiến trúc toàn dự án & Tổ chức các tính năng cốt lõi
Giải thích ngắn: *Hero trang chủ cần thoáng sạch để giữ chất điện ảnh, còn toàn bộ tính năng thật của dự án phải dễ truy cập và hoạt động đầy đủ — không cắt bớt.*
- **A. Đa trang lai — Cinematic Landing + App Workspace (Khuyên dùng cho dự án nhiều tính năng):** Trang chủ trình diễn điện ảnh, đi kèm thanh điều hướng dẫn thẳng vào các trang chức năng riêng (Workspace, Dashboard, Chi tiết, Cài đặt...) dùng chung hệ thị giác để thao tác nhanh và đủ 100% tính năng.
- **B. Trang chủ + Full-screen Overlay (Cho công cụ AI / 1–2 tính năng gọn):** Hero luôn thoáng sạch; bấm nút nổi ở đáy màn hình sẽ bung lớp kính mờ kín 100% màn hình để dùng tính năng thật, giữ nguyên vật thể 3D chạy phía sau.
- **C. Trạm tương tác ngay Section 2 + Trang con mở rộng:** Cuộn 1 nhịp xuống là vào thẳng khu vực tương tác chính, kèm các trang phụ cho phần nâng cao (Lịch sử, Quản lý, Tài liệu...).
- **D. Showcase thuần (Không có nghiệp vụ phức tạp):** Chỉ tập trung kể chuyện và các nút chuyển hướng từ tính (Live Demo, GitHub, Tải xuống).

## Vòng 5: Chốt bản đồ nội dung toàn dự án & Ngôn ngữ
1. Ngôn ngữ hiển thị: Tiếng Việt, Tiếng Anh, hay Song ngữ?
2. Chốt nhanh 2 phần:
   - **3–4 chương kể chuyện trên Trang chủ** (chọn từ danh sách hoặc thêm ý riêng):
     - **So sánh Trước / Sau** (Clip-path quét ngang hoặc phóng to toàn màn hình).
     - **3 tình huống thực tế** (Sticky Stacking Cards xếp chồng có chiều sâu).
     - **Giải phẫu cách hệ thống hoạt động** (Pin màn hình + cuộn đến đâu giải thích từng bước đến đó).
     - **Kho mẫu thử 1 chạm** (Bấm vào mẫu là chạy thử ngay hoặc mở thẳng vào Workspace).
     - **Thông số hiệu năng & Kiến trúc lõi** (Số lớn chạy đếm + lưới tối giản).
   - **Danh sách các trang con / màn hình chức năng** (nếu chọn kiến trúc đa trang ở Vòng 4): xác nhận danh sách route cụ thể để đưa vào Site Map trong `DESIGN_SPEC.md`.