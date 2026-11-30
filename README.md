# Motion UI — `motionsites-architect` Skill

Repository chứa agent skill **`motionsites-architect`**, giúp AI coding agent đóng vai **Creative Director kiêm Motion Engineer**, dẫn dắt bạn từng bước (kể cả khi chưa có ý tưởng thiết kế) để xây dựng landing page / showcase chuẩn **MotionSites.ai / Awwwards** (WebGL, GSAP ScrollTrigger, Lenis, Video-to-Canvas Scrubbing).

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
  Sử dụng skill motionsites-architect để lên ý tưởng và thiết kế giao diện showcase cho dự án này.
  ```
- **Claude Code:**
  ```text
  /motionsites-architect lên ý tưởng và thiết kế giao diện landing page cho dự án này.
  ```
- **OpenAI Codex CLI:**
  ```text
  $motionsites-architect lên ý tưởng và thiết kế giao diện landing page cho dự án này.
  ```

---

### Bộ Prompt mẫu theo từng tình huống

#### Tình huống 1: Dự án đã có sẵn source code / backend / API
*(Agent sẽ tự đọc codebase/README trước rồi mới phỏng vấn các phần còn thiếu)*

- **Antigravity:**
  > `Dùng skill motionsites-architect, hãy đọc toàn bộ codebase hiện tại trước rồi dẫn dắt tôi thiết kế một landing page giới thiệu & demo trực tiếp sản phẩm.`
- **Claude Code:**
  > `/motionsites-architect hãy đọc codebase hiện tại trước rồi bắt đầu quy trình phỏng vấn thiết kế giao diện showcase cho dự án này.`
- **Codex CLI:**
  > `$motionsites-architect đọc codebase hiện tại trước rồi dẫn dắt tôi thiết kế giao diện showcase cho dự án này.`

#### Tình huống 2: Dự án mới hoàn toàn (chưa có code, chưa có ý tưởng)
- **Antigravity:**
  > `Dùng skill motionsites-architect để phỏng vấn và lên bản thiết kế landing page chuyển động cao cấp cho [mô tả ngắn sản phẩm của bạn, VD: công cụ AI tóm tắt video họp].`
- **Claude Code:**
  > `/motionsites-architect tôi muốn làm website giới thiệu cho [mô tả ngắn sản phẩm] nhưng chưa có ý tưởng thiết kế. Hãy bắt đầu quy trình phỏng vấn.`
- **Codex CLI:**
  > `$motionsites-architect tôi muốn làm website giới thiệu cho [mô tả ngắn sản phẩm] nhưng chưa có ý tưởng thiết kế. Hãy bắt đầu quy trình phỏng vấn.`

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
   Agent chỉ hỏi **1 vòng mỗi lượt** (tối đa 2 câu ngắn, có sẵn lựa chọn **A / B / C / D** + gợi ý `[Khuyên dùng cho dự án của bạn]`):
   - Vòng 1: Đối tượng người xem & Hành động quan trọng nhất trên web.
   - Vòng 2: Chọn chất thị giác (Visual Archetype):
     - **A. Dark Forensic / Obsidian** (`#050507`, accent `#00E599` / `#FF2A55`) — hợp AI, bảo mật, âm thanh, dữ liệu.
     - **B. Editorial Minimal** (`#F5F4F0`, chữ cực đại, khoảng trống rộng) — hợp portfolio, thương hiệu.
     - **C. Kinetic Brutalist / Dev-First** (`#0A0A0A`, lưới `1px`, font Mono) — hợp DevTool, CLI, Open-source.
     - **D. Chrome & Glass 3D** (`#03040A`, vật thể kim loại/thủy tinh 3D) — hợp 3D, Media AI, Hardware, Game.
   - Vòng 3: Tâm điểm Hero (Three.js + GLSL Shader, Video 3D tua theo cuộn qua Canvas, hoặc `clip-path` sản phẩm thật).
   - Vòng 4: Cách đặt tính năng lõi (Full-screen Overlay giữ Hero thoáng, Trạm tương tác Section 2, hoặc CTA từ tính).
   - Vòng 5: Ngôn ngữ hiển thị & 3–4 chương kể chuyện khi cuộn.

2. **Giai đoạn 2 — Xuất `DESIGN_SPEC.md` & Chờ xác nhận:**
   Agent tổng hợp toàn bộ vào `DESIGN_SPEC.md` ở thư mục gốc và dừng lại. Khi bạn kiểm tra thấy ổn, hãy gõ đúng từ khóa:
   ```text
   Duyệt
   ```

3. **Giai đoạn 3 — Build tách 3 lớp (Strict 3-Pass Build):**
   Chỉ sau khi bạn gõ `Duyệt`, agent mới code theo 3 Pass (báo cáo ngắn sau mỗi Pass):
   - **Pass 1:** Khung tĩnh, typography lớn (`clamp`), 4 góc editorial và Overlay tính năng thật (chưa có GSAP/ScrollTrigger).
   - **Pass 2:** Vật thể tâm điểm Hero (Three.js GLSL Shader hoặc Canvas WebP Frame Scrubbing).
   - **Pass 3:** Preloader kéo rèm, Lenis đồng bộ `gsap.ticker`, Masked Line Reveal, Clip-path Cinema Expand, Sticky Stacking Cards, tắt `pin` dưới `768px` và hỗ trợ `prefers-reduced-motion`.

4. **Giai đoạn 4 — Tự kiểm duyệt (Self-Audit):**
   Agent tự đối chiếu checklist trong `references/anti-patterns.md` (không kẹt `opacity: 0`, có `ScrollTrigger.refresh()` sau khi font/media tải xong, không rò rỉ bộ nhớ WebGL, và kiểm tra cuộn 0% / 50% / 100% nếu có trình duyệt kiểm thử như Playwright).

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
