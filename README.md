<div align="center">

<img src="docs/assets/readme/hero-banner.png" alt="ErisTutor — Desktop Digital Companion & Adaptive Socratic Tutor featuring Eris Live2D" width="100%" />

<br />

<p>
  <a href="https://github.com/akira-yami/ErisTutor/releases"><img src="https://img.shields.io/badge/Milestone-v0.1.0--hackathon-f472b6?style=for-the-badge" alt="Milestone" /></a>
  <a href=".github/workflows/ci.yml"><img src="https://img.shields.io/badge/Tests-321%2F321_Passed-10b981?style=for-the-badge&logo=pytest&logoColor=white" alt="Tests" /></a>
  <img src="https://img.shields.io/badge/Lint-Ruff_Clean-22c55e?style=for-the-badge&logo=ruff&logoColor=white" alt="Ruff Lint" />
  <img src="https://img.shields.io/badge/Godot-4.7_%C2%B7_.NET_8-478cbf?style=for-the-badge&logo=godotengine&logoColor=white" alt="Godot" />
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776ab?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Platform-Windows_10%2F11_x64-0078d6?style=for-the-badge&logo=windows&logoColor=white" alt="Platform" />
</p>

<p>
  <strong>Sinh thể số đồng hành Live2D 60 FPS &amp; Gia sư Socrates thích ứng trên desktop Windows.</strong><br />
  Không phải chatbot wrapper — Eris kết hợp thân thể Live2D tương tác, bản ngã nhận thức INFJ 5w4, lõi ký ức 6 tầng và kho bằng chứng học tập SQLite xác định.
</p>

<p>
  <a href="#-giao-diện--trình-diễn-thực-tế">Giao diện</a> ·
  <a href="#-tổng-quan--triết-lý">Triết lý</a> ·
  <a href="#-kiến-trúc-hệ-thống">Kiến trúc</a> ·
  <a href="#-khởi-chạy-nhanh">Cài đặt &amp; Chạy</a> ·
  <a href="#-tài-liệu-chuyên-sâu">Tài liệu</a> ·
  <a href="#-lộ-trình--trạng-thái-bằng-chứng">Lộ trình</a>
</p>

</div>

---

## ✨ Giao Diện & Trình Diễn Thực Tế

### 1. Thân Thể Live2D `infj.moc3` (60 FPS Transparent Desktop Overlay)

Render trực tiếp từ model Live2D thật trong [`src/assets/live2d/infj/infj.model3.json`](src/assets/live2d/infj/infj.model3.json) — hỗ trợ **23 biểu cảm**, **11 chuyển động**, nhìn theo con trỏ chuột, hit-test xuyên thấu `< 10 ms`, bù neo đầu khi zoom và đồng bộ khẩu hình theo âm thanh.

<p align="center">
  <img src="docs/assets/readme/eris-live2d-expressions.png" alt="Eris Live2D Expressions — calm, curious, blush_affection, wink_correct" width="100%" />
</p>

---

### 2. Eris Live2D Đồng Hành Trên Giao Diện Web (`avatar-room` Mode)

Khi bật tùy chọn **“Chừa chỗ cho Live2D”** (`body.avatar-room`), Eris hiện diện trực tiếp ngay cạnh **RichChat Studio** (sáng/tối, **Độc thoại nội tâm**, **MathJax**, **Prism**) và **Learning Canvas** (đồ thị khái niệm & bài học).

<p align="center">
  <img src="docs/assets/readme/eris-with-richchat.png" alt="Eris Live2D standing alongside RichChat Studio Light Rose with FSRS MathJax formula and mastery table" width="100%" />
</p>
<p align="center"><sub><b>Eris Live2D × RichChat Studio (Light Rose)</b> · Công thức FSRS v6.3.2 (MathJax), bảng bằng chứng học tập &amp; vùng <code>avatar-room</code> thực tế</sub></p>

<table>
  <tr>
    <td width="50%">
      <img src="docs/assets/readme/eris-with-richchat-dark.png" alt="Eris Live2D wink_correct alongside RichChat Studio Dark Mode with Java code" width="100%" />
      <p align="center"><sub><b>Dark Mode × Inner Monologue &amp; Java</b> · Biểu cảm <code>wink_correct</code> + Prism syntax highlighting</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/readme/eris-with-canvas.png" alt="Eris Live2D alongside Learning Canvas Concept DAG" width="100%" />
      <p align="center"><sub><b>Eris Live2D × Learning Canvas</b> · Đồ thị khái niệm phân tầng &amp; nhánh khám phá Java DI</sub></p>
    </td>
  </tr>
</table>

---

### 3. Toàn Cảnh Các Màn Hình (Web Studio · Companion · Learner Portrait)

<table>
  <tr>
    <td width="50%">
      <img src="docs/assets/readme/richchat-studio.png" alt="RichChat Studio Light Theme with MathJax FSRS formula and mastery table" width="100%" />
      <p align="center"><sub><b>RichChat Studio — Light Rose</b> · Công thức FSRS (MathJax) &amp; thanh Hoạt động</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/readme/richchat-dark.png" alt="RichChat Studio Dark Theme" width="100%" />
      <p align="center"><sub><b>RichChat Studio — Dark Mode</b> · Tự động đồng bộ sáng/tối theo hệ thống</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/readme/richchat-code.png" alt="RichChat Studio Socratic guidance with Prism Java syntax highlighting" width="100%" />
      <p align="center"><sub><b>Đối thoại Socrates &amp; Code Highlighting</b> · Inner Monologue + Prism Java</sub></p>
    </td>
    <td width="50%">
      <img src="docs/ui/screenshots/companion-wide.png" alt="Eris Desktop Companion Workspace" width="100%" />
      <p align="center"><sub><b>Companion Workspace</b> · Lịch sử theo ngày, mục tiêu học &amp; nhắc nhở</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="docs/assets/readme/learning-canvas.png" alt="Learning Canvas Concept DAG and Java DI Lesson Panel" width="100%" />
      <p align="center"><sub><b>Learning Canvas</b> · Đồ thị khái niệm phân tầng, nhánh khám phá &amp; bài học tách bạch khỏi mastery</sub></p>
    </td>
    <td width="50%">
      <img src="docs/assets/readme/learner-portrait.png" alt="Learner Portrait editorial overview" width="100%" />
      <p align="center"><sub><b>Learner Portrait</b> · Chân dung người học có trích dẫn nguồn, tách rõ điều chưa đủ bằng chứng</sub></p>
    </td>
  </tr>
</table>

> <sub><b>Minh bạch bằng chứng ảnh chụp:</b> Các ảnh Eris Live2D được render trực tiếp từ <code>infj.moc3</code> qua Cubism Core. Ảnh <code>companion-wide.png</code> là ảnh chụp Companion Workspace thực tế. Các ảnh RichChat Studio, Learning Canvas, Learner Portrait và cảnh ghép Eris × Web được chụp trực tiếp từ mã nguồn frontend thật trong <code>src/body/richchat/</code> (dùng vùng <code>body.avatar-room</code> thật) kèm dữ liệu mẫu đúng hợp đồng API (<code>api/state</code>, <code>api/canvas/state</code>, <code>api/portrait/state</code>).</sub>

---

## 💡 Tổng Quan & Triết Lý

**ErisTutor** không phải là một chatbot giải bài hộ thụ động hay lớp vỏ bọc LLM mỏng:

- **Sinh Thể Số Đồng Hành (INFJ 5w4 / Tritype 594):** Hiện diện nhẹ nhàng trên màn hình desktop (`ambient_copresence`), suy luận Thuyết Tâm Trí (Theory of Mind), chủ động phá vỡ im lặng đúng nhịp (two-beat cadence) và nói không với văn mẫu chăm sóc khách hàng sáo rỗng.
- **Gia Sư Socrates Thích Ứng:** Chống mớm đáp án. Dẫn dắt người học qua Vùng Phát Triển Gần Nhất (Vygotsky ZPD), giàn giáo nhận thức 4 cấp độ, đồ thị tiên quyết (Concept DAG) và lập lịch ôn tập bằng **FSRS v6.3.2** (chế độ `shadow` mặc định).
- **Nguồn Sự Thật Xác Định:** Điểm thành thạo (`mastery`), lịch sử làm bài (`attempts`) và bằng chứng học tập (`evidence`) do **SQLite `LearningStore`** giữ độc quyền. LLM và giao diện web chỉ đóng vai trò đề xuất hoặc read-model — tuyệt đối không tự ý ghi đè mastery.

---

## 🏛 Kiến Trúc Hệ Thống

### Tổng quan 4 phân hệ cốt lõi

```mermaid
graph TD
    subgraph BodyLayer ["1. Thân Thể & Giao Diện (Body & Visuals)"]
        Live2D["Live2D Cubism 5 Core (C++)<br/>60 FPS · Gaze Tracking · Hit-test &lt; 10 ms"]
        GodotBridge["Godot 4.7 (.NET 8 C#)<br/>Transparent Desktop Window · IPC / UDP Bridge"]
        RichStudio["RichChat Studio · Canvas · Portrait (Web)<br/>Rose Glassmorphism · MathJax · Prism"]
        VoiceSynth["Voice Synthesis<br/>ElevenLabs TTS + Edge TTS Fallback"]
    end

    subgraph MindLayer ["2. Tâm Trí & Nhận Thức (Python Runtime)"]
        System1["System 1: Reflex Engine<br/>Micro-actions · Expressions · Earcons"]
        System2["System 2: DeepSeek Deliberation<br/>JSON Action Planner · Theory of Mind"]
        Cortex["Cortex & Persona (INFJ 5w4)<br/>Ambient Copresence · Single Speech Authority"]
    end

    subgraph MemoryLayer ["3. Lõi Ký Ức 6 Tầng (Unified Memory Kernel)"]
        MemScorer["Unified MemoryScorer<br/>Tách bạch Relevance & Prior · Rào chặn nhiễu"]
        MemFading["Episode Fading Engine<br/>Bán rã 168h · Nén văn xuôi · Cold Archive"]
        MemConsol["Consolidation & Dreaming<br/>Living User Portrait · Mind Digests"]
    end

    subgraph TutorLayer ["4. Động Cơ Sư Phạm (Socratic Adaptive Engine)"]
        SocraticEng["Socratic Dialogue Engine<br/>Scaffolding · Anti-spoon-feeding"]
        ConceptDAG["Concept Dependency Graph<br/>Đồ thị tiên quyết · Lazy Branching"]
        FSRS["FSRS Scheduler v6.3.2<br/>Shadow / Active Review Queue"]
        LearningStore[("(SQLite LearningStore)<br/>Single Source of Truth")]
    end

    BodyLayer <--> MindLayer
    MindLayer <--> MemoryLayer
    MindLayer <--> TutorLayer
    TutorLayer --> LearningStore
```

### Luồng Kiến Trúc Hệ Con Memory (Ingest · 9 Stores · Recall Gates)

<p align="center">
  <img src="docs/diagram_macro_flow.png" alt="Sơ đồ toàn luồng kiến trúc hệ con Memory của ErisTutor" width="100%" />
</p>

<details>
<summary><b>Xem thêm sơ đồ chi tiết: Cổng Ghi (Commit Policy) & Bộ 3 Cổng Đọc (Recall Gates)</b></summary>
<br />
<p align="center">
  <img src="docs/diagram_ingest_flow.png" alt="Chi tiết chiều ghi: 3 tầng Commit Policy" width="100%" />
</p>
<p align="center">
  <img src="docs/diagram_recall_gates.png" alt="Chi tiết chiều đọc: Bộ 3 cổng của answer() và cổng Admission" width="100%" />
</p>
</details>

---

## 🔒 Các Bất Biến Quyền Sở Hữu (Ownership Invariants)

Mọi tính năng mới đều tuân thủ nghiêm ngặt ranh giới kiến trúc trong [D02 — Bản đồ kiến trúc](docs/ERISTUTOR_20261107_V02_D02_SYSTEM_KNOWLEDGE_ATLAS.md):

| Luồng nghiệp vụ | Chủ sở hữu duy nhất | Điều nghiêm cấm |
| :--- | :--- | :--- |
| **Quyền phát ngôn (Public Speech)** | `Root` / `ConversationDirector` | Tutor daemon hoặc UI panel không được cướp kênh phát ngôn trực tiếp. |
| **Bằng chứng & `mastery`** | `LearningService` + `SQLiteStore` | UI, C# hay LLM không được tự ghi đè điểm thành thạo. |
| **Tự làm vs Có gợi ý** | `AssessmentStore` | Bài `hinted` hoặc `revealed` không bao giờ tính như `independent`. |
| **Hồ sơ cá nhân & Năng lực** | `living_user` (tách riêng) | Không trộn sở thích cá nhân với tri thức kỹ thuật đã kiểm chứng. |
| **Truy hồi ký ức** | `Unified MemoryScorer` | Prior không được cứu ký ức không liên quan (`relevance < min_relevance` ⇒ `total = 0.0`). |

---

## 🌐 Công Nghệ Đa Tầng & Khế Ước Ngôn Ngữ

| Tầng | Công nghệ | Vai trò |
| :--- | :--- | :--- |
| **Character Rendering** | C++ / Live2D Cubism 5 Core (`live2d-py`, `glfw`, OpenGL) | Vẽ nhân vật 60 FPS, blink/breath tự động, eye-gaze, hit-test từng bộ phận. |
| **Desktop Shell & IPC** | Godot Engine 4.7 (.NET 8 / C#) | Cửa sổ trong suốt không viền (`1720×880`, `GL Compatibility`), cầu nối UDP/HTTP. |
| **Cognitive Brain** | Python 3.11+ (CI: 3.12), SQLite, FastAPI | Cortex INFJ 5w4, Unified Memory 6 tầng, Socratic Tutor, Model Router, `cloud_server.py`. |
| **Rich Web Studio** | HTML5 / CSS3 / ES6+, MathJax, Prism | RichChat Studio (Light/Dark), Learning Canvas, Learner Portrait. |
| **LLM & Voice** | `whale2api` / DeepSeek · ElevenLabs + Edge TTS | Suy luận nội tâm, ngân sách 64k prompt / 8k completion, giọng Việt/Nhật có fallback. |

- **Tiếng Việt** — Ngôn ngữ độc thoại nội tâm, suy luận System 2 và đối thoại sư phạm.
- **Tiếng Nhật** — Bản sắc giọng nói anime qua ElevenLabs / TTS chuyển đổi linh hoạt VI/JA.
- **Tiếng Anh** — Thuật ngữ kỹ thuật, schema API và tài liệu kiến trúc chuẩn hóa.

---

## 📁 Cấu Trúc Thư Mục

```text
ErisTutor/
├── src/
│   ├── body/                          # Godot C# (.NET 8) shell, UDP listener & Web UI
│   │   └── richchat/                  # RichChat Studio, Learning Canvas & Learner Portrait
│   ├── live2d_body/                   # Live2D renderer (OpenGL/GLFW), gaze, affect, lip-sync
│   ├── assets/live2d/infj/            # Model Live2D infj.moc3, 23 expressions, 11 motions
│   ├── runtime/                       # Cognitive runtime, Coordinator & Tutor
│   │   ├── learning_core/             # SQLite LearningStore (Evidence, Mastery, Attempts)
│   │   ├── learning_canvas/           # Canvas graph, packs (java-di.json), exercises
│   │   ├── tutor/                     # Socratic Tutor Executive & Adaptive Insights
│   │   └── conversation/              # Root Director, Prompt Contract, Context Assembler
│   ├── memory/                        # Lõi ký ức 6 tầng, Episode Fading, Living User Portrait
│   ├── cortex/                        # Bản ngã INFJ 5w4, Affect Dynamics, Theory of Mind
│   └── llm/                           # AI Gateway, Token Budget & Routing
├── docs/                              # Đặc tả v2.0, D01–D08, ARCH-*, diagrams & screenshots
│   └── assets/readme/                 # Hero banner, Live2D strip & UI screenshots cho README
├── tests/                             # 28 test modules (321 unit & integration tests)
├── tools/                             # Công cụ phụ trợ (whale2api, harvest, ...)
├── cloud_server.py                    # FastAPI server cho Eris Rich Chat Cloud Portal
├── Dockerfile                         # Đóng gói container cho cloud_server.py
├── run_eris.bat                       # Khởi chạy toàn bộ Desktop (Godot Body + Python Runtime)
├── run_runtime.bat                    # Khởi chạy riêng Python Cognitive Runtime (headless)
├── run_tests.py                       # Trình chạy kiểm thử tự động
├── CHANGELOG.md                       # Nhật ký phát hành (v0.1.0-hackathon & Unreleased)
└── pyproject.toml                     # Cấu hình package, Ruff & Pytest
```

---

## 🚀 Khởi Chạy Nhanh

### Yêu cầu môi trường
- **Hệ điều hành:** Windows 10 / 11 (64-bit) — bắt buộc cho desktop runtime (`msvcrt`, `tasklist`, `CREATE_NO_WINDOW`).
- **Python:** `>= 3.11` (khuyến nghị `3.12`).
- **Godot & .NET:** Godot 4.7 (.NET) + `.NET 8.0 SDK` (khi chạy kèm thân thể desktop Godot).

### 1. Cài đặt

```powershell
# Clone repository
git clone https://github.com/akira-yami/ErisTutor.git
cd ErisTutor

# Khởi tạo môi trường ảo Python
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Cài đặt dependencies runtime & dev
python -m pip install --upgrade pip
pip install -r requirements-dev.txt

# (Tùy chọn) Cài dependencies Live2D Body
.\install_live2d_body.bat
```

> File `.env` và `config/secrets.json` sẽ được tạo từ `.env.example` / `config/secrets.example.json` trong lần chạy đầu tiên để bạn điền API key tương ứng.

### 2. Khởi chạy ứng dụng

| Lệnh | Chức năng |
| :--- | :--- |
| `.\run_eris.bat` | Khởi chạy **Eris Desktop đầy đủ** (Godot Live2D Body + Python Cognitive Runtime). |
| `.\run_runtime.bat` | Khởi chạy riêng **Python Cognitive Runtime** (chế độ dòng lệnh / headless). |
| `uvicorn cloud_server:app --reload` | Chạy nhanh **Eris Rich Chat Cloud Portal** (FastAPI web demo). |

### 3. Kiểm tra chất lượng (CI Gate)

Mọi commit/PR trên `windows-latest` đều chạy cùng bộ kiểm tra này (xem [`.github/workflows/ci.yml`](.github/workflows/ci.yml)):

```powershell
$env:PYTHONUTF8 = "1"
$env:PYTHONPATH = "src"

python -m ruff check src tests
python run_tests.py
```

Kết quả đã kiểm chứng tại commit `f610f5a`:
```text
All checks passed!
321 passed in 17.34s
```

---

## 📚 Tài Liệu Chuyên Sâu

### Bộ tài liệu định hướng (D01 – D08)
| Mã | Tài liệu | Nội dung chính |
| :---: | :--- | :--- |
| **D01** | [Start Here](docs/ERISTUTOR_20261107_V02_D01_START_HERE.md) | Lộ trình đọc và tổng quan kho tài liệu. |
| **D02** | [System Knowledge Atlas](docs/ERISTUTOR_20261107_V02_D02_SYSTEM_KNOWLEDGE_ATLAS.md) | Phân tầng kiến trúc và bất biến quyền sở hữu. |
| **D03** | [Curriculum Graph](docs/ERISTUTOR_20261107_V02_D03_CURRICULUM_GRAPH.md) | Đồ thị tri thức và cấu trúc ontology. |
| **D04** | [Data & I/O](docs/ERISTUTOR_20261107_V02_D04_DATA_AND_IO.md) | Giao dịch SQLite và luồng ghi chứng cứ. |
| **D05** | [Current Audit](docs/ERISTUTOR_20261107_V02_D05_CURRENT_AUDIT.md) | Kiểm kê hiện trạng theo bằng chứng thực tế. |
| **D06** | [Roadmap](docs/ERISTUTOR_20261107_V02_D06_ROADMAP.md) | Lộ trình P0 → P4 sau hackathon. |
| **D07** | [Implementation Backlog](docs/ERISTUTOR_20261107_V02_D07_IMPLEMENTATION_BACKLOG.md) | Danh mục công việc chi tiết (`LT-001` – `LT-012`). |
| **D08** | [Governance](docs/ERISTUTOR_20261107_V02_D08_GOVERNANCE.md) | Quy ước đặt tên, versioning và quyết định ADR. |

### Chuyên khảo kiến trúc (`docs/knowledge/`)
- [Đặc tả Kiến trúc Toàn diện v2.0](docs/ERISTUTOR_DEEP_ARCHITECTURE_SPEC.md)
- [ARCH-MEM-01 — Memory Scoring & Weights](docs/knowledge/2026-11-08-memory-scoring-weights-and-prior-architecture.md)
- [ARCH-MEM-02 — Memory Consolidation & Mind Digest](docs/knowledge/2026-11-08-memory-consolidation-summary-and-digests.md)
- [ARCH-MEM-03 — Episodic Memory & Episode Fading](docs/knowledge/2026-11-08-episodic-memory-and-episode-fading.md)
- [ARCH-COG-01 — Cognitive Architecture & INFJ 5w4](docs/knowledge/2026-11-08-cognitive-psychology-and-persona-infj.md)
- [ARCH-TUTOR-01 — Pedagogical Foundations & Socratic Tutor](docs/knowledge/2026-11-08-pedagogical-foundations-socratic-tutor.md)
- [ARCH-LANG-01 — Polyglot Stack & Linguistics](docs/knowledge/2026-11-08-polyglot-tech-stack-and-linguistics.md)
- [Memory Flow PDF (VI)](docs/ERISTUTOR_20261107_V02_M02_MEMORY_FLOW_VI.pdf)

---

## 🗺 Lộ Trình & Trạng Thái Bằng Chứng

> Cột mốc **`v0.1.0-hackathon`** đã hoàn tất (xem [CHANGELOG.md](CHANGELOG.md)). Dự án đang tiếp tục phát triển theo lộ trình P0–P4:

- **Đã kiểm chứng (Offline CI Gate):** `ruff check src tests` sạch lỗi; `321 / 321` unit & integration tests pass (bao gồm Learning Core, Socratic Tutor, Unified Memory 6 tầng, FSRS, Cortex ToM và nạp model Live2D `infj.moc3`).
- **Chưa kiểm chứng E2E:** Chưa chạy kiểm thử toàn luồng cửa sổ Godot `.NET 8` desktop cùng live API mạng ngoài (LLM / Gemini / ElevenLabs).
- **Lộ trình tiếp theo:**
  - **P0 — Index Projection & Build Sync:** Chuẩn hóa build stamp Python ↔ Godot; chế độ `index-only` cho `ContextAssembler` khi đóng Learning Panel.
  - **P1 — Multi-Subject Canvas:** Registry nạp đa pack động, phân trang và lazy-load nhánh con; khôi phục trạng thái focus.
  - **P2 — Evidence & Assessment Pipeline:** Receipt cho mọi attempt/hint/reveal, lịch sử ôn tập và dashboard FSRS.
  - **P3 — Generative Draft Branch:** Sinh nhánh tri thức nháp có kiểm duyệt DAG và tách `topic observation` khỏi `mastery`.
  - **P4 — Release Gate & Windows E2E:** Benchmark latency/token và smoke test toàn luồng trên Windows Desktop.

---

<div align="center">

<sub>Xây dựng bởi đội ngũ <b>ErisTutor</b> (`akira-yami` · `Gtvkun-ai` · `Phan Anh Khang` · `hotrungtin206`) • 2026</sub>

</div>
