# Changelog

Tất cả thay đổi đáng chú ý của **ErisTutor** được ghi nhận tại đây để phục vụ phát hành và tiếp tục phát triển sau cột mốc Hackathon.

Định dạng tham khảo [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) và [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

### Planned (Post-Hackathon Roadmap — xem `docs/ERISTUTOR_20261107_V02_D06_ROADMAP.md`)
- **P0 — Index Projection & Build Sync**: Chuẩn hóa build stamp / version handshake giữa Python Runtime và Godot C# Body; tối ưu `ContextAssembler` theo chế độ index-only khi Learning Panel đóng.
- **P1 — Multi-Subject Canvas**: Mở rộng registry nạp đa pack động, phân trang và lazy-load nhánh con trên đồ thị Learning Canvas, khôi phục trạng thái focus xuyên phiên.
- **P2 — Evidence & Assessment Pipeline**: Chuẩn hóa receipt cho mọi attempt/hint/reveal, lịch sử ôn tập và dashboard FSRS.
- **P3 — Generative Draft Branch**: Sinh nhánh tri thức nháp với validation DAG (chống cycle/trùng lặp) và tách biệt `topic observation` khỏi `mastery`.
- **P4 — Release Gate & E2E Benchmark**: Benchmark latency/token và smoke test E2E trên Windows Desktop thật (Godot + Live2D + LLM + TTS).

---

## [0.1.0-hackathon] — 2026-12-06 (Commit `f610f5a`)

Cột mốc hoàn thành giai đoạn Hackathon cho **ErisTutor** — sinh thể số đồng hành trên desktop Windows kết hợp gia sư Socrates thích ứng, thân thể Live2D (Godot 4.x / .NET 8) và bộ não nhận thức Python.

### Added
- **Desktop Body & Live2D Integration (`src/body/`, `src/live2d_body/`, `src/assets/live2d/infj/`)**:
  - Cửa sổ desktop trong suốt không viền bằng Godot Engine 4.7 (.NET 8 C#, `1720x880`, `GL Compatibility`) và cầu nối IPC/UDP (`UdpListener*.cs`).
  - Mô hình Live2D `infj` (`infj.model3.json`, `infj.moc3`) với các nhóm chuyển động (`ErisAttention`, `ErisThinking`, `ErisGesture`, `ErisSettle`), biểu cảm (`teasing`), điều khiển âm thanh `miniaudio`, bù neo đầu khi zoom và sửa hit-test context menu.
- **RichChat Studio & Learning Canvas (`src/body/richchat/`, `src/runtime/learning_canvas/`, `cloud_server.py`)**:
  - Giao diện RichChat Studio & Learning Canvas theo bảng màu rose (`chat.css`, `canvas.css`, `studio.css`, `workspace.css`).
  - Lõi Learning Canvas hỗ trợ quản lý khóa học, xóa khóa học, bài tập và đồ thị khái niệm; loại bỏ hardcode `java-di` khỏi giao diện và ẩn legacy pack mặc định (`f610f5a`).
  - Cổng web FastAPI (`cloud_server.py`) và `Dockerfile` cho Eris Rich Chat Cloud Portal kèm chế độ Inner Monologue.
- **Cognitive Brain & Socratic Tutor (`src/cortex/`, `src/runtime/tutor/`, `src/runtime/conversation/`, `src/runtime/learning_core/`)**:
  - Nhân cách INFJ 5w4/594, Theory of Mind, System 1 / System 2 deliberation và `Root`/`ConversationDirector` làm chủ quyền phát ngôn.
  - Động cơ gia sư Socrates thích ứng, `LearningStore` SQLite làm nguồn sự thật xác định cho `evidence` / `mastery`, không ghi nhận bài có gợi ý (`hinted`/`revealed`) thành giải độc lập.
  - Hỗ trợ chủ động phá vỡ im lặng (`proactive silence-breaking`) và nhịp hội thoại two-beat trong `root_prompt_contract.py`.
- **Unified 6-Layer Memory Kernel (`src/memory/`)**:
  - Chấm điểm ký ức 6 tầng (`repair`, `procedural`, `relational`, `semantic`, `affective_residue`, `episodic`) qua `memory_scoring.py`.
  - Cơ chế phai mờ ký ức sự kiện (`episodic_memory.py`), hợp nhất chân dung người học (`living_user`), dreaming worker và Gemini memory curator.
- **LLM Gateway & Voice Synthesis (`src/llm/`, `src/runtime/tts_engine.py`, `tools/whale2api/`)**:
  - Định tuyến qua `whale2api`, nâng trần ngân sách lên 64k prompt tokens / 8k completion tokens, xử lý fallback khi gặp lỗi 402/429.
  - Tổng hợp giọng nói qua ElevenLabs TTS kèm Edge TTS fallback, lựa chọn giọng và quản lý ngân sách TTS.
- **Architecture & Knowledge Docs (`docs/`)**:
  - Đặc tả kiến trúc `ERISTUTOR_DEEP_ARCHITECTURE_SPEC.md` (v2.0), bộ tài liệu `D01`–`D08`, 6 chuyên khảo `docs/knowledge/`, sơ đồ luồng memory và `ERISTUTOR_20261107_V02_M02_MEMORY_FLOW_VI.pdf`.

### Changed & Fixed
- Rút gọn boilerplate và ngữ cảnh rỗng khỏi prompt payload để giảm tiêu thụ token (`6670bef`).
- Gắn `PublicOutputRuntimeMixin` khắc phục nghẽn kênh stage output và timeout ở root deliberation (`78ddfba`, `d9c2c5c`).
- Đảm bảo đóng tiến trình nền và daemon gọn gàng khi đóng cửa sổ ứng dụng (`51bfdef`).
- Gỡ bỏ các phân hệ cũ không còn dùng (powers, chess, legacy assets/fixtures).

### Verified (Offline CI Gate tại `f610f5a`)
- `ruff check src tests`: `All checks passed!`
- `python run_tests.py`: `321 passed in 17.34s` (unit & integration tests offline; chưa bao gồm E2E Godot desktop runtime và live API network calls).
