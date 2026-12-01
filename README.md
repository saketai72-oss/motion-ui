# Motion UI — `motionsites-architect` Skill

Repository chứa agent skill **`motionsites-architect`**, giúp AI coding agent đóng vai **Creative Director kiêm Motion Engineer**, dẫn dắt bạn từng bước (kể cả khi chưa có ý tưởng thiết kế) để xây dựng giao diện chuyển động điện ảnh chuẩn **MotionSites.ai / Awwwards** (WebGL, GSAP ScrollTrigger, Lenis, Video-to-Canvas Scrubbing) cho **toàn bộ dự án** — từ trang chủ showcase đến mọi trang chức năng con, đảm bảo **giữ trọn vẹn 100% tính năng cốt lõi**.

> **Lưu ý quan trọng:** Tên repo là `motion-ui`, nhưng tên skill bên trong là **`motionsites-architect`** (khai báo trong `.agent/skills/motionsites-architect/SKILL.md`). Khi gọi skill trong prompt, hãy dùng đúng tên **`motionsites-architect`**.

---

## 1. Cài đặt cho từng Coding Agent

Trước tiên, clone repo này về máy:

```bash
git clone https://github.com/saketai72-oss/motion-ui.git
```

Sau đó cài thư mục `motion-ui/.agent/skills/motionsites-architect` vào đúng đường dẫn mà agent của bạn đọc:

| Coding Agent | Cài cho 1 dự án (Project-level) | Cài dùng chung mọi dự án (Global) | Cách gọi trực tiếp |
|---|---|---|---|
| **Antigravity** | `.agent/skills/motionsites-architect/` *(hoặc `.agents/skills/`)* | `~/.gemini/config/skills/motionsites-architect/` | Nhắc `motionsites-architect` |
| **Claude Code** | `.claude/skills/motionsites-architect/` | `~/.claude/skills/motionsites-architect/` | `/motionsites-architect` |
| **OpenAI Codex CLI** | `.agents/skills/motionsites-architect/` | `~/.codex/skills/motionsites-architect/` *(hoặc `~/.agents/skills/`)* | `$motionsites-architect` |

> **Tuyệt đối không** copy nguyên thư mục `motion-ui/` vào gốc dự án rồi bỏ mặc cấu trúc lồng nhau. Bên trong thư mục skill của từng agent bắt buộc phải có trực tiếp `motionsites-architect/SKILL.md`.

---

### A. Antigravity

- **Dùng cho 1 dự án (khuyên dùng khi chia sẻ qua Git):**
  ```bash
  # macOS / Linux
  mkdir -p /duong-dan-du-an/.agent/skills
  cp -r motion-ui/.agent/skills/motionsites-architect /duong-dan-du-an/.agent/skills/
  ```
  ```powershell
  # Windows PowerShell
  New-Item -ItemType Directory -Force -Path "C:\duong-dan-du-an\.agent\skills"
  Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "C:\duong-dan-du-an\.agent\skills\"
  ```
- **Dùng cho mọi dự án trên máy (Global):**
  ```bash
  # macOS / Linux
  mkdir -p ~/.gemini/config/skills
  cp -r motion-ui/.agent/skills/motionsites-architect ~/.gemini/config/skills/
  ```
  ```powershell
  # Windows PowerShell
  New-Item -ItemType Directory -Force -Path "$HOME\.gemini\config\skills"
  Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "$HOME\.gemini\config\skills\"
  ```

---

### B. Claude Code

- **Dùng cho 1 dự án:**
  ```bash
  # macOS / Linux
  mkdir -p /duong-dan-du-an/.claude/skills
  cp -r motion-ui/.agent/skills/motionsites-architect /duong-dan-du-an/.claude/skills/
  ```
  ```powershell
  # Windows PowerShell
  New-Item -ItemType Directory -Force -Path "C:\duong-dan-du-an\.claude\skills"
  Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "C:\duong-dan-du-an\.claude\skills\"
  ```
- **Dùng cho mọi dự án trên máy (Personal / Global):**
  ```bash
  # macOS / Linux
  mkdir -p ~/.claude/skills
  cp -r motion-ui/.agent/skills/motionsites-architect ~/.claude/skills/
  ```
  ```powershell
  # Windows PowerShell
  New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
  Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "$HOME\.claude\skills\"
  ```

---

### C. OpenAI Codex CLI

- **Dùng cho 1 dự án:**
  ```bash
  # macOS / Linux
  mkdir -p /duong-dan-du-an/.agents/skills
  cp -r motion-ui/.agent/skills/motionsites-architect /duong-dan-du-an/.agents/skills/
  ```
  ```powershell
  # Windows PowerShell
  New-Item -ItemType Directory -Force -Path "C:\duong-dan-du-an\.agents\skills"
  Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "C:\duong-dan-du-an\.agents\skills\"
  ```
- **Dùng cho mọi dự án trên máy (Global):**
  ```bash
  # macOS / Linux
  mkdir -p ~/.codex/skills
  cp -r motion-ui/.agent/skills/motionsites-architect ~/.codex/skills/
  ```
  ```powershell
  # Windows PowerShell
  New-Item -ItemType Directory -Force -Path "$HOME\.codex\skills"
  Copy-Item -Recurse "motion-ui\.agent\skills\motionsites-architect" "$HOME\.codex\skills\"
  ```

---

## 2. Hướng dẫn Prompt chuẩn

### Cú pháp gọi đúng theo từng Agent

- **Antigravity:**
  ```text
  Sử dụng skill motionsites-architect để lên ý tưởng và thiết kế giao diện cho toàn bộ dự án này, giữ đầy đủ các tính năng cốt lõi.
  ```
- **Claude Code:**
  ```text
  /motionsites-architect lên ý tưởng và thiết kế giao diện cho toàn bộ dự án này, đảm bảo đủ tính năng cốt lõi.
  ```
- **OpenAI Codex CLI:**
  ```text
  $motionsites-architect lên ý tưởng và thiết kế giao diện cho toàn bộ dự án này, đảm bảo đủ tính năng cốt lõi.
  ```

---

### Bộ Prompt mẫu theo từng tình huống

#### Tình huống 1: Dự án đã có sẵn source code / backend / API / nhiều trang
*(Agent sẽ tự đọc toàn bộ routes, API, codebase/README trước để lập danh sách tính năng cốt lõi, không bỏ sót chức năng nào)*

- **Antigravity:**
  > `Dùng skill motionsites-architect, hãy đọc toàn bộ codebase hiện tại, kiểm kê đầy đủ tính năng cốt lõi rồi dẫn dắt tôi thiết kế lại giao diện cho toàn bộ dự án.`
- **Claude Code:**
  > `/motionsites-architect hãy đọc codebase hiện tại, liệt kê đầy đủ tính năng cốt lõi rồi bắt đầu quy trình phỏng vấn thiết kế giao diện cho toàn bộ dự án này.`
- **Codex CLI:**
  > `$motionsites-architect đọc codebase hiện tại, kiểm kê đầy đủ tính năng cốt lõi rồi dẫn dắt tôi thiết kế giao diện cho toàn bộ dự án này.`

#### Tình huống 2: Dự án mới hoàn toàn (chưa có code, chưa có ý tưởng)
- **Antigravity:**
  > `Dùng skill motionsites-architect để phỏng vấn và thiết kế trọn bộ web app (trang chủ chuyển động cao cấp + đầy đủ các trang tính năng) cho [mô tả ngắn sản phẩm của bạn, VD: nền tảng AI tóm tắt video họp gồm upload, lịch sử, tìm kiếm và xuất báo cáo].`
- **Claude Code:**
  > `/motionsites-architect tôi muốn xây dựng web app cho [mô tả ngắn sản phẩm + các tính năng chính] nhưng chưa có ý tưởng thiết kế. Hãy bắt đầu quy trình phỏng vấn.`
- **Codex CLI:**
  > `$motionsites-architect tôi muốn xây dựng web app cho [mô tả ngắn sản phẩm + các tính năng chính] nhưng chưa có ý tưởng thiết kế. Hãy bắt đầu quy trình phỏng vấn.`

#### Tình huống 3: Muốn làm nhanh, để agent tự đề xuất phương án tối ưu
Khi agent hỏi từng vòng (1–5), bạn chỉ cần trả lời:
```text
Chọn phương án bạn khuyên dùng
```
hoặc
```text
Tùy bạn
```
Agent sẽ tự chốt phương án hợp nhất với dự án, giải thích ngắn 1 câu lý do và chuyển sang vòng tiếp theo.

---

### Tránh viết Prompt sai

| Prompt dễ gặp lỗi | Lý do chưa chuẩn | Prompt đúng nên dùng |
|---|---|---|
| *"Sử dụng skill motion-ui..."* | `motion-ui` là tên repo, không phải tên skill (`motionsites-architect`) | *"Sử dụng skill `motionsites-architect`..."* |
| *"Dùng skill này code ngay cho tôi trang web giống MotionSites"* | Skill cấm agent code trước khi có `DESIGN_SPEC.md` được duyệt | *"Dùng skill `motionsites-architect` để phỏng vấn thiết kế và lập `DESIGN_SPEC.md` cho dự án."* |
| Copy cả folder `motion-ui` vào gốc dự án rồi không di chuyển `SKILL.md` | Agent chỉ quét `.agent/skills/`, `.claude/skills/`, `.agents/skills/` | Đặt đúng vào `<root>/.<agent-dir>/skills/motionsites-architect/SKILL.md` |

---

## 3. Quy trình làm việc của Agent (Bạn cần làm gì?)

Skill ép agent chạy đúng **4 giai đoạn** như một Creative Director thật thụ:

1. **Giai đoạn 1 — Phỏng vấn 5 vòng:**
   Agent tự đọc codebase trước (nếu có) để kiểm kê toàn bộ trang/tính năng cốt lõi, sau đó hỏi **1 vòng mỗi lượt** (tối đa 2 câu ngắn, có sẵn lựa chọn **A / B / C / D** + gợi ý `[Khuyên dùng cho dự án của bạn]`):
   - Vòng 1: Xác nhận phạm vi dự án, danh sách **tính năng cốt lõi bắt buộc**, đối tượng người xem & hành động chính.
   - Vòng 2: Chọn chất thị giác (Visual Archetype) áp dụng xuyên suốt cả trang chủ lẫn mọi trang chức năng con:
     - **A. Dark Forensic / Obsidian** (`#050507`, accent `#00E599` / `#FF2A55`) — hợp AI, bảo mật, âm thanh, dữ liệu.
     - **B. Editorial Minimal** (`#F5F4F0`, chữ cực đại, khoảng trống rộng) — hợp portfolio, thương hiệu.
     - **C. Kinetic Brutalist / Dev-First** (`#0A0A0A`, lưới `1px`, font Mono) — hợp DevTool, CLI, Open-source.
     - **D. Chrome & Glass 3D** (`#03040A`, vật thể kim loại/thủy tinh 3D) — hợp 3D, Media AI, Hardware, Game.
   - Vòng 3: Tâm điểm Hero trang chủ (Three.js + GLSL Shader, Video 3D tua theo cuộn qua Canvas, hoặc `clip-path` sản phẩm thật).
   - Vòng 4: Kiến trúc toàn dự án & tổ chức tính năng cốt lõi (Đa trang lai Landing + App Workspace, Full-screen Overlay, Trạm tương tác + trang con, hoặc Showcase thuần).
   - Vòng 5: Ngôn ngữ hiển thị, 3–4 chương kể chuyện trang chủ & danh sách các trang chức năng con.

2. **Giai đoạn 2 — Xuất `DESIGN_SPEC.md` & Chờ xác nhận:**
   Agent tổng hợp toàn bộ vào `DESIGN_SPEC.md` ở thư mục gốc — bao gồm **Site Map & Feature Matrix ánh xạ 100% tính năng cốt lõi** và quy tắc cân bằng giữa trang chủ điện ảnh với trang tác vụ (Workspace/Dashboard/Form) — rồi dừng lại. Khi kiểm tra thấy đủ, bạn gõ đúng từ khóa:
   ```text
   Duyệt
   ```

3. **Giai đoạn 3 — Build tách 3 lớp (Strict 3-Pass Build):**
   Chỉ sau khi bạn gõ `Duyệt`, agent mới code theo 3 Pass (báo cáo ngắn sau mỗi Pass):
   - **Pass 1:** Khung điều hướng/routing toàn dự án, layout tĩnh đồng bộ mọi trang và **đầy đủ 100% tính năng cốt lõi** (nối API/logic thật, chưa có GSAP/ScrollTrigger).
   - **Pass 2:** Vật thể tâm điểm Hero (Three.js GLSL Shader hoặc Canvas WebP Frame Scrubbing, `dispose()` sạch khi đổi trang).
   - **Pass 3:** Preloader kéo rèm (chỉ chạy 1 lần mỗi phiên), Lenis đồng bộ `gsap.ticker`, Masked Line Reveal, Clip-path Cinema Expand, Sticky Stacking Cards, chuyển trang & micro-interaction gọn nhẹ cho các trang con, tắt `pin` dưới `768px` và hỗ trợ `prefers-reduced-motion`.

4. **Giai đoạn 4 — Tự kiểm duyệt (Self-Audit):**
   Agent tự đối chiếu checklist trong `references/anti-patterns.md` (xác nhận **Feature Parity 100%** không bỏ sót tính năng hay trang con, không kẹt `opacity: 0`, không lặp Preloader khi đổi trang, cleanup sạch Lenis/ScrollTrigger/WebGL, và kiểm thử luồng trang chủ + các trang chức năng chính nếu có trình duyệt như Playwright).

---

## 4. Tech Stack & Tài nguyên bên trong skill

- **Stack mặc định:** Next.js hoặc Vite + React + TypeScript + Tailwind CSS, `lenis`, `gsap` + `@gsap/react` (`useGSAP`), `motion/react`, `three` / `@react-three/fiber` (`dpr <= 2`).
- **Font hỗ trợ tiếng Việt chuẩn:** `Be Vietnam Pro`, `Bricolage Grotesque`, `Plus Jakarta Sans`, `Big Shoulders Display`, `Inter`, `JetBrains Mono`, `IBM Plex Mono`.
- **Video-to-Canvas Scrubbing (nếu chọn Hero Video):**
  ```bash
  ffmpeg -i hero.mp4 -vf "fps=24,scale=1920:-1" -c:v libwebp -quality 80 public/frames/frame_%03d.webp
  ```

### Cấu trúc thư mục repo

```text
.
├── README.md
└── .agent/
    └── skills/
        └── motionsites-architect/
            ├── SKILL.md                         # Quy trình 4 giai đoạn & luật tối thượng
            └── references/
                ├── discovery-interview.md       # Kịch bản phỏng vấn 5 vòng (A/B/C/D)
                ├── visual-archetypes.md         # Bảng màu, tỷ lệ chữ & font tiếng Việt
                ├── motion-rules.md              # Tech stack, easing & 5 kỹ thuật chuyển động
                └── anti-patterns.md             # Checklist lỗi cần tránh trước khi bàn giao
```
