# Motion UI — `motionsites-architect` Skill

Skill hướng dẫn AI coding agent đóng vai **Creative Director kiêm Motion Engineer**, dẫn dắt người dùng (kể cả khi chưa có ý tưởng thiết kế) từng bước xây dựng landing page / website trình diễn có chuyển động điện ảnh chuẩn **MotionSites.ai / Awwwards** (WebGL, GSAP ScrollTrigger, Lenis, Video-to-Canvas Scrubbing).

---

## Cấu trúc thư mục

```text
.agent/
└── skills/
    └── motionsites-architect/
        ├── SKILL.md                         # Quy trình 4 giai đoạn & luật vận hành chính
        └── references/
            ├── discovery-interview.md       # Kịch bản phỏng vấn 5 vòng (A/B/C/D)
            ├── visual-archetypes.md         # 4 khuôn mẫu thị giác, bảng màu & font tiếng Việt
            ├── motion-rules.md              # Tech stack, easing & 5 kỹ thuật chuyển động lõi
            └── anti-patterns.md             # Checklist lỗi cần né trước khi bàn giao
```

---

## Cách cài đặt & sử dụng

### Cách 1: Dùng trực tiếp cho một dự án (Khuyên dùng)

Copy thư mục `.agent/skills/motionsites-architect` vào thư mục gốc dự án của bạn (giữ nguyên đường dẫn `.agent/skills/motionsites-architect`):

```bash
# Clone repo về máy
git clone https://github.com/saketai72-oss/motion-ui.git

# Copy skill vào thư mục dự án của bạn
cp -r motion-ui/.agent/skills/motionsites-architect /duong-dan-toi-du-an/.agent/skills/
```

Trên Windows PowerShell:

```powershell
git clone https://github.com/saketai72-oss/motion-ui.git
New-Item -ItemType Directory -Force -Path "C:\duong-dan-du-an\.agent\skills"
Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "C:\duong-dan-du-an\.agent\skills\"
```

### Cách 2: Clone làm thư mục khởi tạo dự án mới

Nếu bạn muốn bắt đầu một dự án trắng từ đầu cùng skill này:

```bash
git clone https://github.com/saketai72-oss/motion-ui.git my-motion-site
cd my-motion-site
```

Sau đó mở thư mục `my-motion-site` trong **Antigravity** (hoặc công cụ/agent hỗ trợ chuẩn `.agent/skills/<tên-skill>/SKILL.md`).

---

## Gọi skill như thế nào?

Khi mở dự án bằng AI agent, bạn chỉ cần nhắn yêu cầu thiết kế landing page / showcase / giao diện chuyển động cao cấp. Ví dụ:

- *"Hãy dùng skill `motionsites-architect` để thiết kế cho tôi một landing page giới thiệu dự án AI này."*
- *"Tôi muốn làm một trang showcase có hiệu ứng chuyển động mượt như MotionSites cho app trong thư mục hiện tại, nhưng chưa có ý tưởng thiết kế."*
- *"Thiết kế lại giao diện giới thiệu sản phẩm cho codebase này với 3D / GSAP ScrollTrigger."*

> **Mẹo:** Nếu dự án đã có sẵn code hoặc `README.md`, agent sẽ tự đọc codebase trước khi hỏi để không hỏi lại những thông tin đã có.

---

## Chuyện gì sẽ diễn ra? (Quy trình 4 giai đoạn)

Skill ép agent **không được code vội** mà phải đi đúng 4 bước:

### 1. Phỏng vấn định hình ý tưởng (5 vòng)
Agent chỉ hỏi **mỗi lượt 1 vòng** (tối đa 2 câu ngắn) kèm sẵn các phương án **A / B / C / D** và nhãn **[Khuyên dùng cho dự án của bạn]**. Nếu bạn chưa biết chọn gì, chỉ cần nhắn `"tùy bạn"` hoặc `"chọn giúp tôi"`, agent sẽ tự chốt phương án hợp lý nhất và đi tiếp:
1. **Bản chất dự án & Hành động chính** muốn người xem thực hiện.
2. **Chất thị giác (Visual Archetype):**
   - **A. Dark Forensic / Obsidian:** Nền đen `#050507`, màu tín hiệu gắt (`#00E599`, `#FF2A55`), hợp AI/bảo mật/dữ liệu.
   - **B. Editorial Minimal:** Nền sáng `#F5F4F0`, chữ cực đại, khoảng trống rộng kiểu tạp chí.
   - **C. Kinetic Brutalist / Dev-First:** Tương phản đen-trắng, lưới `1px`, font Mono, hợp DevTool/CLI/Open-source.
   - **D. Chrome & Glass 3D:** Ánh sáng khúc xạ kim loại/thủy tinh trên nền tối, hợp 3D/Media/Hardware.
3. **Tâm điểm Hero (Hero Centerpiece):** Three.js + GLSL Shader thuần code, Video 3D tua theo thanh cuộn (tách `.webp` vẽ lên Canvas), hoặc `clip-path` mở rộng giao diện sản phẩm thật.
4. **Cách đặt tính năng lõi:** Giấu trong Full-screen Overlay (giữ Hero thoáng sạch), đặt ở Section 2, hoặc CTA từ tính.
5. **Kịch bản cuộn (3–4 chương) & Ngôn ngữ hiển thị** (Tiếng Việt / Tiếng Anh / Song ngữ).

### 2. Xuất bản `DESIGN_SPEC.md`
Sau 5 vòng, agent tạo file `DESIGN_SPEC.md` ở thư mục gốc gồm: Concept & H1, bảng màu HEX & font chữ, mô tả tâm điểm Hero (hoặc prompt tạo Video AI + lệnh FFmpeg), bản đồ 4–5 section kèm thông số chuyển động, cơ chế tính năng lõi và các anti-pattern cần tránh.

Agent sẽ dừng lại chờ bạn xác nhận. Khi hài lòng, bạn chỉ cần gõ:
```text
Duyệt
```

### 3. Xây dựng tách 3 lớp (Strict 3-Pass Build)
Sau khi bạn gõ `Duyệt`, agent triển khai theo đúng 3 lượt và báo cáo sau mỗi lượt:
- **Pass 1 — Khung tĩnh & Chức năng lõi:** Dựng layout, typography tỷ lệ lớn (`clamp`), nhãn editorial 4 góc và Overlay tính năng thật (chưa viết GSAP/ScrollTrigger).
- **Pass 2 — Vật thể tâm điểm Hero:** Dựng Three.js GLSL Shader tương tác hoặc tích hợp Canvas Frame Scrubbing.
- **Pass 3 — Biên đạo chuyển động:** Preloader kéo rèm, Lenis đồng bộ `gsap.ticker`, Masked Line Reveal, Clip-path Cinema Expand, Sticky Stacking Cards, xử lý mobile (`< 768px` tắt `pin`) và `prefers-reduced-motion`.

### 4. Tự kiểm duyệt (Self-Audit)
Trước khi bàn giao, agent tự rà checklist trong `references/anti-patterns.md`:
- Không có phần tử bị kẹt ở `opacity: 0`.
- Đã tắt `pin` của ScrollTrigger trên màn hình nhỏ hơn `768px`.
- Có `ScrollTrigger.refresh()` sau khi font và media tải xong.
- Nếu môi trường có trình duyệt kiểm thử (như Playwright), agent tự mở trang cuộn qua mốc `0%`, `50%`, `100%` và kiểm tra lỗi console.

---

## Tech Stack mặc định của skill

- **Framework:** Next.js hoặc Vite + React + TypeScript + Tailwind CSS
- **Smooth Scroll:** `lenis` đồng bộ trực tiếp với `gsap.ticker`
- **Scroll Timeline:** `gsap` + `@gsap/react` (`useGSAP` có `scope` cleanup)
- **UI Micro-interaction:** `motion/react` (cho Overlay, nút từ tính, `AnimatePresence`, spring)
- **3D (tùy chọn):** `three` hoặc `@react-three/fiber` (giới hạn `dpr <= 2`)
- **Font hỗ trợ tiếng Việt chuẩn:** `Be Vietnam Pro`, `Bricolage Grotesque`, `Plus Jakarta Sans`, `Big Shoulders Display`, `Inter`, `JetBrains Mono`, `IBM Plex Mono`
- **Video Scrubbing (tùy chọn):** `ffmpeg` tách video thành chuỗi ảnh `.webp` vẽ lên `<canvas>`:
  ```bash
  ffmpeg -i hero.mp4 -vf "fps=24,scale=1920:-1" -c:v libwebp -quality 80 public/frames/frame_%03d.webp
  ```
