# OmniIDE — Portable All-in-One AI Workspace

![Version](https://img.shields.io/badge/version-0.1.0-e8a84c?style=for-the-badge)
![Architecture](https://img.shields.io/badge/core-Rust%20%2B%20C%2B%2B17%20%2B%20Go%20%2B%20React%2019-2563eb?style=for-the-badge)
![Isolation](https://img.shields.io/badge/isolation-Zero--C--Leak%20Portable-16a34a?style=for-the-badge)
![Agent](https://img.shields.io/badge/agent-Antigravity%20ACP%20(agy%20v1.5.18)-8b5cf6?style=for-the-badge)
![Bundle](https://img.shields.io/badge/portable%20bundle-6.36%20GB%20%7C%2075%2C670%20files-475569?style=for-the-badge)
![Platform](https://img.shields.io/badge/target-Windows%20x86__64%20(WebView2)-0284c7?style=for-the-badge)

> **Bách khoa toàn thư kỹ thuật & Cẩm nang vận hành toàn diện cho OmniIDE** — Môi trường phát triển tích hợp (IDE) di động thế hệ mới, cô lập tuyệt đối khỏi ổ `C:` (**Zero-C-Leak**), tích hợp sẵn **8 hệ sinh thái ngôn ngữ/runtime** (bao gồm **Python 3.12.16** với **60 thư viện ML/DL/Data Science** cài đặt sẵn), bộ tăng tốc **C++17 FFI (`core-native.dll`)**, dịch vụ nền **Go Agent Harness (`harness-daemon.exe`)**, **Jupyter Micro-Kernel** không phụ thuộc ZeroMQ, bộ giả lập **Cloudflare Workers + D1 SQLite & VPS Reverse Proxy** chạy hoàn toàn offline, và **Antigravity Persistent Agent Endpoint (`agy acp`)** tích hợp ngay trên giao diện kính mờ **Vibe Glass**.

---

## MỤC LỤC TỔNG THỂ (12 CHƯƠNG)

| Chương | Tiêu đề | Phạm vi kỹ thuật trọng tâm |
| :---: | :--- | :--- |
| **1** | [Chương 1: Tổng quan Dự án & Triết lý Kiến trúc](#chương-1-tổng-quan-dự-án--triết-lý-kiến-trúc) | 5 trụ cột thiết kế, so sánh với VS Code/Cursor/JetBrains, ngân sách RAM, sơ đồ kiến trúc Polyglot & IPC tổng thể |
| **2** | [Chương 2: Cấu trúc Thư mục & Giải phẫu Toàn bộ Mã nguồn](#chương-2-cấu-trúc-thư-mục--giải-phẫu-toàn-bộ-mã-nguồn) | Cây thư mục gốc & `dist-portable/OmniIDE` (6.36 GB / 75,670 tệp), giải phẫu chi tiết từng tệp trong `crates/`, `native/`, `harness/`, `kernel/`, `src/`, `scripts/`, `data/` |
| **3** | [Chương 3: Hệ sinh thái 8 Toolchain & Runtime Portable Tích hợp](#chương-3-hệ-sinh-thái-8-toolchain--runtime-portable-tích-hợp) | C/C++ MinGW 14.2, Rust 1.100.0, Go 1.27.4, Node v22.23.5, Python 3.12.16 (full 60 gói + `pip.cmd` + `uv`), `agy.exe v1.5.18`, Git 2.56.1, PowerShell 7.7.0, WebView2 Fixed |
| **4** | [Chương 4: Hướng dẫn Cài đặt, Khởi chạy & Tùy biến Giao diện Vibe Glass](#chương-4-hướng-dẫn-cài-đặt-khởi-chạy--tùy-biến-giao-diện-vibe-glass) | Yêu cầu phần cứng, `OmniIDE.exe`, `run_omniide.bat`, `omni-server.exe`, UI Walkthrough chi tiết, Settings Hub 4 tab, hình nền `data/themes/`, bảng phím tắt |
| **5** | [Chương 5: Lập trình Đa ngôn ngữ, Universal Runner & Jupyter Notebook (`.ipynb`)](#chương-5-lập-trình-đa-ngôn-ngữ-universal-runner--jupyter-notebook-ipynb) | Runner 2 tầng (`run.start` PTY tương tác + `run.tests` & `single_runner.go`), Micro-Kernel `py-kernel.py`, On-Demand LSP Sleep (`clangd`, `rust-analyzer`, `gopls`, `pyright`) |
| **6** | [Chương 6: Cẩm nang Sử dụng Antigravity Agent Endpoint (`agy acp`)](#chương-6-cẩm-nang-sử-dụng-antigravity-agent-endpoint-agy-acp) | Persistent Worker Pool `ACPPool`, đăng nhập/manual callback/đăng xuất, `.omni/sessions/`, Composer `@` & `/`, `ModelSelector` + `View Usage`, Live Timeline & Allow/Deny |
| **7** | [Chương 7: Hệ thống Live Preview, Cloudflare Workers/D1 & VPS Simulator, MCP & CDP DevTools](#chương-7-hệ-thống-live-preview-cloudflare-workersd1--vps-simulator-mcp--cdp-devtools) | `live_server.go` (`static` & `react_vite`), `cloudflare_sim.go` (SQLite WAL), `vps_sim.go`, 4 MCP Presets & `mcp_registry.json`, `auth.enc`/`keys.enc`, CDP port `9222` & Red-Team/Blue-Team Audit |
| **8** | [Chương 8: Tham chiếu Toàn bộ API Nội bộ & Giao thức IPC / JSON-RPC / SSE](#chương-8-tham-chiếu-toàn-bộ-api-nội-bộ--giao-thức-ipc--json-rpc--sse) | Toàn bộ HTTP/SSE routes (`v2_routes.go`, `main.go`), 20 WS methods `/ws`, 60+ Rust Core RPCs + 17 Events, 2 Tauri IPC, `omni-server` endpoints, đặc tả `agy acp` JSON-RPC 2.0 |
| **9** | [Chương 9: Kiểm toán Bảo mật, Zero-C-Leak & Quản lý Bộ nhớ (Memory Watchdog)](#chương-9-kiểm-toán-bảo-mật-zero-c-leak--quản-lý-bộ-nhớ-memory-watchdog) | Bảng 35+ biến môi trường tiêm nhiễm & `cmd.env_clear()`, đường dẫn/Registry bị cấm, `verify-zero-leak.ps1`, Dual Watchdog (`watchdog.rs` + `ram_guard.go`), Windows Job Object & `CREATE_NO_WINDOW` |
| **10** | [Chương 10: Hướng dẫn Phát triển, Biên dịch từ Mã nguồn & Đóng gói Phát hành](#chương-10-hướng-dẫn-phát-triển-biên-dịch-từ-mã-nguồn--đóng-gói-phát-hành) | Quy trình biên dịch từng tầng (C++17 DLL, Python kernel, Go daemon, React dist, Rust server/Tauri), kiểm thử đơn vị & E2E, `package-portable.ps1`, Clean Slate, mã kiểm tra SHA256 |
| **11** | [Chương 11: Kịch bản Sử dụng Thực tế (End-to-End Workflows)](#chương-11-kịch-bản-sử-dụng-thực-tế-end-to-end-workflows) | Workflow 1: Competitive Programming C++17/20; Workflow 2: ML/DL PyTorch + LightGBM + Polars `.ipynb`; Workflow 3: Web Full-Stack + Cloudflare D1 + CDP + Audit; Workflow 4: Systems Rust & Go |
| **12** | [Chương 12: Xử lý Sự cố (Troubleshooting), Câu hỏi Thường gặp (FAQ) & Lộ trình Phát triển](#chương-12-xử-lý-sự-cố-troubleshooting-câu-hỏi-thường-gặp-faq--lộ-trình-phát-triển) | Ma trận 15 lỗi phổ biến & lệnh chẩn đoán/khắc phục, FAQ USB/SSD di động/đổi máy/thêm thư viện, lộ trình phát triển |

---

## CHƯƠNG 1: TỔNG QUAN DỰ ÁN & TRIẾT LÝ KIẾN TRÚC

### 1.1. Bối cảnh ra đời & Bài toán OmniIDE giải quyết

Trong phát triển phần mềm hiện đại, lập trình viên và kỹ sư dữ liệu thường xuyên phải đối mặt với ba nút thắt cố hữu của các IDE truyền thống (VS Code, Cursor, JetBrains Fleet/IntelliJ/PyCharm):

1. **Ô nhiễm môi trường hệ điều hành (`C:` Drive Pollution & Path Conflicts)**:
   Khi cài đặt Python, MinGW C++, Rustup, Go, Node.js hay VS Code theo cách truyền thống, hàng chục gigabyte cache (`%USERPROFILE%\.cargo`, `%USERPROFILE%\.rustup`, `%LOCALAPPDATA%\pip`, `%APPDATA%\npm-cache`, `%USERPROFILE%\.vscode\extensions`, `%USERPROFILE%\.gemini`) âm thầm đổ vào phân vùng hệ thống `C:\Users\<Username>\`. Khi chuyển sang máy tính khác (phòng lab trường học, máy công ty không có quyền Administrator, hoặc di chuyển bằng ổ SSD di động), toàn bộ cấu hình, compiler và thư viện AI/ML phải cài lại từ đầu, đồng thời dễ xảy ra xung đột `PATH` giữa `python312` hệ thống, Anaconda và virtual environment dự án.

2. **Lạm phát RAM & Khởi động nặng nề của nền tảng Electron**:
   VS Code và các nhánh rẽ (Cursor, Windsurf) chạy trên Electron — mỗi cửa sổ nhúng nguyên một phiên bản Chromium đầy đủ cộng thêm Node.js Extension Host, đẩy mức tiêu thụ bộ nhớ khi chưa mở nhiều LSP đã vượt ngưỡng `1.2–2.5 GB`. Khi mở đồng thời `rust-analyzer`, `clangd`, `gopls` và `Jupyter Kernel` (`ipykernel` + `pyzmq` + `tornado`), máy tính văn phòng 8 GB RAM thường xuyên bị tràn swap và giật lag.

3. **AI Agent tách rời khỏi ngữ cảnh thực thi cục bộ & Lỗi OAuth Port cố định**:
   Nhiều tiện ích AI trong IDE hoạt động theo mô hình stateless HTTP request/response rời rạc, phải gửi lại ngữ cảnh lặp đi lặp lại, không duy trì tiến trình agent bám sát workspace, hoặc tự dựng vòng lặp OAuth loopback dễ gặp lỗi `400: redirect_uri_mismatch`. Bên cạnh đó, việc phát triển ứng dụng cloud (như Cloudflare Workers + D1 hay microservice sau Reverse Proxy) vẫn buộc người dùng phải mở nhiều terminal rời hoặc kết nối cloud tốn phí ngay cả ở bước thử nghiệm cục bộ.

**OmniIDE — Portable All-in-One AI Workspace** được thiết kế từ gốc để giải quyết triệt để cả ba bài toán trên trong một gói thư mục **tự chứa hoàn toàn (Self-Contained Portable Directory)**:

| Tiêu chí kỹ thuật | VS Code / Cursor (Electron) | JetBrains IDE (JVM) | **OmniIDE (Polyglot Portable)** |
| :--- | :--- | :--- | :--- |
| **Engine hiển thị UI** | Chromium + Electron (riêng mỗi app) | Swing/Skia trên JVM 64-bit | **Tauri v2 + WebView2 Fixed Runtime** (`runtime/webview2`, Acrylic glass) |
| **RAM khi nhàn rỗi (Idle)** | ~600 – 1.200 MB | ~1.200 – 2.200 MB | **~81 MB** (không tính cache OS) / Mục tiêu nhàn rỗi `<= 1.500 MB` |
| **RAM toàn stack + LSP + Agent** | ~2.5 – 5.5 GB | ~3.5 – 7.0+ GB | **~872 MB điển hình**; Dual Watchdog tự ngủ LSP tại **4.200 MB**, Hard Cap **5.000 MB** |
| **Cô lập ổ `C:` (Zero-C-Leak)** | Không (ghi vào `%APPDATA%`, `.vscode`) | Không (ghi vào `%APPDATA%\JetBrains`) | **100% cô lập** vào `<OMNI_ROOT>\data\` và `<OMNI_ROOT>\toolchains\` |
| **Toolchain đi kèm sẵn** | Phải tự cài riêng từng ngôn ngữ | Phải tự cài SDK/JDK/Python ngoài | **8 toolchain + 60 gói Python ML/DL** chạy ngay từ thư mục giải nén |
| **Tăng tốc Diff / Search / CSV lớn** | JavaScript / Ripgrep JS | Java / Kotlin | **C++17 FFI (`core-native.dll`)**: Myers O(ND), mmap CSV/JSONL, multi-thread grep |
| **Jupyter Notebook (`.ipynb`)** | Cần `jupyter` + `ipykernel` + `pyzmq` | Cần Jupyter server plugin | **Python Micro-Kernel (`py-kernel.py`)** giao tiếp JSON-lines stdio không cần ZeroMQ |
| **Quản lý LSP** | Bật liên tục mọi ngôn ngữ | Index nền tốn RAM cao | **On-Demand Lazy Start + Auto-Hibernate (300s)** + nút ngủ/thức 1-click trên StatusBar |
| **AI Coding Agent** | REST API stateless / Extension JS | Cloud plugin | **Antigravity Persistent Endpoint (`agy acp --stdio`)** giữ tiến trình theo từng Project |
| **Cloud Sim & DevSecOps nội bộ** | Phải cài `wrangler`, Nginx, Docker ngoài | Docker / Run config ngoài | **Cloudflare Workers + D1 SQLite WAL & VPS Reverse Proxy + CDP Audit 9222** tích hợp sẵn |

---

### 1.2. Phân tích 5 Trụ cột Kiến trúc Cốt lõi

#### Trụ cột 1: Zero-C-Leak Isolation (Cô lập tuyệt đối 100% khỏi ổ `C:`)

Nguyên tắc bất biến của OmniIDE được định nghĩa trong `crates/omni-core/src/env_injector.rs`, `bin/omni-shell-init.ps1`, `run_omniide.bat`, `crates/omni-tauri/src/pty_manager.rs`, `harness/internal/runner/single_runner.go` và `harness/internal/agent/agy_cli.go`: **không một tiến trình con nào (IDE, WebView2, terminal, LSP, Python kernel, Cargo, Go, npm, Git hay `agy.exe`) được phép ghi dữ liệu người dùng, cache, profile trình duyệt hay khóa xác thực ra `C:\Users\*` hoặc Registry `HKCU\Software\*`.**

Cơ chế cô lập được thực thi qua 4 lớp khóa lồng nhau:

1. **Lớp Khởi chạy (`run_omniide.bat` & `crates/omni-tauri/src/pty_manager.rs`)**:
   Trước khi tạo bất kỳ cửa sổ WebView2 nào, `apply_webview2_portable_env` (trong `crates/omni-tauri/src/pty_manager.rs`) thiết lập `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER` trỏ vào `runtime/webview2`, `WEBVIEW2_USER_DATA_FOLDER` trỏ vào `data/webview_profile`, và thêm cờ `--remote-debugging-port=9222` qua `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` (chỉ đặt nếu biến chưa tồn tại hoặc rỗng). Tệp `run_omniide.bat` cũng khóa cứng `OMNI_ROOT`, `LOCALAPPDATA`, `APPDATA`, `USERPROFILE`, `HOME`, `TEMP`, `TMP` vào `<ROOT>\data\` trước khi gọi `start "" "%ROOT%\OmniIDE.exe"`.

2. **Lớp Lõi Rust (`crates/omni-core/src/env_injector.rs`)**:
   Ngay khi `Core::boot` chạy `env_injector::inject(&layout, options.portable)`, nó:
   - **Tẩy sạch 5 biến ô nhiễm Python từ máy chủ (host)** bằng `env::remove_var`: `PYTHONPATH`, `PYTHONHOME`, `VIRTUAL_ENV`, `CONDA_PREFIX`, `PIP_CONFIG_FILE`.
   - **Tái dựng `PATH` có trật tự ưu tiên nghiêm ngặt** gồm 15 thư mục nội bộ (`toolchains/pwsh`, `toolchains/cpp/bin`, `toolchains/rust/bin`, `data/caches/cargo/bin`, `toolchains/go/bin`, `data/caches/go/bin`, `toolchains/py312`, `toolchains/py312/Scripts`, `toolchains/py312/bin`, `toolchains/git/cmd`, `toolchains/git/bin`, `toolchains/node`, `toolchains/node/bin`, `toolchains/cli`, `bin`). Ở chế độ `portable` (mặc định khi khởi chạy bản phát hành), toàn bộ `PATH` ngoài của Windows bị loại bỏ hoàn toàn, chỉ giữ 4 thư mục hệ thống tối thiểu của Windows là `System32`, `%SystemRoot%`, `System32\Wbem` và `System32\OpenSSH` (chỉ nối thêm `System32\WindowsPowerShell\v1.0` khi không có `toolchains/pwsh/pwsh.exe`).
   - **Ghi đè toàn bộ biến cache & cấu hình chuẩn XDG/Windows/Toolchain**:
     `OMNI_ROOT`, `OMNI_DATA_DIR`, `HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `TEMP`, `TMP`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `CARGO_HOME`, `RUSTUP_HOME`, `GOROOT`, `GOPATH`, `GOCACHE`, `GOMODCACHE`, `GOTELEMETRY=off`, `GOFLAGS=-buildvcs=false`, `UV_CACHE_DIR`, `UV_TOOL_DIR`, `UV_PYTHON_INSTALL_DIR`, `UV_SYSTEM_PYTHON=1`, `PYTHONUSERBASE`, `PIP_CACHE_DIR`, `PIP_DISABLE_PIP_VERSION_CHECK=1`, `PYTHONNOUSERSITE=1`, `PYTHONPYCACHEPREFIX`, `PYTHONUTF8=1`, `PYTHONIOENCODING=utf-8`, `NPM_CONFIG_CACHE`, `NPM_CONFIG_USERCONFIG`, `NPM_CONFIG_UPDATE_NOTIFIER=false`, `GIT_CONFIG_GLOBAL`, `GIT_CONFIG_NOSYSTEM=1`, `PSModulePath`, `POWERSHELL_UPDATECHECK=Off`, `POWERSHELL_TELEMETRY_OPTOUT=1`, `DOTNET_CLI_HOME`, `CODEX_HOME`, `CLAUDE_CONFIG_DIR`.

3. **Lớp PTY Terminal (`crates/omni-core/src/pty.rs` & `bin/omni-shell-init.ps1`)**:
   Khi tạo tiến trình terminal giả lập (`portable-pty`), `pty::build_command` gọi thẳng `cmd.env_clear()` trước khi nạp lại từ `injection.vars` và giữ một số biến hệ thống cần thiết của Windows (`SYSTEMROOT`, `COMSPEC`, `WINDIR`, `OS`, `PROCESSOR_ARCHITECTURE`, `NUMBER_OF_PROCESSORS`, `PATHEXT`, `SYSTEMDRIVE`, `TERM`, `COLORTERM`). Khi shell là PowerShell 7 (`pwsh.exe`), nó tự động chạy `-NoExit -NoLogo -Command ". '<OMNI_ROOT>\bin\omni-shell-init.ps1'"`. Script này tự nhận diện `.venv\Scripts\python.exe` ở thư mục dự án hiện tại, lưu history tại `data/caches/pwsh_history.txt` và đổi prompt thành `PS [Omni] <dir>>` hoặc `PS [Omni:.venv] <dir>>`.

4. **Lớp Antigravity CLI (`harness/internal/agent/agy_cli.go`)**:
   Mỗi lần spawn `agy.exe`, hàm `AgyIsolatedEnv(omniRoot, dataDir, extra)` đặt `HOME`, `XDG_CONFIG_HOME`, `XDG_DATA_HOME`, `XDG_CACHE_HOME`, `XDG_STATE_HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `GEMINI_CLI_HOME`, `ANTIGRAVITY_HOME`, `TEMP`, `TMP` trỏ vào `data/config/agy` và `data/caches/`, đồng thời chạy `agy acp --gemini-dir <abs-gemini-dir>` để khóa thư mục `.gemini` bên trong vùng portable.

---

#### Trụ cột 2: Kiến trúc Đa Ngôn Ngữ Lai (Polyglot Core)

Thay vì ép một ngôn ngữ duy nhất gánh mọi tác vụ, OmniIDE phân tách vai trò theo đúng thế mạnh tự nhiên của **5 ngôn ngữ lập trình**:

| Tầng thành phần | Ngôn ngữ & Công nghệ | Nhị phân / Đầu ra thực tế | Lý do chọn ngôn ngữ này |
| :--- | :--- | :--- | :--- |
| **Desktop Shell & Native OS Bridge** | **Rust** (Tauri v2, `window-vibrancy`, `webview2-com`) | `OmniIDE.exe` (`26,422,272 B`) | Quản lý cửa sổ Windows Acrylic mượt mà (`Some((13, 15, 18, 195))`), nhúng bundle UI vào binary đơn, khởi tạo WebView2 Fixed Runtime không cần Node/Electron. |
| **Core Backend & Headless Server** | **Rust** (`omni-core`, `omni-server` dùng `tokio`, `axum`, `portable-pty`, `sysinfo`) | Thư viện `omni-core` & `bin/omni-server.exe` (`16,604,160 B`) | An toàn bộ nhớ, I/O không chặn, quản lý cây tiến trình qua Win32 Job Object (`windows-sys`), điều phối LSP, PTY, Git, File Watcher (`notify`) và Headless HTTP/WS server. |
| **Thư viện Tăng tốc Native** | **C++17** (MinGW static `-static-libgcc -static-libstdc++`, C ABI) | `bin/core-native.dll` (`3,337,991 B`) | Thuật toán **Myers Diff O(ND)** tốc độ native, **memory-mapped sparse record indexer** mở file CSV/JSONL hàng trăm MB–đa GB với RAM hằng số, **multithreaded workspace grep**, và bridge **Tree-sitter** tùy chọn. |
| **AI Agent Orchestrator, Simulators & MCP Hub** | **Go 1.23 / 1.27.4** (`CGO_ENABLED=0`, `coder/websocket`, `modernc.org/sqlite`) | `bin/harness-daemon.exe` (`13,386,240 B`) | Goroutine nhẹ, xử lý đồng thời SSE streaming cho `agy acp`, WebSocket JSON-RPC `/ws`, MCP Hub HTTP/stdio, Reverse Proxy VPS, Cloudflare Workers + SQLite thuần Go không cần CGO, và Win32 CDP Bridge. |
| **Frontend Workspace UI** | **React 19 + TypeScript 5.9 + Vite 7 + Tailwind v4 + CodeMirror 6 + xterm.js** | `dist/` (nhúng trong exe hoặc phục vụ qua `omni-server`) | Editor CodeMirror 6 nhẹ hơn Monaco nhiều lần, Zustand state gọn nhẹ, hỗ trợ inline KaTeX, `pdfjs-dist`, `wavesurfer.js`, Canvas FX và hiệu ứng kính mờ Vibe Glass. |
| **Interactive Data Science Runtime** | **Python 3.12.16** (`json`, `io`, `traceback`, `signal`, `matplotlib`, `pandas`) | `bin/py-kernel.py` (`11,326 B`) | Chạy code `.ipynb` trực tiếp qua ống dẫn JSON-lines stdio, giữ namespace giữa các cell, chụp đồ thị `Agg` PNG và phân trang DataFrame mà không cần `jupyter`/`ipykernel`/`pyzmq`. |

> **Lưu ý kiến trúc quan trọng:** Trong mã nguồn thực tế (`crates/omni-server/src/main.rs`), tệp `bin/omni-server.exe` được biên dịch từ **Rust** (`axum` + `omni-core`) chứ không phải Go; tầng Go đảm nhiệm hoàn toàn `bin/harness-daemon.exe`. Cả hai binary này làm việc song song qua cơ chế proxy `/harness/ws` và HTTP loopback có xác thực token.

---

#### Trụ cột 3: Kiểm soát Tài nguyên Nghiêm ngặt (< 1 GB điển hình, Trần 5.0 GB)

OmniIDE áp dụng kiểm soát bộ nhớ hai tầng kết hợp cơ chế tự thu hồi chủ động để bảo đảm chạy mượt trên các máy văn phòng 8 GB RAM:

- **Trạng thái Idle (đã xác minh thực tế bởi `verify-zero-leak.ps1`)**: khoảng **~81 MB** cho lõi khi mới khởi động, mục tiêu nhàn rỗi (`IdleTargetMB`) **<= 1.500 MB** khi tính cả WebView2 + `harness-daemon`.
- **Trạng thái Full-Stack điển hình**: khoảng **~872 MB** khi chạy đồng thời UI Vibe Glass, `harness-daemon`, 1 LSP hoạt động và `agy acp`.
- **Ngưỡng cảnh báo & cưỡng chế kép (Dual Watchdog)**:
  - **Rust Core Watchdog (`crates/omni-core/src/watchdog.rs`)**: quét toàn bộ cây tiến trình (`sysinfo`, từ PID của `OmniIDE` xuống tất cả con cháu) mỗi **2 giây**:
    - Vượt `SOFT_LIMIT_MB = 4,200 MB`: tự động gọi `lsp.sleep_lru()` (cooldown **8 giây**) để cho các Language Server ít dùng nhất ngủ đông và phát sự kiện `watchdog.action`.
    - Vượt `HARD_LIMIT_MB = 5,000 MB`: phát sự kiện `watchdog.alert` lên giao diện cảnh báo người dùng giải phóng tab/kernel/simulator nặng.
  - **Go Daemon RAM Guard (`harness/internal/supervisor/ram_guard.go`)**: gọi trực tiếp Win32 `kernel32.dll` (`K32GetProcessMemoryInfo` / `psapi.dll`) mỗi **3 giây**, theo dõi ngưỡng `IdleTargetMB = 1,500 MB`, `SoftLimitMB = 4,200 MB`, `HardLimitMB = 5,000 MB`, `IdleSleepTimeout = 5 phút`, phơi bày qua API `GET /api/system/ram` và cho phép dọn dẹp tức thì bằng nút **Sparkles (`Reap idle processes`)** trên `ResourceGuardPill` (`POST /api/system/cleanup` + `runtime.GC()` + `debug.FreeOSMemory()`).

---

#### Trụ cột 4: On-Demand LSP Sleep / Auto-Hibernate

Ngược với VS Code thường giữ `rust-analyzer`, `clangd`, `gopls` và TypeScript Server thường trực suốt phiên làm việc (có thể ngốn 1.2–2.5 GB RAM chỉ riêng LSP), OmniIDE quản lý 4 Language Server trong `crates/omni-core/src/lsp_manager.rs` theo vòng đời **Lazy + Auto-Hibernate**:

- **Chỉ khởi động khi mở tệp thuộc ngôn ngữ đó** (`stopped` -> `starting` -> `running`).
- **Tự động ngủ đông (`sleeping`) sau `300 giây` không tương tác** (cấu hình được qua `settings.lsp.idleSleepSec`, đặt `0` để tắt auto-sleep). Trạng thái hiện tại của từng LSP hiển thị ngay dưới dạng **pill có chấm màu** trên `StatusBar`: người dùng có thể bấm trực tiếp vào tên LSP để ép ngủ hoặc đánh thức tức thì.
- **Đánh thức trong suốt (Transparent Wake-Up)**: khi bạn quay lại gõ code, chỉnh sửa hoặc `Ctrl+Click` Go-to-Definition trên một tệp thuộc LSP đang `sleeping`, `LspManager::wake_and_send` tự động spawn lại tiến trình, gửi `initialize` -> `initialized`, và **phát lại toàn bộ snapshot `textDocument/didOpen` của các tệp đang mở** rồi chuyển tiếp yêu cầu ngay lập tức.
- **Chống vòng lặp crash (Crash-Loop Guard)**: nếu một LSP bị sập 4 lần liên tiếp trong vòng 2 phút, trạng thái chuyển sang `failed` thay vì spam CPU vô tận; người dùng có thể bấm lại trên StatusBar để `lsp.restart`.

---

#### Trụ cột 5: Antigravity Persistent Agent Endpoint (`agy acp`)

Thay vì mỗi tin nhắn chat lại phải khởi tạo một tiến trình CLI rời (`agy -p`) hoặc gọi REST stateless thiếu khả năng thao tác công cụ cục bộ, OmniIDE triển khai `ACPPool` (`harness/internal/agent/acp_daemon.go`) biến **Antigravity CLI (`toolchains/cli/agy.exe v1.5.18`)** thành một **Persistent Agent Endpoint** chạy theo mô hình **Agent Client Protocol (ACP)** trên **JSON-RPC 2.0 stdio**:

- **1 Worker bền vững cho mỗi Project (`project_root`)**: Khi mở workspace (và người dùng đã đăng nhập `agy_cli`), `v2Runtime` gọi `acpPool.WarmUp(workspace)` để spawn sẵn tiến trình `agy.exe acp --disable-telemetry --gemini-dir <data/config/agy/.gemini>` với `cmd.Dir = projectRoot`, chạy ngầm không cửa sổ console (`CREATE_NO_WINDOW`).
- **Tách biệt Session theo Project (`.omni/sessions/`)**: Lịch sử hội thoại và ID phiên ACP (`acpSessionID`) được lưu dạng JSON tại `<project_root>/.omni/sessions/<sessionId>.json`, tự động bổ sung `.omni/` vào `.gitignore` của dự án.
- **Luồng Reverse-RPC Cấp quyền (`session/request_permission`)**: Khi Antigravity cần ghi tệp quan trọng hoặc chạy lệnh nguy hiểm ngoài danh sách an toàn, `agy acp` gửi reverse-RPC request lên Go `ACPPool`; Go đẩy SSE event `permission_request` xuống UI `AgentPanel.tsx` để hiện thẻ **Allow / Deny**; lựa chọn của người dùng quay ngược về `POST /api/agent/permission` để trả kết quả JSON-RPC đúng chuẩn cho tiến trình đang chờ.
- **Hủy lượt mượt mà không mất context (`session/cancel`)**: Nhấn nút **Stop** gửi JSON-RPC notification `session/cancel` cho đúng `acpSessionID` mà không giết tiến trình `agy acp`, giữ nguyên bộ nhớ phiên làm việc.

---

### 1.3. Sơ đồ Kiến trúc Tổng thể Hệ thống

#### A. Sơ đồ ASCII Kiến trúc Đa Tiến trình & Giao thức Giao tiếp

```text
+=========================================================================================================+
|                                  USER INTERFACE & DESKTOP SHELL                                         |
|                                                                                                         |
|  +---------------------------------------------------------------------------------------------------+  |
|  |  OmniIDE.exe (crates/omni-tauri, Tauri v2 + Acrylic Vibrancy + WebView2 Fixed runtime/webview2/)   |  |
|  |  * Env Lock: WEBVIEW2_USER_DATA_FOLDER=data/webview_profile  |  --remote-debugging-port=9222      |  |
|  |  * React 19 + TypeScript + CodeMirror 6 + xterm.js + Zustand + KaTeX + pdfjs-dist + wavesurfer.js |  |
|  +-----------------------+-----------------------------------+---------------------------------------+  |
+==========================|===================================|==========================================+
                           | Tauri IPC:                        | HTTP/SSE + WS (/ws)
                           | - invoke("rpc", {method, params}) | Header: X-Omni-Token
                           | - invoke("import_wallpaper")      | (hoặc qua omni-server /harness/ws)
                           v                                   v
+===============================================+   +=====================================================+
|    RUST CORE ENGINE (crates/omni-core)        |   |  GO AGENT HARNESS (bin/harness-daemon.exe, Go 1.27) |
|    (+ bin/omni-server.exe headless Axum/WS)   |   |  Loopback: 127.0.0.1:<port> (default :4321)         |
|                                               |   |                                                     |
|  * env_injector : Zero-C-Leak 35+ vars, PATH  |   |  * ACPPool (acp_daemon.go): Worker theo Project     |
|  * proc         : Win32 Job Object KillOnClose|   |  * AgyAuth (agy_cli.go): Auth state, Usage, Model   |
|  * pty          : portable-pty + env_clear()  |   |  * SessionStore: <project>/.omni/sessions/*.json    |
|  * fs & search  : notify watcher + rg walk    |   |  * Router + Vault: Gemini/Anthropic/OpenAI/Ollama   |
|  * lsp_manager  : Lazy + Auto-Sleep (300s)    |   |  * MCP Hub: /mcp HTTP + --mcp-stdio + 4 presets     |
|  * runner       : F5 PTY run & Test Judge     |   |  * LiveServer: Static SSE & React/TSX transpile     |
|  * kernel       : Jupyter Micro-Kernel mgr    |   |  * Hosting Sim: CF Workers+D1 SQLite WAL & VPS Proxy|
|  * git          : status/diff/commit/time-mach|   |  * DevSecOps: CDP Bridge (:9222) & SecAuditLoop     |
|  * viewer       : Big CSV/JSONL paged reader  |   |  * ram_guard.go: K32GetProcessMemoryInfo (3s loop)  |
|  * watchdog     : sysinfo 2s (4.2G/5.0G cap)  |   +---------+-----------------+---------------+---------+
|  * harness      : spawn & /internal/workspace |             |                 |               |
+--------+----------------+--------------+------+             | LazyDLL FFI     | JSON-RPC 2.0  | HTTP/WS
         |                |              |                    |                 | stdio (NO_WIN)| port 9222
         | libloading FFI | stdio/pipes  | stdio/LSP          v                 v               v
         v                v              v          +-------------------+  +-------------+  +------------+
+------------------+ +----------+ +---------------+ | core-native.dll   |  | agy.exe     |  | WebView2   |
| bin/             | | bin/     | | 4 On-Demand   | | (C++17 MinGW)     |  | v1.5.18     |  | CDP Debug  |
| core-native.dll  | | py-      | | LSP Servers:  | | * Myers Diff      |  | acp --stdio |  | /json & WS |
| * omni_diff_*    | | kernel.py| | * clangd      | | * omni_fast_grep  |  | (--gemini-  |  +------------+
| * omni_index_*   | | (Python  | | * rust-       | | * mmap Indexer    |  | dir in data)|
| * omni_ts_outline| |  3.12.16)| |   analyzer    | | * Tree-sitter     |  +-------------+
| * omni_fast_grep | | 60 pkgs  | | * gopls       | +-------------------+
+------------------+ +----------+ | * pyright     |
                                  +---------------+
  [Windows Job Object: JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE] -> Đóng IDE là thu hồi 100% cây tiến trình con.
```

#### B. Sơ đồ Mermaid Luồng Dữ liệu & Tương tác Tiến trình

```mermaid
flowchart LR
    subgraph Desktop["Tauri Desktop / Browser Client"]
        UI["React 19 + CodeMirror 6 + xterm.js<br/>(Vibe Glass UI)"]
        Zustand["Zustand Store + v2Api.ts"]
        UI <--> Zustand
    end

    subgraph RustLayer["Tầng Rust (omni-tauri / omni-server + omni-core)"]
        IPC["Tauri IPC / Axum WS (:1420 /core)"]
        Core["OmniCore::dispatch (60+ RPC)"]
        PTY["PTY + Runner + Git + FS + Search"]
        LSP["LspManager (Lazy / 300s Sleep)"]
        KernelMgr["KernelManager (throttle 60fps)"]
        NativeBridge["Native FFI (libloading)"]
        Watchdog["Watchdog (2s) + JobObject"]
        IPC <--> Core
        Core --> PTY
        Core --> LSP
        Core --> KernelMgr
        Core --> NativeBridge
        Core --> Watchdog
    end

    subgraph GoLayer["Tầng Go (bin/harness-daemon.exe :4321)"]
        HTTP["38+ HTTP/SSE Routes (/api/*)"]
        WS["WS JSON-RPC (/ws) & MCP (/mcp)"]
        ACPPool["ACPPool (theo project_root)"]
        LiveSim["LiveServer + CF Workers/D1 + VPS"]
        DevSecOps["CDP Bridge (:9222) + SecAuditLoop"]
        RAMGuard["RAM Guard (3s Win32 API)"]
        HTTP --> ACPPool
        HTTP --> LiveSim
        HTTP --> DevSecOps
        HTTP --> RAMGuard
    end

    subgraph NativeAndChild["DLL Native & Tiến trình Con Cô lập"]
        DLL["bin/core-native.dll (C++17)"]
        PyKernel["bin/py-kernel.py (Python 3.12.16)"]
        Agy["toolchains/cli/agy.exe v1.5.18"]
        Pwsh["toolchains/pwsh/pwsh.exe (omni-shell-init.ps1)"]
        SQLite["data/state.db & data/sim/d1/*.sqlite"]
    end

    Zustand -- "invoke('rpc') / WS /core" --> IPC
    Zustand -- "HTTP/SSE + token" --> HTTP
    Zustand -- "WS /ws" --> WS
    Core -- "Quản lý vòng đời & stdin EOF" --> GoLayer
    NativeBridge --> DLL
    HTTP -- "LazyDLL" --> DLL
    KernelMgr -- "JSON-lines stdio" --> PyKernel
    PTY --> Pwsh
    ACPPool -- "ACP JSON-RPC stdio (CREATE_NO_WINDOW)" --> Agy
    GoLayer --> SQLite
    DevSecOps -- "ws://127.0.0.1:9222" --> Desktop
```

---

### 1.4. Chu trình Khởi động Lạnh (Cold-Boot Timeline) & Phân bổ Ngân sách RAM Thực tế

Hiểu rõ trình tự khởi động giúp nắm bắt lý do OmniIDE mở nhanh, không chớp cửa sổ console và không ghi dữ liệu ra ổ `C:`:

| Mốc thời gian | Thành phần thực thi | Tác vụ kỹ thuật diễn ra bên trong |
| :---: | :--- | :--- |
| `T + 0 ms` | `run_omniide.bat` / `OmniIDE.exe` | `pty_manager::apply_webview2_portable_env()` khóa `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER`, `WEBVIEW2_USER_DATA_FOLDER`, gắn `--remote-debugging-port=9222` |
| `T + 15 ms` | `crates/omni-core/src/lib.rs` | `Core::boot()` gắn **Windows Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`)**, gọi `env_injector::inject()` cô lập 35+ biến môi trường & tẩy 5 biến Python host |
| `T + 40 ms` | `crates/omni-core/src/native.rs` | `libloading` ánh xạ `bin/core-native.dll` (`omni_abi() == 1`), mở C++ Myers Diff, Sparse Index & Fast Grep |
| `T + 65 ms` | `crates/omni-core/src/harness.rs` | Tìm cổng loopback rảnh (`4321`), sinh `OMNI_HARNESS_TOKEN`, spawn `bin/harness-daemon.exe --exit-on-stdin-close` ở chế độ ẩn (`CREATE_NO_WINDOW`) |
| `T + 140 ms` | `harness-daemon.exe` | Mở `data/state.db` (`modernc.org/sqlite`), nạp AES-GCM Vault (`keys.enc`, `auth.enc`), nạp `mcp_registry.json`, khởi chạy 3s `RAMGuard`, warm-up `agy acp` nếu đã đăng nhập |
| `T + 260 ms` | `crates/omni-tauri/src/main.rs` | Tạo cửa sổ WebView2 trong suốt (`data/webview_profile`), áp `apply_acrylic(13, 15, 18, 195)`, nạp React `dist/` nhúng sẵn |
| `T + 450 ms` | `React 19 + Zustand` | Gọi `app.info`, khôi phục `settings.json` (hình nền `data/themes/6.jpg`), đồng bộ `GET /api/auth/status`, sẵn sàng soạn thảo (LSP vẫn ngủ ở `0 MB` cho tới khi mở tệp code) |

#### Bảng Phân bổ Ngân sách RAM Thực tế theo Từng Tầng

| Chế độ vận hành | `OmniIDE.exe` + Core | `msedgewebview2` UI | `harness-daemon` (Go) | `agy acp` / LSP / Kernel | Tổng Working Set điển hình |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Idle (mới mở, chưa bật LSP)** | `~22 MB` | `~45 – 180 MB` | `~14 – 28 MB` | `0 MB` (LSP đang `stopped`) | **`~81 MB` (core) / `~230 MB` (kèm WebView2)** |
| **Lập trình C++/Go + Antigravity** | `~28 MB` | `~320 MB` | `~38 MB` | `clangd ~160 MB` + `agy ~110 MB` | **`~656 – 872 MB`** |
| **ML/DL PyTorch + Notebook `.ipynb`** | `~30 MB` | `~360 MB` | `~40 MB` | `py-kernel.py` (`torch` CPU `~480 MB`) + `pyright ~180 MB` | **`~1.1 – 1.4 GB`** |
| **Full-Stack + Rust + Live + Simulators** | `~35 MB` | `~450 MB` | `~55 MB` | `rust-analyzer ~550 MB` + `Live/CF Sim ~150 MB` | **`~1.2 – 1.6 GB`** (cách xa Soft Cap `4,200 MB`) |

#### Lý giải Các Quyết định Đánh đổi Kiến trúc (Design Trade-offs)
1. **Vì sao dùng CodeMirror 6 thay vì Monaco Editor (VS Code)?** CodeMirror 6 thiết kế dạng module cực nhẹ (bundle JS nhỏ hơn nhiều lần, không cần tải hàng MB Web Worker ngôn ngữ vào mỗi tab, render mượt trên nền CSS `backdrop-filter: blur` mà vẫn nhận đủ diagnostics/autocomplete từ LSP Rust).
2. **Vì sao dùng `modernc.org/sqlite` thuần Go thay vì `mattn/go-sqlite3` (CGO)?** Giúp biên dịch `harness-daemon.exe` với `CGO_ENABLED=0` trong < 3 giây, không phụ thuộc DLL C ngoài và tạo được cả `data/state.db` lẫn database giả lập **Cloudflare D1 WAL** trên mọi máy Windows chỉ trong 1 file `.exe` `13.3 MB`.
3. **Vì sao dùng target `x86_64-pc-windows-gnu` thay vì `msvc`?** Toàn bộ hệ sinh thái Rust + C++17 DLL (`core-native.dll`) dùng chung một toolchain MinGW-W64 GCC `14.2.0` (`toolchains/cpp`), triệt tiêu hoàn toàn yêu cầu người dùng cuối phải tải bộ Visual Studio Build Tools hơn 6–8 GB lên ổ `C:`.

---

## CHƯƠNG 2: CẤU TRÚC THƯ MỤC & GIẢI PHẪU TOÀN BỘ MÃ NGUỒN

### 2.1. Toàn cảnh Cấu trúc Thư mục Gốc & Bản Phát hành Portable

Kho lưu trữ phát triển tại `E:\omniIDE` chứa đầy đủ mã nguồn 5 ngôn ngữ, bộ cache biên dịch Rust/Node/Go và bản staging phát hành `E:\omniIDE\dist-portable\OmniIDE`. Trong khi đó, bản phát hành **Portable Single Source of Truth (`dist-portable/OmniIDE`)** được tinh gọn sạch sẽ toàn bộ mã nguồn biên dịch trung gian, đạt quy mô chính xác:

- **Tổng số tệp trong `dist-portable/OmniIDE`**: **`75,670` tệp**
- **Tổng dung lượng trên đĩa**: **`6.36 GB`** (`6,514.42 MB` / `6,830,868,555 bytes`)

#### Cây thư mục đối chiếu (`E:\omniIDE` vs `E:\omniIDE\dist-portable\OmniIDE`)

```text
E:\omniIDE\                                 <-- Kho phát triển gốc (Source + Build Cache + Toolchains + Portable Stage)
├── OmniIDE.exe                             (26,422,272 B) Binary Desktop chính (Tauri v2 + nhúng UI dist/)
├── WebView2Loader.dll                      (   160,880 B) Loader x64 PE (0x8664) cho WebView2
├── run_omniide.bat                         (     1,579 B) Script khởi chạy khóa biến môi trường Zero-C-Leak
├── setup_all_in_one.bat                    (       762 B) Gọi scripts/install-toolchains.ps1 tải & dựng 8 toolchain
├── build_and_package.bat                   (     1,144 B) Build toàn stack -> verify-zero-leak -> stage dist-portable
├── Cargo.toml / Cargo.lock                 Workspace Rust 3 crates: omni-core, omni-server, omni-tauri
├── package.json / package-lock.json        Manifest Node/Vite/React 19/CodeMirror 6/Playwright
├── index.html / tsconfig.json / vite.config.ts
├── AGENT.md / README.md                    Tài liệu nội bộ agent & Bách khoa toàn thư dự án
│
├── bin\                                    Nhị phân thực thi & script khởi tạo shell/kernel cô lập
│   ├── core-native.dll                     ( 3,337,991 B) Thư viện C++17 FFI (Myers diff, index, grep, Tree-sitter)
│   ├── harness-daemon.exe                  (13,386,240 B) Go Agent Harness, ACP Pool, MCP Hub, Simulators, CDP
│   ├── omni-server.exe                     (16,604,160 B) Rust Headless HTTP/WS server thay thế desktop window khi cần
│   ├── omni-shell-init.ps1                 (     4,247 B) Hook cô lập môi trường cho PowerShell 7 & tự kích hoạt .venv
│   └── py-kernel.py                        (    11,326 B) Micro-Kernel Python 3.12 phục vụ Notebook (.ipynb)
│
├── crates\                                 Mã nguồn Rust Workspace
│   ├── omni-core\                          (19 tệp) Lõi IDE: env, PTY, LSP, Git, FS, Runner, Kernel, Watchdog
│   ├── omni-server\                        ( 2 tệp) Server Axum/WebSocket phục vụ chế độ headless/trình duyệt
│   └── omni-tauri\                         (15 tệp) Desktop shell Tauri v2, Acrylic window, WebView2 env, 2 IPC
│
├── native\                                 Mã nguồn thư viện tăng tốc C++17
│   ├── CMakeLists.txt
│   ├── include\                            core_native.h, core_native_v2.h
│   ├── src\                                diff.cpp, index.cpp, ts_bridge.cpp, fast_search.cpp
│   └── tests\                              native_tests.cpp
│
├── harness\                                Mã nguồn Go Daemon (go 1.23 / compiled Go 1.27.4)
│   ├── go.mod / go.sum
│   ├── cmd\harness-daemon\                 main.go (472 dòng), v2_routes.go (1,582 dòng)
│   └── internal\                           14 package nội bộ (agent, auth, devsecops, hosting, keys, mcp, ...)
│
├── kernel\                                 Mã nguồn Python Micro-Kernel & unit test (py-kernel.py, test_kernel.py)
├── src\                                    Mã nguồn Frontend React 19 + TypeScript (53 tệp, 0.45 MB)
├── dist\                                   Bản build tĩnh React/Vite (nhúng vào OmniIDE.exe & đọc bởi omni-server)
├── scripts\                                6 công cụ PowerShell/C++ build, bootstrap, audit & đóng gói
│
├── runtime\webview2\                       WebView2 Fixed Runtime x64 (258 tệp, ~945.08 MB + WebView2Loader.dll)
├── toolchains\                             8 bộ công cụ/ngôn ngữ portable (~5,500+ MB tổng)
│   ├── cpp\                                (11,862 tệp, 1,456.29 MB) MinGW GCC 14.2.0, GDB 15.2, clangd 19.1.1
│   ├── rust\                               (   225 tệp, 1,080.72 MB) rustc 1.100.0, cargo, rust-analyzer
│   ├── go\                                 (15,660 tệp,   278.64 MB) Go 1.27.4 windows/amd64, gopls v0.24.0
│   ├── node\                               ( 7,463 tệp,   121.82 MB) Node v22.23.5, npm, pyright-langserver
│   ├── py312\                              (29,643 tệp, 1,678.68 MB) Python 3.12.16, uv 0.13.9, 60 gói ML/DL
│   ├── cli\                                (     7 tệp,   245.19 MB) agy.exe v1.5.18, rg.exe, fd.exe, 7z*.exe
│   ├── git\                                ( 9,622 tệp,   388.19 MB) Git 2.56.1.windows.1 + GNU bash/tar/zstd
│   └── pwsh\                               (   810 tệp,   256.03 MB) PowerShell 7.7.0 portable
│
├── data\                                   Toàn bộ trạng thái, cấu hình, cache, profile trình duyệt, themes
│   ├── caches\                             Cache cô lập (cargo, go, npm, pip, uv, pycache, tmp, pwsh_history)
│   ├── config\                             gitconfig, mcp_registry.json, providers.json, settings.json, agy/, auth*, keys*
│   ├── skills\                             00_omniide_core.md (luật & invariants cho agent)
│   ├── themes\                             Hình nền mặc định 1.jpg..9.jpg, wallpaper.png
│   ├── sim\                                Dữ liệu giả lập (sim/d1/*.sqlite, sim/logs/*.log)
│   ├── run\                                File harness.json khi chạy standalone
│   └── webview_profile\                    Profile WebView2 cô lập (Zero-C-Leak)
│
├── workspace\                              Thư mục workspace mẫu mặc định khi mở lần đầu
└── dist-portable\OmniIDE\                  <-- BẢN ĐÓNG GÓI PORTABLE SẠCH (75,670 tệp | 6.36 GB)
    ├── OmniIDE.exe, WebView2Loader.dll, run_omniide.bat, README.md
    ├── bin\, dist\, runtime\, toolchains\, data\, workspace\
    └── (Không chứa node_modules/, target/, src/, crates/, harness/, native/)
```

---

### 2.2. Giải phẫu Chi tiết Từng Tệp Mã nguồn Theo Tầng

#### 2.2.1. Tầng Desktop Shell — `crates/omni-tauri/` (15 tệp)

| Tệp | Dòng / Kích thước | Vai trò kỹ thuật & Thành phần chính |
| :--- | :--- | :--- |
| `crates/omni-tauri/Cargo.toml` | 24 dòng / 629 B | Khai báo binary `OmniIDE` (`tauri = "2"`, `window-vibrancy = "0.5"`, `serde`, `serde_json`, `tokio`), phụ thuộc crate nội bộ `omni-core`. |
| `crates/omni-tauri/tauri.conf.json` | 27 dòng / 696 B | Identifier `dev.omniide.portable.workspace`, `frontendDist: "../../dist"`, `withGlobalTauri: true`, CSP cho phép `127.0.0.1:*`, `ws://127.0.0.1:*`, `asset:`, `https://asset.localhost`, `assetProtocol` bật scope `["**"]`. |
| `crates/omni-tauri/build.rs` | 3 dòng / 40 B | Gọi `tauri_build::build()` sinh manifest capability và nhúng icon (`icons/icon.ico`, `32x32.png`, `128x128.png`). |
| `crates/omni-tauri/src/pty_manager.rs` | 193 dòng / 6,334 B | `resolve_omni_root()` tự tìm thư mục gốc portable; `apply_webview2_portable_env()` khóa `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER`, `WEBVIEW2_USER_DATA_FOLDER`, gắn `--remote-debugging-port=9222` nếu chưa có; `kill_process_tree()` gọi `taskkill /F /T /PID` với cờ `CREATE_NO_WINDOW` (`0x08000000`). |
| `crates/omni-tauri/src/main.rs` | 93 dòng / 3,570 B | Điểm vào GUI `#![cfg_attr(not(debug_assertions), windows_subsystem = "windows")]`. Tạo `Core::boot(BootOptions::desktop(root))`, gán `TauriSink` phát sự kiện Core xuống WebView2 (`app.emit("omni://event", ...)`), mở cửa sổ chính `1360x840` (`min 960x600`, `.transparent(true)`, `.decorations(false)`, `.data_directory(webview_profile)`), áp hiệu ứng Acrylic Windows (`apply_acrylic(&win, Some((13, 15, 18, 195)))`), xuất **2 lệnh Tauri IPC**: `rpc(method, params)` và `import_wallpaper(source_path)`. Khi thoát cửa sổ, gọi `core.shutdown()`. |
| `crates/omni-tauri/capabilities/default.json` | 13 dòng / 371 B | Cấp quyền Tauri v2 tối thiểu cho cửa sổ chính (`core:default`, `core:window:allow-*` phục vụ titlebar không viền). |

---

#### 2.2.2. Tầng Lõi Rust & Headless Server — `crates/omni-core/` (19 tệp) & `crates/omni-server/` (2 tệp)

| Tệp | Dòng / Kích thước | Vai trò kỹ thuật & API cốt lõi |
| :--- | :--- | :--- |
| `crates/omni-core/Cargo.toml` | 44 dòng / 1,346 B | Phụ thuộc `tokio`, `serde_json`, `portable-pty`, `ignore`, `notify`, `lsp-types`, `sysinfo`, `libloading`, `windows-sys`, `base64`, `urlencoding`, `dirs`. |
| `crates/omni-core/src/lib.rs` | 352 dòng / 15,854 B | `struct Core` trung tâm giữ 14 subsystem (`layout`, `injection`, `settings`, `fs`, `search`, `pty`, `runner`, `lsp`, `git`, `kernels`, `viewer`, `native`, `harness`, `watchdog`, `emitter`). Triển khai `Core::boot()`, `Core::open_workspace()`, `Core::terminal_env()`, `Core::themes()`, `Core::import_theme()`, `Core::dispatch()` và `Core::shutdown()`. |
| `crates/omni-core/src/env_injector.rs` | 403 dòng / 18,174 B | `Layout::discover()` nhận diện 8 toolchain trong `toolchains/` và thư mục `data/`; `inject()` tiêm 35+ biến môi trường cô lập, tẩy 5 biến Python host; `leak_check()` kiểm tra mọi biến rò rỉ về `%USERPROFILE%`; `tool_report()` báo cáo binary & version từng công cụ. |
| `crates/omni-core/src/proc.rs` | 290 dòng / 10,899 B | `kill_children_on_exit()` tạo Windows Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`); `no_window()` gắn `CREATE_NO_WINDOW`; `resolve_tool()` tìm binary ưu tiên trong `toolchains/` trước rồi mới fallback theo `Settings`. |
| `crates/omni-core/src/pty.rs` | 456 dòng / 19,012 B | `PtyManager` dựa trên `portable-pty`. Xuất `pty.shells`, `pty.spawn`, `pty.write`, `pty.resize`, `pty.kill`, `pty.list`. `build_command()` gọi `cmd.env_clear()` và bơm `omni-shell-init.ps1` cho PowerShell 7; phát sự kiện `pty.data` (UTF-8 buffered) & `pty.exit`. |
| `crates/omni-core/src/runner.rs` | 623 dòng / 29,156 B | Thực thi `run.start` (biên dịch log qua Output + mở PTY tương tác), `run.tests` (biên dịch 1 lần, chạy hàng loạt test case đo `timeMs` & `memoryKb`, chấm verdict `AC`/`WA`/`TLE`/`RE`/`OK`), `run.cancel`. |
| `crates/omni-core/src/lsp_manager.rs` | 760 dòng / 32,588 B | Quản lý 4 LSP chuẩn (`clangd`, `rust-analyzer`, `gopls`, `pyright`). Giao tiếp LSP `Content-Length` JSON-RPC framing, auto-sleep sau `300s`, phát lại `didOpen` khi wake, crash-loop guard (4 lỗi/2 phút), phát `lsp.status` & `lsp.message`. |
| `crates/omni-core/src/kernel.rs` | 372 dòng / 16,702 B | `KernelManager` quản lý các tiến trình `bin/py-kernel.py` theo từng file `.ipynb` với `MPLBACKEND=Agg`, xử lý `kernel.start/list/execute/interrupt/page/variables/shutdown`, phát `kernel.msg` & `kernel.exit`. |
| `crates/omni-core/src/watchdog.rs` | 234 dòng / 9,961 B | Quét process tree bằng `sysinfo` mỗi 2 giây. `SOFT_LIMIT_MB = 4200` (gọi `lsp.sleep_lru`, cooldown 8s), `HARD_LIMIT_MB = 5000` (cảnh báo `watchdog.alert`), phát `watchdog.stats`. |
| `crates/omni-core/src/native.rs` | 514 dòng / 19,874 B | Nạp động `bin/core-native.dll` qua `libloading` với fallback thuần Rust an toàn nếu DLL vắng mặt. Bọc `diff_lines()`, `outline()`, và `BigIndex` cho `viewer.rs`. |
| `crates/omni-core/src/viewer.rs` | 392 dòng / 19,071 B | Quản lý bảng phân trang tệp dữ liệu lớn (CSV/JSONL/Log trăm MB–đa GB) qua `viewer.open/rows/search/close`, tận dụng `omni_index_*` của C++. |
| `crates/omni-core/src/harness.rs` | 296 dòng / 12,225 B | Chọn cổng loopback rảnh (mặc định `4321`), sinh session token ngẫu nhiên `OMNI_HARNESS_TOKEN`, khởi chạy `bin/harness-daemon.exe --exit-on-stdin-close`, đồng bộ `/internal/workspace` và thu thập trạng thái `/healthz` (`harness.status`). |
| `crates/omni-core/src/fs.rs` | 394 dòng / 16,379 B | Thao tác tệp workspace (`fs.roots/list/stat/read/readBinary/write/create/mkdir/rename/delete`), theo dõi thay đổi thư mục qua `notify` (lọc bỏ `.git`, `target`, `node_modules`) và phát `fs.changed`. |
| `crates/omni-core/src/git.rs` | 745 dòng / 35,212 B | Giao diện Git đầy đủ (`git.status/diff/stage/unstage/commit/discard/log/show/fileAt/undo/init/sync/branches/checkout/branch.create/branch.delete/remote.set/pendingPatch`), hỗ trợ Time Machine xem lại lịch sử file. |
| `crates/omni-core/src/search.rs` | 465 dòng / 19,759 B | Tìm kiếm file (`search.files`) và nội dung toàn văn (`search.text`, `search.cancel`) bằng crate `ignore` tôn trọng `.gitignore`, stream kết quả qua `search.result` & `search.done`. |
| `crates/omni-core/src/settings.rs` | 169 dòng / 6,206 B | Lưu/đọc cấu hình (`settings.get/set`) tại `data/config/settings.json` và trạng thái phiên (`state.get/set`) tại `data/config/state.json` (merge đệ quy theo object). |
| `crates/omni-core/src/throttle.rs` | 186 dòng / 6,726 B | Bộ điều tiết luồng đầu ra 60 fps (`MAX_LINES_PER_BURST = 2000`, ghép batch UTF-8) ngăn chặn script in 300.000 dòng làm đơ WebView2. |
| `crates/omni-core/src/events.rs` & `rpc.rs` | 112 dòng / 3,726 B | Định nghĩa trait `EventSink`, `EventEmitter`, `RpcError` và helper parse tham số JSON-RPC. |
| `crates/omni-server/src/main.rs` | 243 dòng / 10,932 B | Binary `omni-server.exe`: server `axum` lắng nghe `127.0.0.1:1420` (tùy chọn `--host`, `--port`, `--workspace`, `--open`, `--no-auth`, `--portable`), phục vụ `dist/`, WebSocket `/core`, WS proxy `/harness/ws`, `/asset?path=`, `/bootstrap.json`. |

---

#### 2.2.3. Tầng Tăng tốc C++17 Native FFI — `native/` (8 tệp) -> `bin/core-native.dll`

| Tệp | Dòng / Kích thước | Vai trò kỹ thuật & Thuật toán |
| :--- | :--- | :--- |
| `native/CMakeLists.txt` | 88 dòng / 4,317 B | Cấu hình C++17 (`-static -static-libgcc -static-libstdc++` trên MinGW), tùy chọn `-DOMNI_WITH_TREESITTER=ON` nạp `tree-sitter v0.25.3` và 6 grammar (`c`, `cpp`, `rust`, `go`, `python`, `json`). |
| `native/include/core_native.h` | 91 dòng / 3,969 B | Hợp đồng **C ABI v1**: `omni_version`, `omni_abi`, `omni_diff_lines`, `omni_diff_free`, `omni_index_open/close/count/bytes/offsets/search`, `omni_ts_available/outline/free`. |
| `native/include/core_native_v2.h` | 35 dòng / 1,479 B | Hợp đồng **C ABI v2** cho AI Agent & CodeMirror Diff: `omni_diff_json_hunks`, `omni_fast_grep`, `omni_free_string`, `omni_v2_free`. |
| `native/src/diff.cpp` | 169 dòng / 7,181 B | Thuật toán **Myers O(ND)** không gian tuyến tính so khớp từng dòng UTF-8, xuất chuỗi `OmniDiffOp` (`EQUAL`/`DELETE`/`INSERT`) với tốc độ C++. |
| `native/src/index.cpp` | 192 dòng / 7,108 B | Lập chỉ mục **Memory-Mapped Sparse Record Index** (`CreateFileMapping` trên Windows / `mmap` trên POSIX) cho mode `OMNI_INDEX_LINES` (JSONL/TSV/Log) và `OMNI_INDEX_CSV` (RFC 4180 xử lý xuống dòng trong ngoặc kép), đọc & tìm kiếm ngẫu nhiên trên file hàng GB với RAM gần như cố định. |
| `native/src/ts_bridge.cpp` | 165 dòng / 6,789 B | Cầu nối AST **Tree-sitter** trả mảng JSON symbol `{kind, name, line, endLine, depth}` cho bảng Outline của Editor. |
| `native/src/fast_search.cpp` | 448 dòng / 14,991 B | Triển khai `omni_diff_json_hunks` (xuất trực tiếp unified diff hunks JSON cho thẻ `ToolActionCard`) và `omni_fast_grep` đa luồng quét workspace bỏ qua tự động `.git`, `node_modules`, `target`, `dist-portable`, `toolchains`, `datasets`. |
| `native/tests/native_tests.cpp` | 273 dòng / 12,537 B | Bộ unit test C++ kiểm thử Myers diff, CSV multiline quoting, tìm kiếm index và Fast Grep. |

---

#### 2.2.4. Tầng Dịch vụ Go Agent Harness — `harness/` (48 tệp) -> `bin/harness-daemon.exe`

| Nhóm / Tệp | Dòng / Kích thước | Vai trò kỹ thuật & Chức năng chính |
| :--- | :--- | :--- |
| `harness/go.mod` | 21 dòng / 618 B | Module `omniide/harness` (`go 1.23.0`), chỉ dùng 2 phụ thuộc ngoài gọn nhẹ: `github.com/coder/websocket v1.8.13` và `modernc.org/sqlite v1.37.0` (SQLite thuần Go không cần CGO). |
| `harness/cmd/harness-daemon/main.go` | 472 dòng / 15,842 B | Điểm vào `harness-daemon`: hỗ trợ chế độ `--mcp-stdio` và daemon HTTP/WS; khởi tạo `Vault`, `Store` (`data/state.db`), `Pool`, `MCP Hub`, `Router`, `v2Runtime`; đăng ký 8 core routes & 20 WS JSON-RPC methods; giám sát `stdin` (`--exit-on-stdin-close`) tự tắt khi Rust Core đóng. |
| `harness/cmd/harness-daemon/v2_routes.go` | 1,582 dòng / 48,065 B | `v2Runtime` đăng ký **38 HTTP/SSE endpoint** dưới `/api/*` (Auth, Antigravity `agy`, Agent Chat SSE, Sessions, Permissions, Myers Diff Preview/Apply, Grep, Single Runner, Live Server, Cloudflare/VPS Simulators, RAM Guard, Wallpaper Theme, DevSecOps CDP/Audit, MCP Presets). |
| `harness/internal/agent/acp_daemon.go` | 1,381 dòng / 35,963 B | `ACPPool` & `ACPWorker`: giữ tiến trình `agy.exe acp --stdio` bền vững theo `project_root`, bắt tay JSON-RPC `initialize` -> `session/new` hoặc `session/load` -> `session/set_model` -> `session/prompt`, stream `session/update` (suy nghĩ, văn bản, tool call, diff), và xử lý reverse-RPC `session/request_permission`. |
| `harness/internal/agent/agy_cli.go` | 2,225 dòng / 60,987 B | Wrapper chuẩn xác cho `agy.exe v1.5.18`: `ResolveAgyBinary`, `AgyIsolatedEnv`, `StartAgyAuth` (chạy `agy acp --login`, bắt OAuth URL `https://accounts.google.com/...`), `SubmitAgyManualCallback` (nạp `code` / callback URL vào stdin `agy`), `GetModelsAndUsage` (cache thông minh + live `/usage` & `/model` parse `Gemini Models` và `Claude and GPT models`), `SelectModel`, `Logout`. |
| `harness/internal/agent/antigravity.go` | 1,459 dòng / 40,740 B | Quản lý `auth.enc` (AES-GCM), hồ sơ tài khoản `auth_state.json`, Fallback Gemini API Key, cơ chế client HTTP SSE khi chạy chế độ API Key thay cho ACP. |
| `harness/internal/agent/auth_state.go` | 313 dòng / 8,486 B | Đọc/ghi `data/config/auth_state.json`, hàm `DeriveGivenName` trích xuất tên gọi thân thiện (ví dụ `"Welcome back, Tuan..."`), quản lý trạng thái `authMode` (`none` / `agy_cli` / `api_key`). |
| `harness/internal/agent/provider.go` & `session.go` | 507 dòng / 15,549 B | `AntigravityProvider`, `Orchestrator` điều phối hội thoại fallback API Key, định nghĩa cấu trúc `StreamEvent` & `ContextChip`, `ExpandPrompt` nhúng nội dung chip `@` vào prompt. |
| `harness/internal/agent/session_store.go` | 365 dòng / 10,241 B | Lưu trữ lịch sử chat độc lập theo từng project tại `<project_root>/.omni/sessions/*.json`, tự động tạo & ghi `.omni/` vào `.gitignore`. |
| `harness/internal/auth/auth.go` | 111 dòng / 3,463 B | Middleware xác thực `X-Omni-Token` / `Authorization: Bearer` (so khớp constant-time `subtle.ConstantTimeCompare`), kiểm tra Origin loopback hợp lệ chống tấn công cross-origin. |
| `harness/internal/devsecops/` (`cdp_bridge.go`, `sec_audit.go`) | 634 dòng / 17,274 B | `CdpBridge` (kết nối WebSocket tới WebView2 `--remote-debugging-port=9222`, bật `Runtime`/`Network`/`DOM`, bắt console/network) và `SecAuditLoop` (pipeline Red-Team kiểm tra Security Header, CORS wildcard + credentials, Reflected XSS, SQLi error leaks). |
| `harness/internal/hosting/` (`cloudflare_sim.go`, `vps_sim.go`) | 729 dòng / 19,435 B | `CloudflareSimulator` (Worker loopback + D1 SQLite WAL thật tại `data/sim/d1/*.sqlite` qua `modernc.org/sqlite`) và `VpsSimulator` (`net/http/httputil` ReverseProxy + Unit Supervisor kiểu systemd có auto-restart & log file). |
| `harness/internal/keys/` (`vault.go`, `pool.go`) | 640 dòng / 17,067 B | Mã hóa AES-GCM khóa API & secret vào `data/config/keys.enc`; `Pool` xoay vòng key thông minh theo RPM/TPM/RPD và cooldown khi gặp HTTP 429. |
| `harness/internal/mcp/` (`hub.go`, `builtin.go`, `connectors.go`, `http.go`, `server.go`, `stdio.go`, `types.go`, `proc_*.go`) | 2,198 dòng / 64,257 B | Central MCP Multiplexer hỗ trợ tool nội bộ (`filesystem`, `terminal` cần xác nhận, `web`), HTTP MCP, Stdio MCP server ngoài, 4 preset connector (`cloudflare`, `google_drive`, `github`, `cdp_devtools`) và `--mcp-stdio` bridge. |
| `harness/internal/procutil/procutil_windows.go` | 36 dòng / 864 B | `HideWindow(cmd)` gắn `&syscall.SysProcAttr{HideWindow: true, CreationFlags: 0x08000000}` (`CREATE_NO_WINDOW`) trên mọi lệnh con Go để triệt tiêu 100% hiện tượng nháy cửa sổ CMD/PowerShell. |
| `harness/internal/router/` (`router.go`, `drivers.go`, `proxy.go`) | 1,184 dòng / 37,614 B | Smart Router kết nối Gemini, Anthropic, OpenAI và Ollama local; phơi `/router/<provider>/`, `/v1/chat/completions`, `/v1/messages` cho CLI ngoài dùng chung key pool. |
| `harness/internal/runner/` (`single_runner.go`, `live_server.go`) | 1,233 dòng / 36,900 B | `SingleRunner` thực thi đơn tệp không cấu hình (dọn file tạm trong `data/temp_build`); `LiveServerManager` phục vụ Static HTML auto-reload (`/__omni_live_sse`) và React TSX/Vite dev proxy + transpile TypeScript on-the-fly. |
| `harness/internal/skills/loader.go`, `store/store.go`, `supervisor/ram_guard.go`, `tools/executor.go`, `ws/ws.go` | 1,499 dòng / 41,663 B | Nạp skills `data/skills/*.md`; SQLite `data/state.db`; giám sát RAM Win32 mỗi 3s; `Executor` tích hợp `LazyDLL` gọi `core-native.dll`; WebSocket server đa client. |

---

#### 2.2.5. Tầng Kernel Python & Giao diện React — `kernel/` & Toàn bộ 53 Tệp `src/`

- **`kernel/py-kernel.py`** (`275 dòng / 11,326 B`): Persistent Python 3.12 Micro-Kernel giao tiếp qua JSON-lines `stdin`/`stdout` (được đồng bộ vào `bin/py-kernel.py`), đi kèm bộ unit test `kernel/test_kernel.py` (`139 dòng / 6,014 B`).
- **Toàn bộ 53 tệp Frontend React 19 + TypeScript (`src/`, tổng `~0.45 MB`)**:

| Phân hệ | Tệp mã nguồn | Dòng / Kích thước | Vai trò kỹ thuật & Thành phần xử lý |
| :--- | :--- | :---: | :--- |
| **Điểm vào & Giao diện gốc** | `src/main.tsx` | 13 / 353 B | Mount React 19 root, nạp CSS & Fontsource `JetBrains Mono` |
| | `src/App.tsx` | 317 / 13,327 B | Bộ khung bố cục chính Vibe Glass, đăng ký sự kiện Core (`omni://event`) & phím tắt toàn cục |
| | `src/index.css` | 452 / 9,183 B | Hệ thống biến CSS kính mờ (`--glass-blur`, `--accent`), Tailwind v4 utilities & scrollbar |
| | `src/assets/omni-logo.svg` | 28 / 1,840 B | Vector biểu trưng nhận diện OmniIDE |
| **Lõi điều phối (`src/lib/`)** | `src/lib/core.ts` | 159 / 5,648 B | Cầu nối đa hình 2 chiều: Tauri `invoke('rpc')` khi chạy Desktop, WebSocket `/core` khi chạy `omni-server` |
| | `src/lib/v2Api.ts` | 144 / 4,082 B | HTTP/SSE client giao tiếp Go `harness-daemon`, tự gắn header `X-Omni-Token` |
| | `src/lib/v2Types.ts` | 281 / 6,085 B | Đầy đủ interface TypeScript cho Auth, ACP, Usage, Runner, Live Server, Simulators, CDP, RAM Guard |
| | `src/lib/store.ts` | 288 / 9,802 B | Zustand global store (tabs, workspace, terminals, run state, output, `DEFAULT_SETTINGS`) |
| | `src/lib/docs.ts` | 165 / 5,333 B | Đọc, theo dõi thay đổi chưa lưu (`dirty`), lưu một hoặc tất cả tài liệu (`saveDoc`, `saveAll`) |
| | `src/lib/lsp.ts` | 333 / 13,161 B | LSP adapter cho CodeMirror 6 (`didOpen`, `didChange`, autocomplete, hover, `Ctrl+Click` definition) |
| | `src/lib/run.ts` | 91 / 4,408 B | Điều phối `F5` (`runActive`, `runFile`, `cancelRun`) & event bus `onMood` cho `StatusPet` |
| | `src/lib/harness.ts` | 115 / 3,870 B | Client WebSocket `/ws` JSON-RPC cho Key Pool, Providers, MCP Registry & Commit AI |
| | `src/lib/cmSetup.ts` | 143 / 8,546 B | Khởi tạo extension CodeMirror 6 (themes kính trong suốt, indent, search, lint, bracket matching) |
| | `src/lib/lang.ts` | 184 / 7,664 B | Nhận diện ngôn ngữ lập trình (20+ phần mở rộng) & phân loại viewer chuyên biệt |
| | `src/lib/markdown.ts` | 56 / 2,059 B | Biên dịch Markdown GFM + toán học KaTeX + lọc XSS qua DOMPurify |
| | `src/lib/editBlocks.ts` | 146 / 5,241 B | Bóc tách khối code/diff từ phản hồi LLM & tính toán áp dụng thay đổi vào buffer |
| | `src/lib/util.ts` | 85 / 3,145 B | Tiện ích `cx`, `uid`, `relPath`, hook `useCoreEvent` |
| **Thanh tiêu đề & Topbar** | `src/components/TitleBar.tsx` | 141 / 5,590 B | Thanh tiêu đề cửa sổ không viền, chọn Workspace, nút Quick Open (`Ctrl+P`), điều khiển panel |
| | `src/components/TopBar/UniversalRunBar.tsx` | 213 / 7,422 B | Bộ chọn ngôn ngữ chạy nhanh + nút Run/Stop (`F5`) + bộ chọn Static/React-Vite + nút Live |
| | `src/components/TopBar/ResourceGuardPill.tsx` | 83 / 2,545 B | Poll `GET /api/system/ram` (3.5s), hiển thị `totalRssMb / 5000 MB`, nút tia sáng Reap Idle RAM |
| **Khung Sidebar & Code** | `src/components/ActivityBar.tsx` | 83 / 3,514 B | Thanh icon chuyển Explorer (`Ctrl+Shift+E`), Search (`Ctrl+Shift+F`), Git (`Ctrl+Shift+G`), Settings |
| | `src/components/ExplorerPanel.tsx` | 289 / 10,962 B | Cây thư mục project thời gian thực (`fs.changed`), Show dotfiles, tạo/đổi tên/xóa file |
| | `src/components/FolderPickerModal.tsx` | 148 / 5,524 B | Hộp thoại duyệt thư mục toàn hệ thống qua `fs.roots` & `fs.list` (`Switch folder...`) |
| | `src/components/SearchPanel.tsx` | 224 / 8,272 B | Tìm kiếm toàn văn đa luồng qua `search.text` & stream kết quả |
| | `src/components/GitPanel.tsx` | 576 / 22,343 B | Stage/Unstage, Commit (`Ctrl+Enter`), AI Commit Message, nhánh, Sync & Time Machine (`git.fileAt`) |
| | `src/components/OutlinePanel.tsx` | 126 / 5,062 B | Hiển thị cây hàm/class/struct AST từ C++ Tree-sitter (`omni_ts_outline`) |
| | `src/components/TabBar.tsx` | 88 / 3,251 B | Quản lý đa tab code, notebook, markdown, table, live preview |
| | `src/components/CodeEditor.tsx` | 111 / 5,275 B | Vỏ bọc bộ soạn thảo điều phối theo loại tab |
| | `src/components/Editor/CodeMirrorEditor.tsx` | 140 / 4,844 B | Component React nhúng thực thể `EditorView` của CodeMirror 6 + LSP binding |
| | `src/components/DiffView.tsx` | 159 / 6,942 B | Giao diện so sánh 2 phiên bản trực quan (dùng cho Git & AI Diff) |
| | `src/components/WelcomeView.tsx` | 126 / 5,767 B | Màn hình chào khi chưa mở tệp nào với phím tắt gợi ý |
| | `src/components/QuickOpen.tsx` | 116 / 4,064 B | Hộp thoại mở nhanh tệp (`Ctrl+P`) sử dụng `search.files` |
| **Terminal, Judge & Status** | `src/components/BottomPanel.tsx` | 270 / 12,113 B | Chứa tab `Terminal`, `Tests` (Competitive Programming Judge `AC/WA/TLE/RE`) và `Output` |
| | `src/components/TerminalPanel.tsx` | 226 / 9,147 B | Multi-session `xterm.js` + `FitAddon` nối PTY PowerShell/Bash/CMD, xử lý `Ctrl+C` thông minh |
| | `src/components/StatusBar.tsx` | 160 / 6,166 B | Nhánh Git, 4 pill LSP bật/ngủ tức thì, vị trí dòng/cột, RAM & linh vật `StatusPet` |
| | `src/components/CanvasFxOverlay.tsx` | 174 / 5,726 B | Hiệu ứng đồ họa Canvas nhẹ (`trailMode: polygon-mesh`) không ảnh hưởng hiệu năng gõ |
| | `src/components/Toasts.tsx` & `McpConfirmModal.tsx` | 94 / 3,612 B | Hệ thống thông báo Toast nổi & hộp thoại phê duyệt công cụ MCP (`mcp.confirm`) |
| **Antigravity Agent Dock** | `src/components/AgentDock.tsx` | 489 / 19,811 B | Vỏ quản lý tab giữa Antigravity Agent và Router/MCP Legacy |
| | `src/components/AgentDock/AgentPanel.tsx` | 1,714 / 65,831 B | Unified 16px Glass Composer, `@` mentions, `/` slash commands, Live Timeline, Allow/Deny, Session Store |
| | `src/components/AgentDock/ModelSelector.tsx` | 388 / 14,831 B | Dropdown chọn Model, 4 mức Reasoning Effort (`Low`..`XHigh`), modal `View Usage` 5h/Weekly |
| | `src/components/AgentDock/ThinkingCard.tsx` | 72 / 2,651 B | Thẻ hiển thị luồng suy luận nội tâm (`Thinking...` -> `Thought for Xs`) |
| | `src/components/AgentDock/ToolActionCard.tsx` | 247 / 9,282 B | Thẻ hành động công cụ (`Read`, `Grep`, `Edit +N -M`, `Terminal`) kèm diff viewer rút gọn |
| | `src/components/AgentDock/ContextChips.tsx` | 60 / 2,066 B | Hiển thị và gỡ các chip ngữ cảnh `@Selection`, `@Terminal`, `@DevTools`, `@<file>` |
| **Preview, Settings & Viewers** | `src/components/Preview/LivePreviewPane.tsx` | 245 / 8,616 B | Khung nhúng Web Live Preview, thanh địa chỉ & kiểm tra trạng thái SSE reload |
| | `src/components/Preview/HostingSimulator.tsx` | 175 / 6,779 B | Giao diện quản lý Cloudflare Workers + D1 SQLite & VPS Units + DevSecOps Audit |
| | `src/components/SettingsView.tsx` | 553 / 26,078 B | Cửa sổ Settings Hub 4 tab (`Vibe Glass & FX`, `Antigravity & MCP`, `Editor, Runner & LSP`, `RAM & Zero-Leak Audit`) |
| | `src/components/Settings/OAuthMcpHub.tsx` | 384 / 14,630 B | Giao diện xác thực `agy` CLI, Fallback API Key, 4 Preset Connectors & Key Pool |
| | `src/components/Settings/ThemeWallpaper.tsx` | 122 / 4,129 B | Thư viện chọn/nhập ảnh và video nền vào `data/themes/` |
| | `src/components/viewers/NotebookViewer.tsx` | 701 / 27,577 B | Trình biên tập & thực thi `.ipynb` trên Micro-Kernel `py-kernel.py`, phân trang bảng & biến |
| | `src/components/viewers/TableViewer.tsx` | 249 / 11,304 B | Trình xem & tìm kiếm tệp CSV/JSONL hàng GB qua C++ `omni_index_*` |
| | `src/components/viewers/AudioViewer.tsx` | 183 / 5,969 B | Trình phát audio trực quan hóa dạng sóng bằng `wavesurfer.js` |
| | `src/components/viewers/Viewers.tsx` | 239 / 9,920 B | Xem Markdown/KaTeX, PDF (`pdfjs-dist`), hình ảnh & video trong workspace |

---

#### 2.2.6. Hệ thống Script, Cấu hình & Dữ liệu — `scripts/` & `data/`

| Tệp | Vai trò |
| :--- | :--- |
| `scripts/install-toolchains.ps1` (580 dòng) | Bootstrap tự động 8 toolchain + WebView2 Fixed Runtime vào `toolchains/` & `runtime/` với 0 byte rò rỉ ra ổ `C:`. |
| `scripts/build-all.ps1` (264 dòng) | Biên dịch tuần tự 5 tầng (C++17 DLL -> Python Kernel -> Go Daemon -> React dist -> Rust Server & Tauri Desktop) kèm kiểm tra PE x64 (`0x8664`) cho `WebView2Loader.dll`. |
| `scripts/verify-zero-leak.ps1` (201 dòng) | Kiểm toán Zero-C-Leak & RAM: snapshot trước/sau các thư mục `C:\Users\*`, khởi chạy `omni-server --no-auth` kiểm tra `/core` `env.report` & `app.memory`. |
| `scripts/verify-e2e-v2.ps1` (307 dòng) | Kiểm thử end-to-end tầng v2 HTTP/SSE của `harness-daemon`: Single Runner, Live Server, CF Worker + D1, VPS Proxy, Wallpaper, RAM Guard. |
| `scripts/package-portable.ps1` (260 dòng) | Đóng gói sạch sẽ sang `dist-portable/OmniIDE` (hoặc tạo `.zip` / `.exe` tự giải nén bằng `sfx_stub.cpp`), loại bỏ cache cá nhân và khóa nhạy cảm. |
| `data/config/gitconfig` | Cấu hình Git portable toàn cục (`autocrlf = input`, `longpaths = true`, `defaultBranch = main`, `pull.rebase = true`). |
| `data/config/mcp_registry.json` | Danh mục MCP server mặc định (`filesystem`, `terminal` xác nhận tay, `web`, `cloudflare` HTTP, `gcp` stdio). |
| `data/config/providers.json` | Danh mục fallback API providers (`gemini`, `anthropic`, `openai`, `gemma-local` Ollama). |
| `data/skills/00_omniide_core.md` | Quy tắc cốt lõi nạp vào agent (Zero-C-Leak, ưu tiên `toolchains/`, trần RAM <= 5.0 GB, dọn `temp_build/`). |

---

#### 2.2.7. Hợp đồng C ABI Đầy đủ của `bin/core-native.dll` (`core_native.h` & `core_native_v2.h`)

Thư viện `bin/core-native.dll` (`3,337,991 B`) xuất thuần **C ABI** (`extern "C"`, không ném C++ exception hay truyền `std::string` qua ranh giới DLL) để cả Rust (`libloading` trong `crates/omni-core/src/native.rs`) lẫn Go (`syscall.NewLazyDLL` trong `harness/internal/tools/executor.go`) gọi trực tiếp. Nếu DLL bị xóa hoặc không nạp được, cả Rust Core và Go Harness tự động hạ cấp êm ái xuống thuật toán thuần Rust/Go tương ứng.

```c
/* ── Phiên bản & Kiểm tra tương thích (native/include/core_native.h) ── */
OMNI_API const char* omni_version(void);  /* Trả về "0.1.0" */
OMNI_API uint32_t    omni_abi(void);      /* Trả về 1 */

/* ── ABI v1: Myers O(ND) Line Diff ── */
enum { OMNI_DIFF_EQUAL = 0, OMNI_DIFF_DELETE = 1, OMNI_DIFF_INSERT = 2 };
typedef struct OmniDiffOp {
    uint32_t kind;    /* OMNI_DIFF_* */
    uint32_t a_start; /* Chỉ số dòng 0-based trong chuỗi cũ */
    uint32_t b_start; /* Chỉ số dòng 0-based trong chuỗi mới */
    uint32_t len;     /* Số dòng liên tiếp của block */
} OmniDiffOp;
OMNI_API int32_t omni_diff_lines(const char* a, size_t a_len, const char* b, size_t b_len,
                                 OmniDiffOp** out_ops, size_t* out_count);
OMNI_API void    omni_diff_free(OmniDiffOp* ops);

/* ── ABI v1: Memory-Mapped Sparse Index (Mở & tìm kiếm file CSV/JSONL đa GB) ── */
enum { OMNI_INDEX_LINES = 0, OMNI_INDEX_CSV = 1 };
typedef struct OmniIndex OmniIndex;
OMNI_API OmniIndex* omni_index_open(const char* utf8_path, int32_t mode);
OMNI_API void       omni_index_close(OmniIndex* index);
OMNI_API uint64_t   omni_index_count(const OmniIndex* index);
OMNI_API uint64_t   omni_index_bytes(const OmniIndex* index);
OMNI_API uint32_t   omni_index_offsets(const OmniIndex* index, uint64_t start, uint32_t count, uint64_t* out);
OMNI_API uint32_t   omni_index_search(const OmniIndex* index, const char* needle, size_t needle_len,
                                      int32_t ignore_case, uint64_t from, uint32_t max_hits, uint64_t* out);

/* ── ABI v1: Tree-sitter Outline Bridge (khi build với -DOMNI_WITH_TREESITTER=ON) ── */
OMNI_API int32_t omni_ts_available(void);
OMNI_API int32_t omni_ts_outline(const char* lang, const char* source, size_t len, char** out_json, size_t* out_len);
OMNI_API void    omni_ts_free(char* buffer);

/* ── ABI v2: Agentic Unified Diff JSON & Multithreaded Fast Grep (core_native_v2.h) ── */
OMNI_API int32_t omni_diff_json_hunks(const char* old_utf8, size_t old_len,
                                      const char* new_utf8, size_t new_len,
                                      char** out_json, size_t* out_len);
OMNI_API int32_t omni_fast_grep(const char* root_utf8, const char* pattern_utf8,
                                uint32_t max_hits, char** out_json, size_t* out_len);
OMNI_API void    omni_free_string(char* str);
OMNI_API void    omni_v2_free(char* buffer);
```

---

## CHƯƠNG 3: HỆ SINH THÁI 8 TOOLCHAIN & RUNTIME PORTABLE TÍCH HỢP

Toàn bộ bộ công cụ biên dịch, thông dịch, trình tìm kiếm, Git, shell tương tác, AI CLI và trình duyệt nhúng đều được đóng gói sẵn bên trong `toolchains/` và `runtime/` của bản phát hành portable `dist-portable/OmniIDE` (tổng cộng **75,670 tệp / 6.36 GB**), hoạt động **ngay lập tức** trên bất kỳ máy Windows x86_64 nào mà không cần cài đặt thêm phần mềm hệ thống.

### 3.1. Bảng Thông số Tổng hợp 8 Toolchain & WebView2 Runtime

| # | Thư mục tương đối | Hệ sinh thái | Số tệp | Dung lượng | Phiên bản chính xác | Binary / Lệnh chủ chốt | Biến môi trường cô lập |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| **1** | `toolchains/cpp` | C / C++20 + LSP + Debugger | `11,862` | `1,456.29 MB` | MinGW-W64 GCC `14.2.0`, GDB `15.2`, Clangd `19.1.1` | `g++.exe`, `gcc.exe`, `gdb.exe`, `clangd.exe` | Đứng đầu `PATH` (sau `pwsh`), cache build trong `data/temp_build` |
| **2** | `toolchains/rust` | Rust + Cargo + Rust-Analyzer | `225` | `1,080.72 MB` | `rustc 1.100.0`, `cargo 1.100.0`, `rust-analyzer 1.100.0` | `rustc.exe`, `cargo.exe`, `rust-analyzer.exe` (`x86_64-pc-windows-gnu`) | `RUSTUP_HOME=toolchains/rust/rustup`, `CARGO_HOME=data/caches/cargo` |
| **3** | `toolchains/go` | Go Compiler + Gopls LSP | `15,660` | `278.64 MB` | Go `1.27.4 windows/amd64`, `gopls v0.24.0` | `go.exe`, `gofmt.exe`, `gopls.exe` | `GOROOT=toolchains/go`, `GOPATH=data/caches/go`, `GOCACHE`, `GOMODCACHE`, `GOTELEMETRY=off`, `GOFLAGS=-buildvcs=false` |
| **4** | `toolchains/node` | Node.js + npm + TypeScript + Pyright | `7,463` | `121.82 MB` | Node `v22.23.5`, `npm`, `pyright-langserver.cmd` | `node.exe`, `npm.cmd`, `npx.cmd`, `pyright-langserver.cmd` | `NPM_CONFIG_CACHE=data/caches/npm`, `NPM_CONFIG_USERCONFIG=data/config/npmrc`, `NPM_CONFIG_UPDATE_NOTIFIER=false` |
| **5** | `toolchains/py312` | Python ML / DL / Data Science | `29,643` | `1,678.68 MB` | Python `3.12.16`, `pip 26.3`, `uv 0.13.9` (+ **60 gói**) | `python.exe`, `uv.exe`, `pip.cmd`, `pip3.cmd` | `UV_CACHE_DIR`, `UV_SYSTEM_PYTHON=1`, `PYTHONUSERBASE`, `PIP_CACHE_DIR`, `PYTHONNOUSERSITE=1`, `PYTHONPYCACHEPREFIX`, `PYTHONUTF8=1` |
| **6** | `toolchains/cli` | Antigravity AI CLI & Search/Archive | `7` | `245.19 MB` | `agy.exe v1.5.18`, `rg.exe 15.2.0` | `agy.exe`, `rg.exe`, `fd.exe`, `7z.exe`, `7za.exe`, `7zr.exe` | `--gemini-dir data/config/agy/.gemini`, `HOME`/`APPDATA`/`GEMINI_CLI_HOME`/`ANTIGRAVITY_HOME` vào `data/` |
| **7** | `toolchains/git` | Portable Git + GNU Bash & UNIX Utils | `9,622` | `388.19 MB` | Git `2.56.1.windows.1` + Bash/Tar/Zstd | `git.exe`, `bash.exe`, `sh.exe`, `tar.exe` | `GIT_CONFIG_GLOBAL=data/config/gitconfig`, `GIT_CONFIG_NOSYSTEM=1` |
| **8** | `toolchains/pwsh` | PowerShell 7 Core Portable | `810` | `256.03 MB` | PowerShell `7.7.0` | `pwsh.exe` (khởi tạo qua `bin/omni-shell-init.ps1`) | `PSModulePath=toolchains/pwsh/Modules`, `POWERSHELL_UPDATECHECK=Off`, `POWERSHELL_TELEMETRY_OPTOUT=1` |
| **RT** | `runtime/webview2` | Microsoft Edge WebView2 Fixed Runtime | `258` | `945.08 MB` | Fixed Runtime x64 + `WebView2Loader.dll` (`160,880 B`) | `msedgewebview2.exe`, `WebView2Loader.dll` | `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER`, `WEBVIEW2_USER_DATA_FOLDER=data/webview_profile` |

---

### 3.2. Chi tiết Kỹ thuật từng Toolchain Portable

#### 1. C / C++20 (`toolchains/cpp` — 11,862 tệp | 1,456.29 MB)
- Sử dụng bộ **MinGW-W64 GCC `14.2.0`** kiến trúc `x86_64-posix-seh` đi kèm **GDB `15.2`** và **Clangd `19.1.1`**.
- Tự động hỗ trợ chuẩn C++17 / C++20 (biên dịch `-std=c++20` hoặc `-std=c++17` tùy biến `settings.runner.cppStd`, bật tối ưu `-O2` khi chọn `buildMode: "release"` hoặc `-g -O0` khi `buildMode: "debug"`).
- `clangd.exe` được Rust `LspManager` khởi chạy với các cờ tiết kiệm RAM chuyên biệt: `--background-index=false --pch-storage=disk -j=2 --header-insertion=never --log=error`, giúp bộ nhớ của clangd chỉ ở mức nhẹ (~80–180 MB thay vì >800 MB với PCH trong RAM).

#### 2. Rust (`toolchains/rust` — 225 tệp | 1,080.72 MB)
- Đóng gói trọn vẹn `rustc 1.100.0`, `cargo 1.100.0` và `rust-analyzer 1.100.0` cho target **`x86_64-pc-windows-gnu`** — tức dùng chung MinGW linker từ `toolchains/cpp/bin`, hoàn toàn không đòi hỏi Visual Studio Build Tools hay Windows SDK gigabyte trên ổ `C:`.
- Biến `RUSTUP_HOME` khóa tại `toolchains/rust/rustup` (không đọc `%USERPROFILE%\.rustup`), còn `CARGO_HOME` khóa tại `data/caches/cargo` (crate registry, git cache và `cargo install` binaries nằm trọn trong vùng portable).
- Hỗ trợ chạy cả tệp `.rs` độc lập không cần `Cargo.toml` (qua `rustc` tại `single_runner.go` & `runner.rs`) lẫn dự án Cargo hoàn chỉnh.

#### 3. Go (`toolchains/go` — 15,660 tệp | 278.64 MB)
- Go `1.27.4` (`windows/amd64`) kèm Language Server **`gopls v0.24.0`**.
- Thiết lập cô lập `GOROOT=<OMNI_ROOT>/toolchains/go`, `GOPATH=<OMNI_ROOT>/data/caches/go`, `GOCACHE=<OMNI_ROOT>/data/caches/go-build`, `GOMODCACHE=<OMNI_ROOT>/data/caches/go/pkg/mod`.
- Chủ động tắt telemetry và tránh lỗi Git safe-directory khi chạy trên USB với `GOTELEMETRY=off` và `GOFLAGS=-buildvcs=false`.

#### 4. Node.js & TypeScript (`toolchains/node` — 7,463 tệp | 121.82 MB)
- **Node.js `v22.23.5`** hỗ trợ trực tiếp thực thi file `.ts` / `.mts` nhẹ thông qua cờ `--experimental-strip-types` hoặc `module.stripTypeScriptTypes`, cùng trình quản lý gói `npm` trỏ `NPM_CONFIG_CACHE` về `data/caches/npm`, `NPM_CONFIG_USERCONFIG` về `data/config/npmrc` và tắt thông báo cập nhật (`NPM_CONFIG_UPDATE_NOTIFIER=false`).
- Đóng gói kèm **`pyright-langserver.cmd`** phục vụ LSP cho Python và compiler `typescript.js` phục vụ transpile TSX/JSX trong Live Server (`live_server.go`).

#### 5. Python `3.12.16` Data Science & ML Edition (`toolchains/py312` — 29,643 tệp | 1,678.68 MB)
Đây là điểm mạnh nổi bật nhất của OmniIDE cho giới nghiên cứu AI/ML và Data Science:

- **Cơ chế `pip` Wrapper & `uv 0.13.9` tự cô lập**:
  Trong `toolchains/py312/Scripts/`, thay vì các tệp `.exe` chứa đường dẫn cứng (`hardcoded shebang`) tới máy người build ban đầu vốn dễ gãy khi di chuyển sang ổ đĩa/máy mới, OmniIDE cung cấp cặp script **`pip.cmd`** và **`pip3.cmd`**:
  ```bat
  @echo off
  "%~dp0..\python.exe" -m pip %*
  ```
  Nhờ `%~dp0`, dù thư mục OmniIDE nằm ở `E:\omniIDE`, `F:\Portable\OmniIDE` hay `D:\Lab\`, lệnh `pip install ...` trong Omni PowerShell luôn gọi đúng `python.exe` của bộ portable, không bao giờ gọi nhầm Python trên ổ `C:`. Đồng thời, bộ biến `PYTHONNOUSERSITE=1`, `PIP_CACHE_DIR=data/caches/pip`, `PYTHONUSERBASE=data/caches/pyuser`, `PYTHONPYCACHEPREFIX=data/caches/pycache`, `UV_CACHE_DIR=data/caches/uv`, `UV_TOOL_DIR=data/caches/uv/tools`, `UV_PYTHON_INSTALL_DIR=toolchains/py312/uv-pythons`, `UV_SYSTEM_PYTHON=1`, `PYTHONUTF8=1`, `PYTHONIOENCODING=utf-8` đảm bảo 100% lệnh `pip` và `uv pip install` cài đặt sạch sẽ, hỗ trợ Unicode trên Windows và không làm bẩn `C:\Users\*`.

- **Danh sách đầy đủ 100% 60 gói thư viện Python đã cài sẵn (đối chiếu từ `pip list --format=freeze` trong `toolchains/py312`)**:

| Nhóm chức năng | STT | Tên gói (`package`) | Phiên bản (`version`) | Vai trò trong OmniIDE |
| :--- | :---: | :--- | :---: | :--- |
| **Deep Learning & Tensor Architecture** | 1 | `torch` | `2.15.0+cpu` | Framework Deep Learning PyTorch tối ưu CPU đa nhân không cần driver CUDA nặng |
| | 2 | `torchvision` | `0.29.2+cpu` | Mô hình thị giác máy tính, dataset & phép biến đổi ảnh cho PyTorch |
| | 3 | `torchinfo` | `1.8.0` | Thống kê kiến trúc mạng neural, tham số và kích thước tensor (`summary(model)`) |
| | 4 | `einops` | `0.8.2` | Thao tác biến đổi chiều tensor ngữ nghĩa (`rearrange`, `reduce`, `repeat`) |
| **GBDT & Machine Learning Dạng bảng** | 5 | `lightgbm` | `4.7.0` | Huấn luyện Gradient Boosting tốc độ cao cho dữ liệu bảng & cuộc thi Kaggle |
| | 6 | `xgboost` | `3.4.1` | Extreme Gradient Boosting hiệu năng cao |
| | 7 | `catboost` | `1.2.10` | Gradient Boosting xử lý biến phân loại (categorical features) tự động |
| | 8 | `scikit-learn` | `1.9.1` | Thuật toán ML cổ điển, pipeline, cross-validation, preprocessing & metrics |
| | 9 | `sklearn-compat` | `0.1.6` | Lớp tương thích estimator giữa các phiên bản scikit-learn |
| | 10 | `imbalanced-learn` | `0.14.2` | Kỹ thuật cân bằng lớp mất cân xứng (`SMOTE`, undersampling, ensemble) |
| | 11 | `optuna` | `5.1.0` | Tối ưu siêu tham số (Hyperparameter Optimization) tự động |
| **Data Engineering & Scientific Computing** | 12 | `numpy` | `2.5.5` | Tính toán mảng đa chiều & đại số tuyến tính hiệu năng C |
| | 13 | `pandas` | `3.1.1` | Phân tích dữ liệu DataFrame (tích hợp phân trang ảo trong NotebookViewer) |
| | 14 | `polars` | `2.1.0` | DataFrame Engine viết bằng Rust, đa luồng Apache Arrow tốc độ siêu nhanh |
| | 15 | `polars-runtime-32` | `2.1.0` | Nhân thực thi native 32-bit/64-bit cho Polars |
| | 16 | `pyarrow` | `26.0.1` | Đọc/ghi định dạng Parquet, Feather, IPC và bộ nhớ columnar Apache Arrow |
| | 17 | `scipy` | `1.18.1` | Tính toán khoa học, tối ưu hóa, thống kê, tích phân & biến đổi tín hiệu |
| | 18 | `sympy` | `1.14.0` | Toán học ký hiệu (Symbolic Math, đạo hàm, tích phân giải tích) |
| | 19 | `mpmath` | `1.3.0` | Số học dấu phẩy động độ chính xác tùy ý (phụ thuộc của SymPy) |
| | 20 | `openpyxl` | `3.1.5` | Đọc và xuất tệp bảng tính Microsoft Excel `.xlsx` |
| | 21 | `et_xmlfile` | `2.0.0` | Ghi luồng XML bộ nhớ thấp cho `openpyxl` |
| | 22 | `narwhals` | `2.29.0` | Lớp tương thích thống nhất API giữa Pandas & Polars cho thư viện trực quan hóa |
| **Computer Vision & Visualization** | 23 | `opencv-python-headless` | `5.1.0.95` | Xử lý ảnh & thị giác máy tính OpenCV (headless không phụ thuộc GUI X11/Qt) |
| | 24 | `pillow` | `13.0.0` | Đọc, ghi, cắt ghép & lọc ảnh Python Imaging Library |
| | 25 | `matplotlib` | `3.11.2` | Vẽ biểu đồ khoa học 2D/3D (tích hợp backend `Agg` tự render PNG trong `.ipynb`) |
| | 26 | `seaborn` | `0.13.2` | Trực quan hóa thống kê cao cấp trên nền Matplotlib |
| | 27 | `plotly` | `7.2.0` | Biểu đồ tương tác HTML/WebGL (line, scatter, 3D surface, dashboard) |
| | 28 | `graphviz` | `0.21` | Xuất đồ thị có hướng, cây quyết định ML và sơ đồ kiến trúc |
| | 29 | `contourpy` | `1.4.0` | Tính đường đồng mức (contour) cho Matplotlib |
| | 30 | `cycler` | `0.12.1` | Chu kỳ thuộc tính màu/kiểu nét cho Matplotlib |
| | 31 | `fonttools` | `4.68.0` | Xử lý font chữ khi xuất biểu đồ vector/bitmap |
| | 32 | `kiwisolver` | `1.5.1` | Bộ giải ràng buộc Cassowary cho layout biểu đồ Matplotlib |
| | 33 | `pyparsing` | `3.3.3` | Phân tích cú pháp biểu thức toán học/LaTeX nhẹ trong Matplotlib |
| **Database, ORM, Graph & Pipeline** | 34 | `SQLAlchemy` | `2.1.9` | ORM & SQL Toolkit chuẩn công nghiệp kết nối SQLite/Postgres/MySQL |
| | 35 | `alembic` | `1.20.1` | Công cụ quản lý schema migration cho SQLAlchemy (hỗ trợ bởi Optuna RDB) |
| | 36 | `Mako` | `1.4.3` | Template engine cho file migration của Alembic |
| | 37 | `networkx` | `3.7` | Phân tích đồ thị, thuật toán đường đi ngắn nhất & mạng phức hợp |
| | 38 | `PyYAML` | `6.0.4` | Đọc/ghi cấu hình YAML cho pipeline ML và tham số mô hình |
| **HTTP, Templating & Serialization** | 39 | `requests` | `2.34.2` | Gọi HTTP API, tải dữ liệu & kiểm thử REST endpoint |
| | 40 | `urllib3` | `2.8.0` | HTTP connection pooling (nền của `requests`) |
| | 41 | `certifi` | `2026.11.20` | Kho chứng chỉ SSL gốc tự chứa portable cho HTTPS |
| | 42 | `charset-normalizer` | `3.5.2` | Phát hiện bảng mã ký tự tự động cho `requests` |
| | 43 | `idna` | `3.20` | Hỗ trợ tên miền quốc tế (IDNA) |
| | 44 | `Jinja2` | `3.1.6` | Template engine phục vụ render báo cáo HTML & bảng |
| | 45 | `MarkupSafe` | `3.0.3` | Bảo vệ thoát chuỗi HTML/XML an toàn cho Jinja2/Mako |
| | 46 | `cloudpickle` | `3.1.3` | Tuần tự hóa hàm Python & closure phức tạp cho tính toán phân tán |
| | 47 | `fsspec` | `2026.9.0` | Giao diện hệ thống tệp thống nhất (local/zip/http/cloud storage) |
| **Runtime, Threading, CLI & Packaging** | 48 | `pip` | `26.3` | Trình quản lý gói Python (chạy qua wrapper `pip.cmd`) |
| | 49 | `setuptools` | `84.2.1` | Đóng gói & dựng extension Python |
| | 50 | `joblib` | `1.6.0` | Chạy song song đa tiến trình/đa luồng & cache kết quả tính toán cho scikit-learn |
| | 51 | `threadpoolctl` | `3.8.0` | Giới hạn số luồng BLAS/OpenMP tránh quá tải CPU (giữ máy mát & mượt) |
| | 52 | `tqdm` | `4.70.1` | Thanh tiến trình cho vòng lặp huấn luyện & xử lý batch |
| | 53 | `colorama` | `0.4.6` | Hỗ trợ màu ANSI trên terminal Windows |
| | 54 | `colorlog` | `6.12.0` | Logger có màu theo cấp độ (dùng bởi Optuna & script ML) |
| | 55 | `filelock` | `4.2.4` | Khóa tệp an toàn đa tiến trình |
| | 56 | `packaging` | `26.3` | So sánh phiên bản PEP 440 và chuẩn hóa spec |
| | 57 | `python-dateutil` | `4.0.0` | Phân tích ngày giờ mở rộng cho Pandas & Matplotlib |
| | 58 | `six` | `1.17.0` | Tiện ích tương thích cho `python-dateutil` |
| | 59 | `typing_extensions` | `4.16.0` | Type hints hiện đại cho PyTorch 2.15 & Pydantic/Polars |
| | 60 | `tzdata` | `2026.6` | Cơ sở dữ liệu múi giờ IANA tích hợp sẵn (không lệ thuộc OS) |

#### 6. Antigravity & Search/Archive CLI (`toolchains/cli` — 7 tệp | 245.19 MB)
- **`agy.exe` (`245,461,240 B`, phiên bản `1.5.18` khai báo trong `agy.version.json`)**: Nhân Antigravity Agent chính thức của hệ thống. Go `harness-daemon` gọi nó ở chế độ `agy acp --disable-telemetry --gemini-dir <OMNI_ROOT>/data/config/agy/.gemini` với cửa sổ ẩn tuyệt đối (`HideWindow: true, CreationFlags: 0x08000000`).
- **`rg.exe` (`4,218,880 B` — Ripgrep)**: Tìm kiếm mã nguồn siêu tốc.
- **`fd.exe` (`4,163,584 B`)**: Quét cây tệp tôn trọng `.gitignore`.
- **`7z.exe`, `7za.exe`, `7zr.exe`**: Công cụ nén/giải nén dùng khi bootstrap toolchain hoặc đóng gói bản phát hành.

#### 7. Portable Git (`toolchains/git` — 9,622 tệp | 388.19 MB)
- Git `2.56.1.windows.1` đi kèm GNU `bash.exe`, `sh.exe`, `tar.exe`, `zstd`.
- Biến `GIT_CONFIG_GLOBAL` ép trỏ về `data/config/gitconfig` và `GIT_CONFIG_NOSYSTEM=1` để Git không đọc cấu hình toàn cục ở `C:\ProgramData\Git` hay `C:\Users\*\.gitconfig`.
- Lưu ý bảo mật trong `data/config/gitconfig`: mặc định bật `autocrlf = input`, `longpaths = true`, `init.defaultBranch = main`, `pull.rebase = true`; nếu bạn dùng HTTPS credential helper (`store --file ".../git-credentials"`), cần đổi đường dẫn hoặc dùng SSH key nếu đem USB dùng chung máy lạ.

#### 8. PowerShell 7 Portable (`toolchains/pwsh` — 810 tệp | 256.03 MB) & `omni-shell-init.ps1`
- Sử dụng **PowerShell `7.7.0`** thay cho Windows PowerShell 5.1 cũ kỹ.
- Mọi terminal PowerShell mở bên trong OmniIDE đều tự động thực thi **`bin/omni-shell-init.ps1`** (125 dòng):
  1. Xác định `$script:OmniRoot` tương đối từ vị trí `<OMNI_ROOT>\bin\omni-shell-init.ps1` (di chuyển sang bất kỳ ổ đĩa nào vẫn chạy đúng).
  2. Thiết lập đầy đủ các biến cô lập (`OMNI_ROOT`, `TEMP`, `HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `XDG_*`, `CARGO_HOME`, `RUSTUP_HOME`, `GOPATH`, `PIP_*`, `UV_*`, `NPM_*`, `GIT_*`, `PSModulePath`, `DOTNET_CLI_HOME`).
  3. Xóa khỏi phiên hiện tại các biến gây nhiễu từ Windows: `PYTHONPATH`, `PYTHONHOME`, `VIRTUAL_ENV`, `CONDA_PREFIX`, `PIP_CONFIG_FILE`.
  4. Kiểm tra thư mục làm việc hiện tại (`Get-Location`): nếu tồn tại `.venv\Scripts\python.exe`, tự động đặt `$env:VIRTUAL_ENV`, đưa `.venv\Scripts` lên đầu `PATH` và hiển thị prompt **`PS [Omni:.venv] <đường dẫn>>`**; nếu không có `.venv`, hiển thị prompt **`PS [Omni] <đường dẫn>>`**.
  5. Lưu lịch sử lệnh PSReadLine vào `data/caches/pwsh_history.txt` thay vì `C:\Users\*`.

#### 9. WebView2 Fixed Runtime (`runtime/webview2` — 258 tệp | 945.08 MB)
- Cung cấp nhân Edge Chromium độc lập (`Fixed Version`) kèm `WebView2Loader.dll` kiến trúc **x64 PE (`0x8664`, 160,880 B)** đặt ở cả thư mục gốc và `runtime/`.
- Nhờ có `runtime/webview2`, OmniIDE chạy được ngay trên Windows Server, Windows LTSC hoặc các máy đã gỡ Microsoft Edge mà không cần tải WebView2 Evergreen từ Internet, đồng thời bật sẵn cổng gỡ lỗi `--remote-debugging-port=9222` cho DevSecOps CDP Bridge.

---

### 3.3. Giải phẫu Hook `bin/omni-shell-init.ps1`, Cấu hình `gitconfig` & Bộ lệnh Kiểm chứng 8 Toolchain

Mỗi phiên **Omni PowerShell** mở trong IDE tự động nạp **`bin/omni-shell-init.ps1`** (125 dòng) trước khi hiện dấu nhắc lệnh, đảm bảo mọi lệnh lập trình viên gõ tay (`python`, `pip`, `uv`, `cargo`, `go`, `g++`, `node`, `git`, `agy`) luôn chạy đúng môi trường portable:

```powershell
# Trích lược cơ chế cốt lõi của bin/omni-shell-init.ps1
$script:OmniRoot = [System.IO.Path]::GetFullPath((Split-Path -Parent $PSScriptRoot))
$tc       = Join-Path $script:OmniRoot 'toolchains'
$dataDir  = Join-Path $script:OmniRoot 'data'
$caches   = Join-Path $dataDir 'caches'
$configDir = Join-Path $dataDir 'config'
$profileDir = Join-Path $configDir 'profile'

# 1. Khóa toàn bộ biến OS, XDG và Toolchain cache vào <OMNI_ROOT>\data\
$env:OMNI_ROOT       = $script:OmniRoot
$env:HOME            = $configDir
$env:USERPROFILE     = $profileDir
$env:APPDATA         = Join-Path $profileDir 'AppData\Roaming'
$env:LOCALAPPDATA    = Join-Path $profileDir 'AppData\Local'
$env:CARGO_HOME      = Join-Path $caches 'cargo'
$env:RUSTUP_HOME     = Join-Path $tc 'rust\rustup'
$env:GOPATH          = Join-Path $caches 'go'
$env:GOCACHE         = Join-Path $caches 'go-build'
$env:GOMODCACHE      = Join-Path $caches 'go\pkg\mod'
$env:UV_SYSTEM_PYTHON = '1'
$env:PYTHONNOUSERSITE = '1'
$env:GIT_CONFIG_GLOBAL = Join-Path $configDir 'gitconfig'
$env:GIT_CONFIG_NOSYSTEM = '1'

# 2. Tẩy biến ô nhiễm Python host
Remove-Item Env:PYTHONPATH, Env:PYTHONHOME, Env:VIRTUAL_ENV, Env:CONDA_PREFIX, Env:PIP_CONFIG_FILE -ErrorAction SilentlyContinue

# 3. Tự phát hiện .venv trong dự án đang mở và đưa lên đầu PATH
$venvScripts = Join-Path (Get-Location).Path '.venv\Scripts'
if (Test-Path (Join-Path $venvScripts 'python.exe')) {
  $env:VIRTUAL_ENV = Join-Path (Get-Location).Path '.venv'
  $toolDirs = @($venvScripts) + $toolDirs
}

# 4. Lịch sử PSReadLine nằm gọn trong data/caches/pwsh_history.txt
Set-PSReadLineOption -HistorySavePath (Join-Path $caches 'pwsh_history.txt') -ErrorAction SilentlyContinue
```

#### Cấu hình Git Portable Mặc định (`data/config/gitconfig`)
```ini
# Portable Git configuration of OmniIDE (GIT_CONFIG_GLOBAL points here).
[core]
	autocrlf = input
	longpaths = true
[init]
	defaultBranch = main
[pull]
	rebase = true
[credential]
	# HTTPS tokens are stored in plain text inside the portable folder.
	# Remove this line (or use SSH keys) if the drive can be read by others.
	helper = store --file "E:/omniIDE/data/config/git-credentials"
```

#### Bộ lệnh Kiểm chứng nhanh Cả 8 Toolchain bên trong Omni PowerShell
Mở tab **Terminal (`Ctrl+J`)** và dán đoạn kiểm tra sau để xác nhận toàn bộ 8 toolchain và bộ thư viện ML/DL Python hoạt động trơn tru không rò rỉ ổ `C:`:
```powershell
# 1. Xác nhận đường dẫn nhị phân đang trỏ vào <OMNI_ROOT>\toolchains\
Get-Command g++, rustc, cargo, go, node, python, uv, git, agy, pwsh | Select-Object Name, Source

# 2. Kiểm tra phiên bản từng trình biên dịch & CLI
g++ --version | Select-Object -First 1
rustc --version
go version
node --version
git --version
python --version
uv --version
agy --version

# 3. Kiểm chứng import các thư viện ML / DL / Data Science chủ lực (không tạo __pycache__)
$env:PYTHONDONTWRITEBYTECODE = "1"
python -c "import torch, torchvision, lightgbm, xgboost, catboost, polars, pandas, cv2, matplotlib; print('OK:', torch.__version__, polars.__version__, lightgbm.__version__, cv2.__version__)"
```

---

## CHƯƠNG 4: HƯỚNG DẪN CÀI ĐẶT, KHỞI CHẠY & TÙY BIẾN GIAO DIỆN VIBE GLASS

### 4.1. Yêu cầu Phần cứng & Môi trường Hệ điều hành

| Hạng mục | Cấu hình Tối thiểu | Cấu hình Khuyến nghị (Tối ưu cho AI + LSP + ML) |
| :--- | :--- | :--- |
| **Hệ điều hành** | Windows 10 (64-bit, build 19041+) | **Windows 11 (64-bit, 22H2+)** hỗ trợ đầy đủ hiệu ứng **Acrylic Glass** |
| **Vi xử lý (CPU)** | CPU x86_64 2 nhân / 4 luồng (Intel Core U-series / AMD Ryzen) | **4 nhân / 8 luồng+** (Intel Core i5/i7 U/H-series hoặc Ryzen 5/7) |
| **Đồ họa (GPU)** | iGPU hỗ trợ DirectX 11 (Intel UHD / Iris Xe) | Tương tự (hỗ trợ tốt tăng tốc phần cứng cho WebView2 & Canvas FX) |
| **Bộ nhớ RAM** | **8 GB RAM** (hệ thống tự giữ idle ~81 MB–1.5 GB, trần 5 GB) | **16 GB RAM** (chạy thoải mái PyTorch CPU + nhiều LSP + Live Preview) |
| **Dung lượng ổ đĩa** | ~7 GB trống cho bản Portable `dist-portable/OmniIDE` | **12–20 GB SSD / NVMe USB 3.2+** (dự phòng cache biên dịch Rust/Go/Cargo & dữ liệu ML) |
| **Quyền hạn** | Tài khoản User bình thường (**Không cần quyền Administrator**) | Tài khoản User bình thường (Zero-C-Leak, không ghi Registry HKLM) |

---

### 4.2. Hướng dẫn Khởi chạy Chi tiết

#### Cách 1: Khởi chạy Khuyến nghị bằng `run_omniide.bat` (Bảo vệ Zero-C-Leak Tuyệt đối)
Đây là phương thức khởi chạy an toàn nhất trước khi tiến trình đầu tiên được tạo ra. Toàn văn kịch bản khởi chạy **`run_omniide.bat`** (41 dòng):

```bat
@echo off
setlocal EnableExtensions
set "ROOT=%~dp0"
if "%ROOT:~-1%"=="\" set "ROOT=%ROOT:~0,-1%"

rem Hard Zero-C-Leak guard before launching any executable
set "OMNI_ROOT=%ROOT%"
set "WEBVIEW2_BROWSER_EXECUTABLE_FOLDER=%ROOT%\runtime\webview2"
set "WEBVIEW2_USER_DATA_FOLDER=%ROOT%\data\webview_profile"
set "LOCALAPPDATA=%ROOT%\data\caches\localappdata"
set "APPDATA=%ROOT%\data\caches\appdata"
set "USERPROFILE=%ROOT%\data\caches\home"
set "HOME=%ROOT%\data\caches\home"
set "TEMP=%ROOT%\data\caches\tmp"
set "TMP=%ROOT%\data\caches\tmp"

if exist "%ROOT%\OmniIDE.exe" (
  if not exist "%ROOT%\data\webview_profile" mkdir "%ROOT%\data\webview_profile"
  if not exist "%ROOT%\data\caches\localappdata" mkdir "%ROOT%\data\caches\localappdata"
  if not exist "%ROOT%\data\caches\appdata" mkdir "%ROOT%\data\caches\appdata"
  if not exist "%ROOT%\data\caches\tmp" mkdir "%ROOT%\data\caches\tmp"
  if not exist "%ROOT%\data\caches\home" mkdir "%ROOT%\data\caches\home"
  start "" "%ROOT%\OmniIDE.exe" %*
  exit /b 0
)

if exist "%ROOT%\dist-portable\OmniIDE\run_omniide.bat" (
  call "%ROOT%\dist-portable\OmniIDE\run_omniide.bat" %*
  exit /b %ERRORLEVEL%
)

if exist "%ROOT%\bin\omni-server.exe" (
  if not exist "%ROOT%\data\caches\tmp" mkdir "%ROOT%\data\caches\tmp"
  echo OmniIDE.exe not found; launching headless omni-server in default browser...
  "%ROOT%\bin\omni-server.exe" --host 127.0.0.1 --port 1421 --open %*
  exit /b %ERRORLEVEL%
)

echo [ERROR] OmniIDE.exe was not found in %ROOT% or %ROOT%\dist-portable\OmniIDE.
echo Run build_and_package.bat first.
exit /b 1
```

#### Cách 2: Khởi chạy Trực tiếp `OmniIDE.exe` & Cấu hình Tauri (`crates/omni-tauri/tauri.conf.json`)
Bạn có thể double-click trực tiếp vào `OmniIDE.exe` (`26,422,272 B`). Hàm `main()` trong `crates/omni-tauri/src/main.rs` ngay lập tức gọi `pty_manager::apply_webview2_portable_env(&root)` để khóa `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER`, `WEBVIEW2_USER_DATA_FOLDER` và gắn `--remote-debugging-port=9222`, tạo cửa sổ không viền trong suốt áp **Acrylic Vibrancy** (`Some((13, 15, 18, 195))`), rồi khởi động `Core::boot()`. Cấu hình Tauri nhúng kèm trong binary (`crates/omni-tauri/tauri.conf.json`):

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "OmniIDE",
  "version": "0.1.0",
  "identifier": "dev.omniide.portable.workspace",
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://127.0.0.1:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../../dist"
  },
  "app": {
    "withGlobalTauri": true,
    "windows": [],
    "security": {
      "csp": "default-src 'self' 'unsafe-inline' 'unsafe-eval' data: blob: http://127.0.0.1:* ws://127.0.0.1:* asset: https://asset.localhost",
      "assetProtocol": {
        "enable": true,
        "scope": ["**"]
      }
    }
  },
  "bundle": { "active": false, "targets": [] }
}
```

#### Cách 3: Chế độ Headless Web Server (`bin/omni-server.exe`)
Dành cho tình huống làm việc từ trình duyệt Chrome/Edge hoặc debug trên máy chủ nội bộ. Trong `crates/omni-server/src/main.rs`:
```powershell
.\bin\omni-server.exe --host 127.0.0.1 --port 1420 --workspace "E:\omniIDE\workspace" --open
```
Các cờ CLI được `omni-server.exe` hỗ trợ:
- `--host <IP>`: địa chỉ bind (mặc định `127.0.0.1`).
- `--port <PORT>`: cổng HTTP/WS (mặc định `1420`).
- `--workspace <PATH>` (hoặc `--project`): mở sẵn thư mục dự án khi khởi động.
- `--open`: tự động mở trình duyệt mặc định tại `http://<host>:<port>/`.
- `--no-auth`: tắt kiểm tra token trên đường truyền loopback (dùng khi chạy kiểm thử nội bộ như `verify-zero-leak.ps1`; chỉ an toàn khi bind `127.0.0.1`).
- `--portable`: ép chế độ lọc `PATH` nghiêm ngặt không kế thừa `PATH` hệ điều hành.

---

### 4.3. Tham quan Giao diện Vibe Glass (UI Walkthrough)

Giao diện OmniIDE (`src/App.tsx`, `src/index.css`) được xây dựng theo ngôn ngữ thiết kế **Vibe Glass** trên nền cửa sổ Tauri trong suốt kết hợp hiệu ứng **Acrylic** Win32 (`rgba(13, 15, 18, ~0.76)`), cho phép nhìn xuyên nhẹ qua hình nền tùy chỉnh ở phía sau với độ mờ (`blur`) và độ trong suốt (`opacity`) chỉnh độc lập cho **Editor**, **Sidebar** và **Terminal**.

```text
+---------------------------------------------------------------------------------------------------+
| [OmniLogo] [Workspace v]   [ Search / Quick Open (Ctrl+P) ]   [Lang v][▶Run][Mode v][🌐Live]      |
|                                                         [RAM Guard] [Sidebar][Terminal][AI][_][□][✕]|
+----+-----------------------+--------------------------------------------------+-------------------+
|    | EXPLORER              | [main.cpp x] [train.ipynb] [Live Preview]        | ANTIGRAVITY AGENT |
| 📁 |  v src/               |--------------------------------------------------| Welcome back, ... |
|    |    > components/      |  1  #include <bits/stdc++.h>                     | [+] [Sessions v]  |
| 🔍 |    📄 App.tsx         |  2  using namespace std;                         |                   |
|    |                       |  3  int main() { ... }                           | * Thinking...     |
| 🌿 |  [Switch folder...]   |                                                  | * Edit Tool (+4-1)|
|    |  [Show dotfiles]      |                                                  | [Allow]  [Deny]   |
|    |                       +--------------------------------------------------+                   |
|    |                       | [Terminal] [Tests] [Output] [Hosting Sim]     [x]| [Unified Glass    |
| ⚙️ |                       | PS [Omni] E:\omniIDE\workspace> _                |  Composer @ / ]   |
+----+-----------------------+--------------------------------------------------+-------------------+
| 🌿 main |  clangd ● | rust-analyzer ○ | gopls ○ | pyright ● |   Ln 1, Col 1 | 872 MB | 🦊 idle |
+---------------------------------------------------------------------------------------------------+
```

#### 1. Topbar (`TitleBar.tsx`, `UniversalRunBar.tsx`, `ResourceGuardPill.tsx`)
- **Nút chuyển Workspace & Tìm nhanh (`Ctrl+P`)**: Hiển thị tên dự án hiện tại, click nút kính lúp hoặc nhấn `Ctrl+P` để mở `QuickOpen.tsx` tìm và mở tệp tức thì trong project.
- **Thanh `UniversalRunBar.tsx`**:
  - Bộ chọn ngôn ngữ chạy nhanh (`Rust (.rs / rustc)`, `C++ (MinGW g++)`, `C (MinGW gcc)`, `Go`, `Python 3.12`, `TS / Node 22`, `JS / Node 22`) — tự động suy luận theo phần mở rộng tệp đang mở.
  - Nút **Run** (hoặc **Stop** khi đang chạy) kích hoạt quy trình chạy tương tác trong PTY Terminal.
  - Bộ chọn chế độ Preview (`Static` / `React/Vite`) + nút **Live** mở tab **Live Preview** nhúng ngay cạnh các tab code.
- **Thẻ `ResourceGuardPill.tsx`**: Tự động poll `GET /api/system/ram` mỗi `3.5 giây`, hiển thị trực tiếp `<totalRssMb> / 5000 MB (<pct>%)` đổi màu cảnh báo khi vượt `4,200 MB` (cam) / `5,000 MB` (đỏ), kèm nút tia sáng (`Reap idle processes`) gọi `POST /api/system/cleanup` giải phóng ngay RAM từ LSP/Simulator rảnh.
- **3 nút bật/tắt panel & Window Controls**: Toggle Sidebar (`Ctrl+B`), Toggle Bottom Panel (`Ctrl+J`), Toggle AI Agent Dock (`Ctrl+Shift+A`) và nút Minimize / Maximize / Close chuẩn cửa sổ không viền.

#### 2. Activity Bar & Thanh bên trái (`ActivityBar.tsx`, `ExplorerPanel.tsx`, `SearchPanel.tsx`, `GitPanel.tsx`)
- **Explorer (`Ctrl+Shift+E`)**: Cây thư mục thời gian thực (tự làm mới qua sự kiện `fs.changed` từ Rust `notify`), nút bật/tắt **Show dotfiles**, **Switch folder...** (`FolderPickerModal.tsx` duyệt toàn bộ phân vùng ổ đĩa), tạo/đổi tên/xóa file và thư mục trực tiếp.
- **Search (`Ctrl+Shift+F`)**: Tìm kiếm toàn văn trong project tôn trọng `.gitignore`, hỗ trợ phân biệt chữ hoa/thường và Regex, bấm thẳng vào kết quả để nhảy tới đúng dòng code.
- **Source Control & Time Machine (`Ctrl+Shift+G` — `GitPanel.tsx`)**: Xem thay đổi staged/unstaged, inline diff, tạo commit nhanh (`Ctrl+Enter`) hoặc bấm nút **AI Commit Message** (`agent.commit_message` sinh thông điệp Conventional Commits tự động từ diff), chuyển/tạo nhánh, Pull/Push, và tính năng **Time Machine** (`git.fileAt` / `git.undo`) khôi phục phiên bản tệp trong lịch sử.
- **Outline (`OutlinePanel.tsx`)**: Phác thảo cấu trúc hàm/class/struct của tệp đang sửa nhờ `core-native.dll` Tree-sitter (`omni_ts_outline`).

#### 3. Vùng Soạn thảo CodeMirror 6 & Bộ xem Đa phương tiện
- **Trình soạn thảo `CodeMirrorEditor.tsx` & `cmSetup.ts`**: Tích hợp sẵn tô sáng cú pháp đa ngôn ngữ (`@codemirror/lang-cpp`, `rust`, `go`, `python`, `javascript`, `html`, `css`, `json`, `markdown`, `yaml`), đóng ngoặc tự động, tìm kiếm & thay thế, đa con trỏ, font chữ `JetBrains Mono` có ligatures, chế độ so sánh song song `DiffView.tsx` (tăng tốc bởi C++ Myers Diff).
- **Bộ xem chuyên biệt theo định dạng (`src/lib/lang.ts`)**:
  - `.ipynb` -> **`NotebookViewer.tsx`**: Giao diện ô Code / Markdown tương tác trực tiếp với `py-kernel.py`.
  - `.csv` / `.jsonl` / file log siêu lớn -> **`TableViewer.tsx`**: Đọc phân trang từng khối qua C++ `omni_index_open/offsets/search` (mở file hàng trăm MB–đa GB không tràn RAM).
  - `.md` -> **`Viewers.tsx`**: Xem song song hoặc chế độ đọc Markdown hỗ trợ GFM tables, khối code và công thức toán học **LaTeX / KaTeX**.
  - `.pdf` -> **`pdfjs-dist`** render từng trang PDF cục bộ.
  - `.mp3`, `.wav`, `.ogg`, `.flac` -> **`AudioViewer.tsx`** vẽ sóng âm tương tác bằng **`wavesurfer.js`**.
  - Ảnh (`.png`, `.jpg`, `.webp`, `.svg`, `.gif`) & Video (`.mp4`, `.webm`) -> Trình xem đa phương tiện tích hợp.

#### 4. Bottom Panel (`BottomPanel.tsx` & `TerminalPanel.tsx`)
Chứa 4 tab chính ở cạnh dưới:
- **Terminal (`Ctrl+J`, mở mới `Ctrl+Shift+\``)**: Hệ thống đa phiên terminal chạy trên **`xterm.js`** + `addon-fit` nối tới Rust `portable-pty`. Danh sách session quản lý ngay bên phải (`SESSIONS +`), mặc định mở **Omni PowerShell** (`pwsh.exe` đã nạp `omni-shell-init.ps1`), hỗ trợ chuyển đổi sang Git Bash hoặc CMD cô lập. Có menu copy/paste chuẩn (`Ctrl+C` tự động copy nếu đang bôi đen văn bản, gửi `SIGINT` nếu không bôi đen; `Ctrl+Shift+C` / `Ctrl+Shift+V` luôn copy/paste).
- **Tests**: Bảng chấm test-case tự động cho Lập trình Thi đấu (thêm/xóa Case, nhập `Input` và `Expected`, thiết lập `Time limit ms`, bấm `Run all` để xem verdict `AC` / `WA` / `TLE` / `RE`, thời gian `ms` và bộ nhớ `KB`).
- **Output**: Hiển thị luồng lệnh biên dịch thô (ví dụ `$ g++ ...`, thời gian build `Built in 420 ms — running in the terminal` hoặc lỗi compiler chi tiết).
- **Hosting Simulator** (truy cập qua `HostingSimulator.tsx` / `LivePreviewPane.tsx`): Quản lý Worker Cloudflare + D1 SQLite và VPS Reverse Proxy cục bộ.

#### 5. Status Bar (`StatusBar.tsx`)
Thanh trạng thái dưới cùng hiển thị liên tục:
- Tên nhánh Git hiện tại & đồng bộ nhanh.
- **Các pill Language Server (`clangd`, `rust-analyzer`, `gopls`, `pyright`)**: Chấm màu thể hiện trạng thái (`running` xanh, `starting` vàng, `sleeping` xám, `failed` đỏ); click chuột trực tiếp để ép ngủ (`lsp.sleep`) hoặc khởi động lại (`lsp.restart`).
- Vị trí con trỏ (`Ln X, Col Y`), tên ngôn ngữ tệp đang mở, tổng RAM cây tiến trình từ Rust Watchdog (`watchdog.stats`).
- **`StatusPet` (Mèo/Cáo trạng thái)**: Linh vật thú vị phản ứng theo kết quả biên dịch/chạy test (`celebrate` khi chạy mã thoát 0 hoặc `AC` toàn bộ test; `confused` khi lỗi biên dịch hoặc `WA`/`RE`).

---

### 4.4. Cấu hình chi tiết trong Settings Hub & Hình nền Tùy biến

Nhấn biểu tượng bánh răng ở góc dưới Activity Bar để mở **`SettingsView.tsx`** với **4 Tab cấu hình chuyên sâu**:

1. **Tab `Vibe Glass & FX` (`ThemeWallpaper.tsx`)**:
   - **Hình nền & Video nền (`data/themes/`)**: Đóng gói sẵn **10 tệp hình nền tích hợp** (mặc định `data/config/settings.json` chọn `"background": "6.jpg"`). Hỗ trợ nhập ảnh/video (`.png`, `.jpg`, `.webp`, `.gif`, `.mp4`, `.webm`, tối đa `50 MB`) qua Tauri `import_wallpaper` hoặc HTTP `POST /api/theme/wallpaper`, tự động sao chép vào `data/themes/` để giữ tính portable khi mang sang máy khác:

| Tên tệp trong `data/themes/` | Dung lượng chính xác | Định dạng | Ghi chú hiển thị |
| :--- | :---: | :---: | :--- |
| `1.jpg` | `79,469 B` | JPEG | Hình nền nghệ thuật số 1 trong bộ cài sẵn |
| `2.jpg` | `56,899 B` | JPEG | Hình nền nghệ thuật số 2 trong bộ cài sẵn |
| `3.jpg` | `48,973 B` | JPEG | Hình nền nghệ thuật số 3 trong bộ cài sẵn |
| `4.jpg` | `47,869 B` | JPEG | Hình nền nghệ thuật số 4 trong bộ cài sẵn |
| `5.jpg` | `60,477 B` | JPEG | Hình nền nghệ thuật số 5 trong bộ cài sẵn |
| **`6.jpg`** | `26,854 B` | JPEG | **Mặc định ban đầu** (`data/config/settings.json`) |
| `7.jpg` | `48,973 B` | JPEG | Hình nền nghệ thuật số 7 trong bộ cài sẵn |
| `8.jpg` | `591,076 B` | JPEG | Hình nền độ phân giải cao số 8 |
| `9.jpg` | `728,142 B` | JPEG | Hình nền độ phân giải cao số 9 |
| `wallpaper.png` | `67 B` | PNG | Placeholder / ảnh nền tùy chỉnh khi upload qua UI |

   - **Cơ chế phối lớp Acrylic Win32 + Vibe Glass CSS**: Cửa sổ Tauri đặt màu nền trong suốt kèm `apply_acrylic(&win, Some((13, 15, 18, 195)))`, lớp hình nền/video chạy phía dưới, lớp phủ `dim` (`30%` mặc định) làm dịu độ chói, và 3 panel (`Editor`, `Sidebar`, `Terminal`) áp `backdrop-filter: blur(...)` cùng `opacity` riêng rẽ để chữ code `JetBrains Mono` luôn đạt độ tương phản cao trên mọi nền ảnh.
   - **Tùy chỉnh độ mờ kính & màu nhấn**: Thanh trượt `Dim` (`0–80%`), màu nhấn `Accent` (mặc định `#e8a84c`), riêng rẽ từng lớp `Editor` (`opacity: 84`, `blur: 12`), `Sidebar` (`opacity: 78`, `blur: 18`), `Terminal` (`opacity: 80`, `blur: 14`).
   - **Canvas FX (`CanvasFxOverlay.tsx`) & StatusPet**: Bật/tắt hiệu ứng con trỏ (`trail: false/true`, kiểu `polygon-mesh`) và chọn linh vật `StatusPet` (`fox`).

2. **Tab `Antigravity & MCP` (`OAuthMcpHub.tsx`)**:
   - Đăng nhập / Đăng xuất tài khoản Antigravity (`agy.exe` CLI), xem đường dẫn nhị phân `toolchains/cli/agy.exe v1.5.18`, mở trình duyệt OAuth, nhập thủ công `Authorization Code / Callback URL`.
   - Cấu hình **Fallback Gemini API Key** (lưu mã hóa AES-GCM vào `data/config/auth.enc`) và quản lý **Key Pool** đa provider (`Gemini`, `Anthropic`, `OpenAI`, `Ollama`).
   - Bật/tắt 4 bộ kết nối MCP định sẵn (`Cloudflare Workers / D1`, `Google Drive & Docs`, `GitHub Repositories`, `Embedded CDP DevTools`) và chỉnh sửa trực tiếp JSON `data/config/mcp_registry.json`.

3. **Tab `Editor, Runner & LSP`**:
   - Trình soạn thảo: `fontSize` (mặc định `14`), `tabSize` (`4`), `wordWrap` (`false`), `ligatures` (`true`).
   - Universal Runner: `timeLimitMs` (`2000 ms`), `cppStd` (`"c++20"`), `buildMode` (`"debug"` hoặc `"release"`).
   - LSP Auto-Hibernate: `idleSleepSec` (mặc định `300` giây), ngưỡng cảnh báo `ramWarnMb` (`4200` MB).

4. **Tab `RAM & Zero-Leak Audit`**:
   - Gọi trực tiếp Rust RPC `env.report`, `env.vars` và `app.memory` để hiển thị trạng thái `isolated: true/false`, danh sách đường dẫn từng toolchain phát hiện được, danh sách biến môi trường cô lập (che giấu mọi giá trị chứa `TOKEN`), mức RAM hiện tại và nút **Reclaim Idle RAM**.

#### Cấu trúc JSON mặc định đầy đủ (`DEFAULT_SETTINGS` trong `src/lib/store.ts` & `data/config/settings.json`)

```json
{
  "theme": {
    "background": "6.jpg",
    "dim": 30,
    "accent": "#e8a84c",
    "editor": { "opacity": 84, "blur": 12 },
    "sidebar": { "opacity": 78, "blur": 18 },
    "terminal": { "opacity": 80, "blur": 14 }
  },
  "fx": {
    "trail": false,
    "trailMode": "polygon-mesh",
    "pet": true,
    "petKind": "fox"
  },
  "editor": {
    "fontSize": 14,
    "tabSize": 4,
    "wordWrap": false,
    "ligatures": true
  },
  "lsp": {
    "idleSleepSec": 300,
    "ramWarnMb": 4200
  },
  "runner": {
    "timeLimitMs": 2000,
    "cppStd": "c++20",
    "buildMode": "debug"
  },
  "agent": {
    "provider": "",
    "model": "",
    "tools": true,
    "context": true
  }
}
```

---

### 4.5. Bảng Tra cứu Toàn bộ Phím tắt (Keyboard Shortcuts)

| Phím tắt | Ngữ cảnh áp dụng | Chức năng thực tế (đối chiếu trong `src/`) |
| :--- | :--- | :--- |
| `Ctrl + P` | Toàn cục (`App.tsx`, `TitleBar.tsx`) | Mở **Quick Open** để tìm & mở nhanh tệp trong workspace |
| `Ctrl + B` | Toàn cục (`App.tsx`, `TitleBar.tsx`) | Thu gọn / mở rộng **Sidebar** bên trái |
| `Ctrl + J` | Toàn cục (`App.tsx`, `BottomPanel.tsx`) | Đóng / mở **Bottom Panel** (Terminal, Tests, Output) |
| `Ctrl + Shift + A` | Toàn cục (`App.tsx`, `AgentDock.tsx`) | Đóng / mở khung **Antigravity Agent Dock** bên phải |
| `Ctrl + Shift + E` | Toàn cục (`ActivityBar.tsx`) | Chuyển nhanh sang tab **Explorer** (Cây thư mục) |
| `Ctrl + Shift + F` | Toàn cục (`ActivityBar.tsx`) | Chuyển nhanh sang tab **Search** (Tìm kiếm toàn văn) |
| `Ctrl + Shift + G` | Toàn cục (`ActivityBar.tsx`) | Chuyển nhanh sang tab **Source Control & Time Machine** |
| `Ctrl + S` | Trình soạn thảo (`App.tsx`) | Lưu ngay tệp đang mở hiện tại (kích hoạt Live Reload nếu đang bật Live Server) |
| `F5` | Tệp mã nguồn khả chạy (`App.tsx`, `run.ts`) | **Lưu tất cả -> Biên dịch -> Chạy trực tiếp trong PTY Terminal** |
| `Ctrl + Enter` | `NotebookViewer.tsx` | Thực thi ô Code `.ipynb` đang chọn trên `py-kernel.py` |
| `Ctrl + Enter` | `GitPanel.tsx` (ô Commit Message) | Tạo Git Commit ngay với thông điệp vừa nhập |
| `Ctrl + Shift + \`` | `TerminalPanel.tsx` | Mở một phiên **Omni PowerShell** terminal mới |
| `Ctrl + C` | `TerminalPanel.tsx` | **Copy** nếu có vùng bôi đen; gửi tín hiệu ngắt **SIGINT (`^C`)** nếu không bôi đen |
| `Ctrl + Shift + C` / `V` | `TerminalPanel.tsx` | Luôn luôn **Copy** / **Paste** trong terminal |
| `Ctrl + Click` | `CodeMirrorEditor` (`src/lib/lsp.ts`) | **Go-to-Definition** qua Language Server (tự đánh thức LSP nếu đang ngủ) |

---

## CHƯƠNG 5: LẬP TRÌNH ĐA NGÔN NGỮ, UNIVERSAL RUNNER & JUPYTER NOTEBOOK (`.ipynb`)

### 5.1. Kiến trúc Universal Runner 2 Tầng (Interactive PTY & Headless Single-File API)

Một điểm yếu thường gặp ở các IDE nhẹ là nút **Run** đẩy chương trình qua pipe `stdout` tĩnh (`Output panel`), dẫn đến mọi chương trình cần nhập liệu tương tác như `std::cin`, `scanf()`, `input()`, `fmt.Scanln()` hoặc prompt CLI bị treo cứng hoặc lỗi EOF. OmniIDE giải quyết triệt để bằng mô hình **Runner 2 tầng**:

#### Tầng 1: Interactive PTY Runner (Nút `Run` trên Topbar & phím `F5` — `src/lib/run.ts` + `crates/omni-core/src/runner.rs`)
1. Khi nhấn `F5` hoặc bấm nút **Run** trên `UniversalRunBar.tsx`, `runFile()` tự động gọi `saveAll()` lưu mọi tệp đang chỉnh sửa.
2. Frontend gửi RPC `run.start` tới Rust Core (`{ id, path, language, cols: 120, rows: 30 }`) và mở ngay Bottom Panel sang tab **Terminal**.
3. `crates/omni-core/src/runner.rs` phát sự kiện `run.status` (`phase: "compiling"`) đẩy dòng lệnh biên dịch (`$ g++ ...` hoặc `$ rustc ...`) sang tab **Output** để kiểm tra lỗi biên dịch tách biệt, giữ sạch màn hình Terminal.
4. Nếu biên dịch thành công (hoặc với ngôn ngữ thông dịch như Python/Node), `runner.rs` gọi `PtyManager` sinh một tiến trình con gắn thẳng vào **PTY Terminal tương tác**, tự động chuyển focus tới phiên terminal đó. Người dùng gõ `stdin` trực tiếp bằng bàn phím, nhận tín hiệu `Ctrl+C` (`SIGINT`), xem exit code khi kết thúc (`handlePtyExit`) và kích hoạt phản ứng của linh vật `StatusPet` (`celebrate` khi exit code `0`, `confused` khi thất bại).
5. **Bộ chấm Test-Case đa dữ liệu (`run.tests` trong `BottomPanel.tsx` -> `TestsPanel`)**:
   - Biên dịch tệp nguồn đúng **1 lần duy nhất** (cho C, C++, Rust, Go), lưu file thực thi tạm, rồi lần lượt chạy qua từng test case kèm `stdin` riêng biệt.
   - Đo chính xác thời gian chạy (`timeMs` độ phân giải mili-giây), mức bộ nhớ đỉnh (`memoryKb`), kiểm soát quá thời gian (`timeLimitMs`, mặc định `2000 ms`), đối chiếu đầu ra chuẩn hóa (bỏ khoảng trắng cuối dòng) với `Expected`, và trả về các verdict chuẩn Competitive Programming: **`AC`** (Accepted), **`WA`** (Wrong Answer), **`TLE`** (Time Limit Exceeded), **`RE`** (Runtime Error), hoặc **`OK`** (Ran without expected output).

#### Tầng 2: Headless Single-File Runner API (`harness/internal/runner/single_runner.go` — `POST /api/runner/single`)
Phục vụ chạy tự động, chấm bài qua API hoặc cho AI Agent kiểm chứng đoạn mã nhanh không cần tạo dự án (`Cargo.toml` hay `CMakeLists.txt`). `SingleRunner` tự suy luận ngôn ngữ từ đuôi tệp hoặc trường `language`, dùng `ToolchainLayout.PortableEnv()`, biên dịch ra tệp tạm trong `<OMNI_ROOT>/data/temp_build/`, bơm chuỗi `stdin`, thu hồi tách biệt `stdout`/`stderr`/`durationMs`/`exitCode`, và **luôn dọn sạch tệp tạm ngay trong `defer` (`tempCleaned: true`)**.

#### Bảng tham chiếu Thực thi theo từng Ngôn ngữ

| Ngôn ngữ / Phần mở rộng | Trình biên dịch / Runtime | Cơ chế chạy Tầng 1 (`runner.rs`) & Tầng 2 (`single_runner.go`) | Lưu ý đặc biệt |
| :--- | :--- | :--- | :--- |
| **C** (`.c`) | `toolchains/cpp/bin/gcc.exe` | Biên dịch thành `.exe` tạm trong `data/temp_build/` với `-g -O0` (debug) hoặc `-O2` (release), rồi chạy trực tiếp `.exe` | Hỗ trợ chuẩn C11/C17, link tĩnh gọn nhẹ |
| **C++** (`.cpp`, `.cc`, `.cxx`) | `toolchains/cpp/bin/g++.exe` | Biên dịch với `-std=c++20` (hoặc `-std=c++17` theo `settings.runner.cppStd`), hỗ trợ `<bits/stdc++.h>`, bật tối ưu `-O2` khi chọn `release` | Có sẵn `clangd` LSP & `Tests` judge `AC/WA/TLE/RE` |
| **Rust** (`.rs`) | `rustc.exe` / `cargo.exe` | Nếu cùng cấp hoặc cha có `Cargo.toml`: chạy `cargo run`; nếu là tệp `.rs` đơn lẻ: biên dịch thẳng bằng `rustc.exe <file>.rs -o <temp>.exe` | Target `x86_64-pc-windows-gnu` dùng MinGW linker tích hợp |
| **Go** (`.go`) | `toolchains/go/bin/go.exe` | Chạy `go run <file>.go` hoặc `go build -o <temp>.exe` với `GOCACHE` & `GOMODCACHE` trong `data/caches/` | Đặt sẵn `GOFLAGS=-buildvcs=false`, `GOTELEMETRY=off` |
| **Python 3.12** (`.py`) | `toolchains/py312/python.exe` | Chạy trực tiếp `python.exe -u <file>.py` (`PYTHONUTF8=1`, `PYTHONIOENCODING=utf-8`, `PYTHONNOUSERSITE=1`) | Tự động nhận `.venv` nếu chạy qua Omni PowerShell |
| **JavaScript** (`.js`, `.mjs`) | `toolchains/node/node.exe` | Chạy `node.exe <file>.js` | Node `v22.23.5` LTS đầy đủ ES Modules |
| **TypeScript** (`.ts`, `.mts`) | `toolchains/node/node.exe` | Chạy trực tiếp qua Node 22 native Type Stripping (`node --experimental-strip-types <file>.ts`) không cần bước `tsc` | Với dự án React `.tsx`/`.jsx`, dùng nút **Live** (`react_vite`) |

#### Luồng tương tác Interactive PTY Runner (`F5` & `run.tests`)

```mermaid
sequenceDiagram
    actor User
    participant UI as "run.ts & TerminalPanel"
    participant Core as "crates/omni-core (runner.rs)"
    participant PTY as "PtyManager (portable-pty)"
    participant Pet as "StatusBar (StatusPet)"

    User->>UI: Nhấn F5 hoặc click Run
    UI->>UI: saveAll() mọi file đang sửa
    UI->>Core: rpc("run.start", { id, path, cols: 120, rows: 30 })
    Core-->>UI: event run.status (phase: compiling, command)
    Note over UI: Log lệnh compile sang tab Output
    Core->>PTY: Spawn binary tạm với env_clear() + PortableEnv
    Core-->>UI: Trả { ok: true, terminal: { id } }
    UI->>UI: Tự chuyển BottomPanel sang tab Terminal & focus
    User->>PTY: Nhập stdin trực tiếp (std::cin / input())
    PTY-->>UI: Stream event pty.data (60 fps)
    PTY-->>Core: Tiến trình thoát (code = 0 hoặc != 0)
    Core-->>UI: event pty.exit ({ id, code })
    UI->>Pet: signalMood(code === 0 ? "celebrate" : "confused")
```

---

### 5.2. Kiến trúc Native `.ipynb` Micro-Kernel Engine (`py-kernel.py`)

Thay vì ép người dùng phải cài hệ sinh thái Jupyter truyền thống (`jupyter-server`, `tornado`, `ipykernel`, `pyzmq`, `traitlets`, `debugpy` — vốn chiếm ~350+ MB RAM phụ và hàng trăm tệp nhỏ), OmniIDE xây dựng một **Python 3.12 Micro-Kernel** thuần túy tại `kernel/py-kernel.py` (275 dòng, staged thành `bin/py-kernel.py`), phối hợp chặt chẽ với `crates/omni-core/src/kernel.rs` (`KernelManager`) và `src/components/viewers/NotebookViewer.tsx` (701 dòng):

1. **Khởi tạo & Duy trì phiên làm việc (`kernel.start`)**:
   Mỗi tệp `.ipynb` khi chạy cell đầu tiên sẽ được cấp một tiến trình `python.exe -u bin/py-kernel.py` riêng biệt với thư mục làm việc đặt tại thư mục chứa tệp notebook đó và biến môi trường **`MPLBACKEND=Agg`** để mọi biểu đồ Matplotlib render thành ảnh tĩnh trong RAM thay vì bật cửa sổ Tkinter/GUI ẩn. Toàn bộ biến, hàm, model PyTorch và DataFrame được giữ sống xuyên suốt trong một `dict` `ns` (`{"__name__": "__main__", "display": _display}`) giữa các lần bấm `Ctrl+Enter`.

2. **Đặc tả Giao thức JSON-lines Stdio & Throttling (`kernel/py-kernel.py` <-> `crates/omni-core/src/kernel.rs`)**:
   Rust `KernelManager` gửi từng dòng JSON vào `stdin` của `py-kernel.py` và nhận kết quả qua `stdout` (được điều tiết bởi `throttle.rs` ở tần số **60 fps**, tối đa **2,000 dòng/burst** để bảo vệ WebView2 khỏi nghẽn khi in số lượng lớn dòng):

   - **Thực thi cell (`exec`)**: Biên dịch AST Python; nếu câu lệnh cuối là `ast.Expr` (như `df.head()` hoặc `model`), kernel tách phần thân để `exec()` trước và `eval()` biểu thức cuối để hiển thị kết quả tự nhiên giống IPython. Hỗ trợ `!shell` (`subprocess.run(..., shell=True)`) và `%pip ...` (`python.exe -m pip ...`).
     ```json
     // Request gửi vào stdin của py-kernel.py:
     { "id": "cell-1", "op": "exec", "code": "import pandas as pd\ndf = pd.DataFrame({'a':[1,2]})\ndf" }

     // Response qua stdout (kernel.msg):
     { "id": "cell-1", "type": "stream", "name": "stdout", "text": "..." }
     { "id": "cell-1", "type": "display_data", "data": {
         "application/vnd.omni.table+json": {
           "tableId": "t_1", "columns": [{"name":"a","dtype":"int64"}],
           "rows": 2, "preview": [[1], [2]]
         }
       }
     }
     { "id": "cell-1", "type": "done", "ok": true, "execution_count": 1 }
     ```
   - **Phân trang ảo DataFrame (`page`)**: Kernel giữ bộ đệm vòng tối đa **32 bảng** (`TABLES`); khi người dùng cuộn trong `NotebookViewer.tsx`, UI gọi RPC `kernel.page` để kernel đọc lát cắt:
     ```json
     { "id": "pg-1", "op": "page", "tableId": "t_1", "offset": 200, "limit": 200 }
     ```
   - **Kiểm tra Namespace (`variables`) & Tắt (`shutdown`)**:
     ```json
     { "id": "vars-1", "op": "variables" }
     // -> { "id": "vars-1", "type": "variables", "items": [{"name":"df","type":"DataFrame","summary":"2x1"}] }
     { "id": "bye", "op": "shutdown" }
     ```
   - **Bảng các MIME Output hỗ trợ trong `NotebookViewer.tsx`**:

| MIME / Loại thông điệp | Nguồn phát sinh trong `py-kernel.py` | Cách hiển thị trên UI |
| :--- | :--- | :--- |
| `stream` (`stdout` / `stderr`) | `print()`, cảnh báo, tiến độ `tqdm` | Render dạng ANSI/text có giới hạn tốc độ 60 fps (`throttle.rs`) |
| `image/png` (Base64) | `_capture_figures()` tự thu từ `matplotlib` / `seaborn` (`Agg`) | Render thẻ `<img>` sắc nét ngay dưới cell, tự `plt.close('all')` |
| `application/vnd.omni.table+json` | Giá trị trả về hoặc `display(pandas.DataFrame)` | Bảng ảo phân trang qua `kernel.page` (chỉ truyền 200 dòng/lượt) |
| `text/plain` / `text/html` | Biểu thức `eval()` cuối cell hoặc `display(...)` | Hiển thị kết quả biểu thức hoặc HTML sạch (lọc qua DOMPurify) |
| `error` (`ename`, `evalue`, `traceback`) | Ngoại lệ Python hoặc `KeyboardInterrupt` khi nhấn Interrupt | Stack-trace tô màu đỏ kèm dòng lỗi chính xác trong cell |

---

### 5.3. Hướng dẫn Sử dụng On-Demand LSP Sleep / Auto-Hibernate

Cơ chế **On-Demand LSP** trong `crates/omni-core/src/lsp_manager.rs` (760 dòng) giúp giảm 50–80% RAM nền khi làm việc đa ngôn ngữ:

1. **4 Language Server chuẩn cấu hình trong `SPECS`**:

| ID Server | Ngôn ngữ áp dụng | Binary & Cờ mặc định | RAM điển hình khi thức | RAM sau khi Sleep |
| :--- | :--- | :--- | :---: | :---: |
| `clangd` | C, C++ | `clangd.exe --background-index=false --pch-storage=disk -j=2 --header-insertion=never --log=error` | ~120 – 350 MB | **0 MB** |
| `rust-analyzer` | Rust | `rust-analyzer.exe` (tìm `Cargo.toml` gần nhất làm `rootUri`) | ~280 – 750 MB | **0 MB** |
| `gopls` | Go | `gopls.exe` (tìm `go.mod` / `go.work` làm `rootUri`) | ~150 – 400 MB | **0 MB** |
| `pyright` | Python | `pyright-langserver.cmd --stdio` (fallback `basedpyright-langserver`) | ~140 – 300 MB | **0 MB** |

> **Ghi chú kỹ thuật:** Với JavaScript và TypeScript, trình soạn thảo sử dụng tô sáng cú pháp CodeMirror 6 + transpiler Node 22 / `typescript.js` tích hợp trong Live Server & Runner để giữ độ nhẹ tối đa (~0 MB RAM LSP nền). Nếu cần bổ sung hoặc ghi đè binary LSP bất kỳ, bạn có thể khai báo mục `lsp.servers.<tên>.command` trong `data/config/settings.json` (ví dụ cấu hình bên dưới).

```json
{
  "lsp": {
    "idleSleepSec": 300,
    "ramWarnMb": 4200,
    "servers": {
      "cpp": { "command": ["clangd.exe", "--background-index=false", "--pch-storage=disk", "-j=2"] },
      "python": { "command": ["pyright-langserver.cmd", "--stdio"] }
    }
  }
}
```

#### Sơ đồ Trạng thái Vòng đời Language Server (`LspManager`)

```mermaid
stateDiagram-v2
    [*] --> stopped
    stopped --> starting: Mở tệp hoặc lsp.send đầu tiên
    starting --> running: Nhận initialize ok & gửi didOpen
    running --> sleeping: Hết 300s rảnh / Watchdog LRU / Click pill StatusBar
    sleeping --> starting: Người dùng gõ lại hoặc Ctrl+Click (replay didOpen)
    running --> failed: Crash >= 4 lần trong 120s (Crash-Loop Guard)
    starting --> failed: Không tìm thấy binary trong toolchains/
    failed --> starting: Click pill LSP hoặc gọi lsp.restart
```

2. **Thao tác Thủ công & Tự động**:
   - **Tự động ngủ đông (Auto-Hibernate)**: Hẹn giờ chạy kiểm tra định kỳ; nếu một Language Server không nhận bất kỳ gói tin `lsp.send` nào quá **`300 giây`** (5 phút, chỉnh tại `Settings -> Editor, Runner & LSP -> Idle Sleep` hoặc khóa `lsp.idleSleepSec`, đặt `0` để tắt auto-sleep), Rust Core tự động tắt tiến trình và chuyển pill sang **`sleeping`** (`Ngủ đông`).
   - **Tự động ép ngủ theo RAM Watchdog**: Khi tổng RAM cây tiến trình vượt **`4,200 MB`** (`SOFT_LIMIT_MB`), `watchdog.rs` gọi `lsp.sleep_lru()` cho server ít dùng nhất ngủ ngay lập tức.
   - **Đánh thức tức thì (Transparent Wake)**: Chỉ cần chuyển tab sang tệp thuộc ngôn ngữ đó và di chuyển con trỏ/gõ phím (hoặc `Ctrl+Click` Go-to-Definition), hay bấm trực tiếp vào **pill LSP màu xám trên StatusBar**, OmniIDE khởi chạy lại server trong ~0.5–1.5 giây và tự động nạp lại snapshot `didOpen` của toàn bộ tệp đang mở.
   - **Ngắt Crash-Loop**: Nếu cấu hình project lỗi khiến LSP crash liên tục **4 lần trong 2 phút**, `LspManager` khóa trạng thái ở `failed` kèm thông báo; sau khi sửa tệp cấu hình (ví dụ `Cargo.toml` hoặc `compile_commands.json`), bấm pill LSP hoặc gọi `lsp.restart` để khởi động lại sạch sẽ.

---

### 5.4. Bảng Định tuyến Toàn diện Định dạng Tệp, Viewer, CodeMirror Grammar & LSP (`src/lib/lang.ts`)

Mọi phần mở rộng tệp mở từ Explorer hoặc `Ctrl+P` đều đi qua `viewKind(path)` và `langOf(path)` trong `src/lib/lang.ts` (184 dòng) để nạp động đúng trình xem, đúng bộ tô sáng cú pháp CodeMirror 6 (`grammarFor`) và đúng Language Server:

| Phần mở rộng / Tên tệp | `viewKind` | `LangInfo.id` | LSP (`LspManager`) | Tree-sitter Outline | Chạy nhanh (`F5`) | Extension CodeMirror nạp lười |
| :--- | :---: | :--- | :---: | :---: | :---: | :--- |
| `.c`, `.h` | `code` | `c` | `clangd` | `c` / `cpp` | Có (`.c`) | `@codemirror/lang-cpp` |
| `.cpp`, `.cc`, `.cxx`, `.hpp`, `.hh` | `code` | `cpp` | `clangd` | `cpp` | Có (`.cpp`/`.cc`/`.cxx`) | `@codemirror/lang-cpp` |
| `.rs` | `code` | `rust` | `rust-analyzer` | `rust` | Có (`rustc` / `cargo`) | `@codemirror/lang-rust` |
| `.go` | `code` | `go` | `gopls` | `go` | Có (`go run`) | `@codemirror/lang-go` |
| `.py`, `.pyw` | `code` | `python` | `pyright` | `python` | Có (`python -u`) | `@codemirror/lang-python` |
| `.js`, `.mjs`, `.cjs`, `.jsx` | `code` | `javascript` / `javascriptreact` | — | — | Có (`node`) | `@codemirror/lang-javascript` |
| `.ts`, `.mts`, `.tsx` | `code` | `typescript` / `typescriptreact` | — | — | Có (`--experimental-strip-types`) | `@codemirror/lang-javascript` (TS) |
| `.json` | `code` | `json` | — | `json` | — | `@codemirror/lang-json` |
| `.html`, `.htm`, `.css` | `code` | `html` / `css` | — | — | Live Preview | `@codemirror/lang-html` / `lang-css` |
| `.yaml`, `.yml` | `code` | `yaml` | — | — | — | `@codemirror/lang-yaml` |
| `.toml`, `.sh`, `.bash`, `.ps1`, `.sql`, `.lua`, `CMakeLists.txt`, `Dockerfile` | `code` | `toml`, `shell`, `powershell`, `sql`, `lua`, `cmake`, `dockerfile` | — | — | — | `@codemirror/legacy-modes` |
| `.bat`, `.cmd`, `Makefile`, `.txt` | `code` | `bat`, `makefile`, `plaintext` | — | — | — | Plain editor |
| `.md`, `.markdown` | `markdown` | `markdown` | — | — | — | `Viewers.tsx` (KaTeX + DOMPurify) + CodeMirror |
| `.ipynb` | `notebook` | — | — | — | `Ctrl+Enter` | `NotebookViewer.tsx` + `bin/py-kernel.py` |
| `.csv`, `.tsv`, `.tab`, `.jsonl`, `.ndjson`, `.parquet`, `.pq` | `table` | — | — | — | — | `TableViewer.tsx` + C++ `omni_index_*` |
| `.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.bmp`, `.ico`, `.avif`, `.svg` | `image` | — | — | — | — | `Viewers.tsx` Image Viewer |
| `.mp3`, `.wav`, `.ogg`, `.oga`, `.flac`, `.m4a`, `.aac`, `.opus` | `media` | — | — | — | — | `AudioViewer.tsx` (`wavesurfer.js`) |
| `.mp4`, `.webm`, `.mov`, `.mkv` | `media` | — | — | — | — | `Viewers.tsx` HTML5 Video Player |
| `.pdf` | `pdf` | — | — | — | — | `Viewers.tsx` (`pdfjs-dist` đa trang) |

---

## CHƯƠNG 6: CẨM NANG SỬ DỤNG ANTIGRAVITY AGENT ENDPOINT (`agy acp`)

### 6.1. Sự khác biệt giữa Persistent Agent Endpoint (`agy acp --stdio`) và API Rời rạc

Trong các phiên bản sơ khai hoặc khi gọi LLM qua HTTP REST truyền thống, mỗi câu hỏi của người dùng thường tạo một tiến trình CLI rời (`agy -p "..."`) hoặc gửi toàn bộ lịch sử hội thoại qua REST API stateless, gây tốn thời gian khởi động tiến trình, mất trạng thái công cụ cục bộ, không có cơ chế xin phép chuẩn mực trước khi sửa tệp nhạy cảm và khó giữ mạch tư duy cho từng dự án riêng.

Từ kiến trúc hiện tại, module Antigravity (`harness/internal/agent/acp_daemon.go` — 1,381 dòng) nâng cấp **`toolchains/cli/agy.exe v1.5.18`** thành một **Persistent Agent Endpoint**:

| Tiêu chí | Mô hình gọi rời (`agy -p` / REST stateless) | **OmniIDE `ACPPool` (`agy acp --stdio`)** |
| :--- | :--- | :--- |
| **Vòng đời tiến trình** | Spawn mới cho mỗi lượt chat, tắt ngay khi xong | **Chạy ngầm bền vững theo từng `project_root`**, tự warm-up khi mở workspace |
| **Độ trễ phản hồi lượt 2+** | Phải nạp lại auth, context, tool registry mỗi lượt | **Tức thì** — chỉ gửi JSON-RPC `session/prompt` trên ống `stdin` đang mở |
| **Cô lập Project & Session** | Dùng chung trạng thái toàn cục dễ lẫn dự án | 1 Worker riêng ứng với `cmd.Dir = projectRoot`, ánh xạ `acpSessionID` vào `<project>/.omni/sessions/` |
| **Hủy giữa chừng (Stop)** | Phải giết tiến trình (`kill`) gây mất phiên dở dang | Gửi thông báo **`session/cancel`** — dừng lượt trả lời ngay mà giữ nguyên worker & lịch sử |
| **Kiểm soát quyền công cụ** | Chạy tự do hoặc lỗi ngay không có nút hỏi | **Reverse-RPC `session/request_permission`** bật nút **Allow / Deny** trực tiếp trong chat timeline |
| **Hiển thị cửa sổ Console** | Dễ chớp cửa sổ đen CMD nếu thiếu cờ Win32 | Ép **`HideWindow: true, CreationFlags: 0x08000000` (`CREATE_NO_WINDOW`)** 100% im lặng |

#### Luồng Giao tiếp Đầy đủ của Antigravity Persistent Endpoint (`agy acp`)

```mermaid
sequenceDiagram
    participant UI as "AgentPanel.tsx (Glass UI)"
    participant Go as "v2_routes.go & ACPPool"
    participant Agy as "agy.exe acp --stdio"
    participant Store as "SessionStore (.omni/sessions)"

    Note over Go,Agy: WarmUp ngầm khi mở Workspace (CREATE_NO_WINDOW)
    Go->>Agy: JSON-RPC initialize (protocolVersion: 1)
    Agy-->>Go: agentCapabilities (loadSession, auth.logout)
    UI->>Go: POST /api/agent/chat ({ project, sessionId, prompt, chips })
    Go->>Agy: session/new hoặc session/load
    Go->>Agy: session/set_model (modelId theo effort)
    Go->>Agy: session/prompt (prompt đã ExpandPrompt)
    Agy-->>Go: Notification session/update (agent_thought_chunk / tool_call)
    Go-->>UI: SSE event: thinking, tool_call
    Agy->>Go: Reverse-RPC session/request_permission (id, toolCall, options)
    Go-->>UI: SSE event: permission_request (Allow / Deny)
    UI->>Go: POST /api/agent/permission ({ permissionId, optionId, allow })
    Go-->>Agy: JSON-RPC Result (selected optionId)
    Agy-->>Go: Notification session/update (tool_call_update diff + text)
    Go-->>UI: SSE event: tool_call_update, text, usage, done
    Go->>Store: Lưu StoredSession & StoredTurn vào <project>/.omni/sessions/
```

#### Bảng Tra cứu 6 Trạng thái `endpointStatus` (`ACPPool::EndpointStatus`)

| Giá trị `endpointStatus` | Điều kiện phát hiện thực tế (< 1 ms) | Hành vi hiển thị trên UI |
| :--- | :--- | :--- |
| `ready` | Worker `agy acp` cho `projectRoot` đang sống và đã `initialize`, hoặc đang dùng API Key hợp lệ | Sẵn sàng trả lời tức thì với độ trễ khởi động 0 ms |
| `starting` | Worker vừa được spawn và đang bắt tay JSON-RPC `initialize` (timeout 20s) | Hiển thị trạng thái đang khởi động nhẹ |
| `idle` | Đã đăng nhập `agy_cli` nhưng worker cho project này chưa warm-up hoặc đã đóng | Tự động spawn ngay khi gửi tin nhắn đầu tiên |
| `unauthenticated` | Chưa có phiên `agy_cli` lẫn API Key, hoặc `agy acp` vừa trả lỗi yêu cầu xác thực | Hiển thị nút **Sign in with Antigravity** ngay trong Agent Dock |
| `disconnected` | Worker từng hoạt động nhưng pipe bị đóng bất thường | Tự động khởi động lại ở lượt gửi kế tiếp |
| `missing` | Không tìm thấy `toolchains/cli/agy.exe` trên đĩa | Cảnh báo thiếu `agy.exe` và hướng dẫn cấu hình ở Settings |

---

### 6.2. Quản lý Tài khoản, Xác thực & Hồ sơ Động

#### 1. Quy trình Đăng nhập Chuẩn xác (Không còn lỗi `redirect_uri_mismatch`)
Trước đây, việc tự mở cổng loopback cục bộ `127.0.0.1:43220` với OAuth Client ID cứng gây ra lỗi `400: redirect_uri_mismatch` từ Google. OmniIDE đã loại bỏ hoàn toàn luồng loopback 43220 thừa thãi và bọc trực tiếp luồng OAuth chính chủ của `agy.exe`:

1. Mở **Settings -> `Antigravity & MCP`** (hoặc bấm nút **Sign in with Antigravity** ngay trong khung Agent Dock).
2. Backend (`POST /api/auth/login` -> `agy_cli.go:StartAgyAuth`) khởi chạy `agy.exe acp --login` bên trong môi trường cô lập **`AgyIsolatedEnv`** (đưa `HOME`, `USERPROFILE`, `APPDATA`, `LOCALAPPDATA`, `XDG_*`, `GEMINI_CLI_HOME`, `ANTIGRAVITY_HOME` vào `data/config/agy/`).
3. Go bóc tách URL OAuth (`https://accounts.google.com/o/oauth2/v2/auth?...`) từ luồng stdout/stderr và gửi về UI, kèm **2 thao tác gọn gàng**:
   - Bấm **Open in Browser** (`POST /api/auth/open-browser` dùng `rundll32 url.dll,FileProtocolHandler`, mở đúng profile trình duyệt mặc định của người dùng chứ không mở cửa sổ trống `--user-data-dir`).
   - Sau khi đăng nhập Google trên trình duyệt, copy **Authorization Code** hoặc toàn bộ **Callback URL**, dán vào ô **Paste Authorization Code or Callback URL** và nhấn **Verify & Sign In** (`POST /api/auth/manual-callback`). Backend truyền chuỗi xác thực vào tiến trình `agy` đang đợi, hoàn tất lấy token và tự động gọi `acpPool.WarmUp()`.

#### 2. Trạng thái Bền vững (`data/config/auth_state.json`) & Lời chào Động
Sau khi xác thực thành công, `harness/internal/agent/auth_state.go` lưu hồ sơ người dùng xuống tệp `data/config/auth_state.json` với cấu trúc mẫu đầy đủ:

```json
{
  "authenticated": true,
  "authMode": "agy_cli",
  "email": "developer@gmail.com",
  "fullName": "Nguyen Minh Tuan",
  "givenName": "Tuan",
  "avatarUrl": "https://lh3.googleusercontent.com/...",
  "tier": "Google AI Pro",
  "updatedAt": 1795712000000
}
```
- Hàm `DeriveGivenName(fullName, email)` tự tách tên gọi thân thiện (ví dụ `"Welcome back, Tuan..."`) ngay cả khi `fullName` trống (khi đó trích phần chữ cái đầu trước `@` của email).

#### 3. Quy trình Đăng xuất Sạch sẽ (`POST /api/auth/logout`)
Khi bạn bấm **Sign Out**:
1. Go gọi `acpPool.LogoutAll(ctx)` gửi lệnh JSON-RPC `logout` (nếu worker hỗ trợ) rồi đóng toàn bộ tiến trình `agy acp` đang chạy.
2. Gọi `AntigravityClient.Logout()` xóa thông tin phiên trong `data/config/auth_state.json` và xóa file token trong `data/config/agy/` (đồng thời giữ hoặc reset sạch `agy_state`).
3. **Lưu ý về Windows Credential Manager**: Một số phiên bản `agy.exe` gốc của Google có thể sử dụng Windows Credential Manager theo thiết kế mặc định của CLI trên Windows để lưu keyring token. Khi sử dụng máy công cộng hoặc đóng gói phát hành cho người khác, hãy luôn bấm nút **Sign Out** trong UI và chạy bước Clean Slate ở Chương 10 trước khi chia sẻ thư mục.

---

### 6.3. Quản lý Session Độc lập Theo Từng Project (`.omni/sessions/`)

Được điều khiển bởi `harness/internal/agent/session_store.go` (365 dòng):
- **Cô lập theo workspace**: Khi bạn mở Project A (`E:\Code\Algo`), toàn bộ hội thoại nằm trong `E:\Code\Algo\.omni\sessions\<sessionId>.json`. Khi chuyển sang Project B (`E:\Code\WebApp`), danh sách session trong dropdown tự động đổi sang `E:\Code\WebApp\.omni\sessions\`, tuyệt đối không bị trộn lẫn ngữ cảnh giữa các dự án.
- **Tự động bảo vệ Git**: Mỗi khi tạo mới thư mục `.omni/sessions/`, `SessionStore` kiểm tra `<project_root>/.gitignore` và tự động nối thêm dòng `.omni/` nếu chưa có để tránh commit nhầm lịch sử chat lên repository công ty.
- **Cấu trúc tệp lưu trữ phiên thực tế (`StoredSession`)**:
  ```json
  {
    "id": "sess-1795712100",
    "acpSessionId": "acp-9c8a7b...",
    "projectRoot": "E:/omniIDE/workspace",
    "title": "Toi uu thuat toan Dijkstra",
    "model": "gemini-2.5-pro",
    "effort": "High",
    "createdAt": 1795712100000,
    "updatedAt": 1795712154000,
    "turns": [
      {
        "id": "turn-1795712105",
        "userText": "@Selection Kiem tra tran so long long",
        "chips": [{ "kind": "selection", "label": "Selection", "path": "dijkstra.cpp", "startLine": 25, "endLine": 41 }],
        "thinking": "Kiem tra phep cong INF + w trong relaxation...",
        "thoughtDurationMs": 2450,
        "assistantText": "Hang so INF = numeric_limits<long long>::max() / 4 da tranh tran so...",
        "toolCalls": [
          {
            "id": "call-1", "name": "edit_file", "kind": "edit", "title": "Edit dijkstra.cpp",
            "target": "dijkstra.cpp", "status": "done", "durationMs": 140,
            "added": 2, "removed": 1, "diffLines": ["--- a/dijkstra.cpp", "+++ b/dijkstra.cpp", "-...", "+..."]
          }
        ],
        "createdAt": 1795712105000
      }
    ]
  }
  ```
- **Thao tác nhanh**:
  - Bấm nút **`+` (New Session)** hoặc gõ **`/new`**: tạo tệp session mới và cấp `acpSessionID` sạch.
  - Mở menu dropdown danh sách session: chuyển qua lại giữa các luồng việc cũ (`GET /api/agent/sessions/{id}`) — nếu `agy acp` cần tiếp nối ngữ cảnh, `ACPPool` tự gọi JSON-RPC `session/load` khôi phục phiên đúng `acpSessionID`.
  - Bấm biểu tượng thùng rác trên session: xóa tệp JSON (`DELETE /api/agent/sessions/{id}`).

---

### 6.4. Làm chủ Unified 16px Glass Composer, `@` Mentions, `/` Commands & `ModelSelector`

Khung nhập liệu ở đáy `AgentPanel.tsx` (1,714 dòng) tuân theo bố cục hợp nhất bo góc `16px` kính mờ (`Unified Glass Composer`) tương tự Antigravity IDE gốc:

#### 1. Hệ thống `@` Mentions (Gắn chip ngữ cảnh thông minh — `ContextChips.tsx`)
Khi gõ `@` trong ô chat, danh sách gợi ý bật lên tự động kết hợp ngữ cảnh IDE và tìm kiếm tệp theo thời gian thực qua `GET /api/agent/files?project=...&q=...`:
- **`@Selection`**: Đính kèm chính xác vùng mã nguồn và khoảng dòng (`startLine..endLine`) bạn đang bôi đen trong `CodeMirrorEditor`.
- **`@Terminal`**: Đính kèm nhật ký (output buffer) mới nhất từ **Omni PowerShell / PTY Terminal** đang mở (cực kỳ hữu ích để nhờ Agent sửa ngay lỗi compiler/runtime).
- **`@DevTools`**: Đính kèm lỗi Console, exception JS và bản ghi mạng HTTP thất bại thu được từ **Embedded CDP Bridge (`:9222`)** của tab Live Preview.
- **`@<tên_tệp>`**: Tìm bất kỳ tệp nào trong dự án (hệ thống tự bỏ qua `.git`, `node_modules`, `target`, `dist`, `dist-portable`, `.omni`, `toolchains`, `data`, `__pycache__`, `.venv`, `.next`, `build` với giới hạn quét nhanh `4,000` tệp). Backend `ExpandPrompt()` trong `session.go` tuần tự hóa toàn bộ các chip đã chọn thành block ngữ cảnh chuẩn trước khi gửi tới Agent.

#### 2. Hệ thống `/` Slash Commands Tích hợp
Gõ `/` ở đầu dòng để mở menu lệnh nhanh:

| Lệnh | Hành vi thực tế trong `AgentPanel.tsx` |
| :--- | :--- |
| `/new` | Tạo ngay một phiên hội thoại mới (`.omni/sessions/`) sạch ngữ cảnh |
| `/clear` | Xóa trắng khung timeline hiển thị của phiên hiện tại |
| `/usage` | Mở bảng **`View Usage`** và ép làm mới hạn mức (`refresh=1`) từ `agy.exe` |
| `/fix` | Điền sẵn prompt chuẩn yêu cầu Agent chẩn đoán và sửa lỗi cho tệp/Selection/Terminal hiện tại |
| `/explain` | Điền sẵn prompt yêu cầu Agent phân tích kiến trúc, luồng dữ liệu và độ phức tạp đoạn code đang chọn |

#### 3. `ModelSelector.tsx`, 4 Mức Reasoning Effort & Bảng `View Usage`
Ngay ở hàng công cụ dưới của Glass Composer là thành phần `ModelSelector.tsx` (388 dòng):
- **Chọn Model**: Lấy trực tiếp danh sách model thật khả dụng từ `agy.exe` thông qua `GET /api/antigravity/models-usage` (hoặc model trong `providers.json` khi dùng Fallback API Key), lưu lựa chọn qua `POST /api/antigravity/select-model`.
- **Bảng hướng dẫn Chọn 4 Mức Suy luận (Reasoning Effort)**:

| Mức Effort | Độ sâu suy luận nội tâm | Tác vụ khuyến nghị | Ảnh hưởng tốc độ & quota |
| :--- | :--- | :--- | :--- |
| `Low` | Tối thiểu, trả lời trực diện | Hỏi cú pháp, giải thích ngắn, đặt tên commit/biến | Phản hồi nhanh nhất, tiết kiệm quota tối đa |
| `Medium` | Cân bằng (khuyên dùng mặc định) | Viết hàm/module mới, sửa bug đơn lẻ, viết unit test | Cân bằng tốt tốc độ và độ chính xác |
| `High` | Suy luận sâu đa bước | Thiết kế kiến trúc, gỡ lỗi race condition, tối ưu thuật toán | Chậm hơn nhẹ nhưng hạn chế sai sót logic |
| `XHigh` | Suy luận tối đa | Refactor lớn đa tệp, kiểm toán bảo mật, thiết kế hệ thống phức tạp | Thời gian `Thinking...` lâu nhất, tiêu tốn nhiều thinking tokens hơn |

- **Modal `View Usage`**: Hiển thị thanh tiến trình hạn mức còn lại và thời gian reset thực tế của hai nhóm hạn mức chính từ `agy`:
  - **`Gemini Models`**: Hạn mức cửa sổ **5 giờ (`5h limit`)** & **theo tuần (`Weekly limit`)**.
  - **`Claude and GPT models`**: Hạn mức cửa sổ **5 giờ (`5h limit`)** & **theo tuần (`Weekly limit`)**.

---

### 6.5. Đọc hiểu Live Workspace Timeline & Tương tác Công cụ

Mỗi lượt trả lời của Agent được stream thời gian thực qua SSE (`POST /api/agent/chat`) và dựng thành **Live Workspace Timeline** giàu trực giác:

1. **Khối Suy luận (`ThinkingCard.tsx`)**:
   - Khi Agent đang phân tích nội bộ (`event: thinking`), thẻ hiển thị trạng thái rung nhẹ **`Thinking...`** với đồng hồ đếm giây thực tế.
   - Khi chuyển sang xuất văn bản hoặc gọi công cụ, thẻ tự thu gọn thành dòng tóm tắt thanh lịch **`Thought for Xs`** (bấm vào để mở rộng xem lại toàn bộ chuỗi suy luận nội tâm).
2. **Thẻ Hành động Công cụ (`ToolActionCard.tsx`)**:
   - Hiển thị trực quan từng công cụ đang chạy (`running`), hoàn thành (`done`) hoặc lỗi (`error`) kèm thời gian thực thi (`DurationMs`): đọc tệp (`Read`), tìm kiếm (`Grep`), chạy lệnh (`Terminal`), sửa tệp (`Edit`).
   - Với thao tác sửa tệp, backend tự động tính toán **Unified Diff Hunks** nhờ C++17 `omni_diff_json_hunks` và hiển thị ngay huy hiệu thống kê xanh/đỏ **`+N -M`** cùng xem trước các dòng thay đổi.
3. **Phê duyệt Quyền (`Allow` / `Deny`)**:
   - Khi `agy acp` gửi reverse-RPC `session/request_permission` (ví dụ muốn ghi đè tệp hệ thống hoặc thực thi lệnh shell cần xác nhận), timeline bật ngay thẻ hành động kèm hai nút **Allow** và **Deny** (gửi lên `POST /api/agent/permission` để giải phóng tiến trình đang đợi).
4. **Áp dụng vào Editor (`Apply to Editor`) & Hủy giữa chừng (`Stop`)**:
   - Khi Agent xuất khối mã đề xuất hoặc diff, nút **Apply to Editor** gọi `/api/agent/diff/apply` ghi trực tiếp thay đổi vào tệp và tự làm mới tab đang mở trong CodeMirror.
   - Nút **Stop** đỏ xuất hiện ngay vị trí nút Send trong khi đang stream, gọi `POST /api/agent/cancel` gửi `session/cancel` tới đúng `acpSessionID` để dừng phản hồi ngay lập tức.

---

## CHƯƠNG 7: HỆ THỐNG LIVE PREVIEW, CLOUDFLARE WORKERS/D1 & VPS SIMULATOR, MCP & CDP DEVTOOLS

### 7.1. Live Server & Auto-Reload (`harness/internal/runner/live_server.go`)

Thay vì phải chạy `vite` hoặc `live-server` thủ công ở terminal ngoài rồi mở trình duyệt rời, `LiveServerManager` (817 dòng) cung cấp trình phục vụ xem trước web ngay bên trong tab **Live Preview** của Editor (`UniversalRunBar.tsx` + `LivePreviewPane.tsx`) với 2 chế độ vận hành:

1. **Chế độ Tĩnh + TypeScript On-The-Fly (`mode: "static"`)**:
   - Mở một HTTP listener ngẫu nhiên trên `127.0.0.1:<port>`.
   - Tự động tiêm đoạn script lắng nghe SSE ngay trước thẻ `</body>`:
     ```html
     <script data-omni-live="true">(function(){if(window.__omniLiveActive)return;window.__omniLiveActive=true;var es=new EventSource('/__omni_live_sse');es.addEventListener('reload',function(){location.reload();});})();</script>
     ```
   - Chạy vòng quét tệp nền (`snapshot` theo `modNano` + `size`); mỗi khi bạn lưu tệp `.html`, `.css`, `.js`, `.ts`, `.tsx`, Go phát sự kiện `reload` qua `/__omni_live_sse` và `/api/live/events` để tải lại tức thì trang preview.
   - **Biên dịch `.ts` / `.mts` / `.tsx` / `.jsx` trực tiếp không cần bundler**: Khi trình duyệt nhúng yêu cầu một file TypeScript/TSX, `transpileTS()` kiểm tra cache `tsxCache` theo `(modNano, size)`:
     - Nếu tìm thấy `typescript/lib/typescript.js` (trong `toolchains/node/node_modules/`, gốc `OMNI_ROOT`, hoặc `<project>/node_modules/`), Go gọi `node.exe` chạy `ts.transpileModule()` ra ESNext JS (kèm `ts.JsxEmit.React` cho `.tsx`/`.jsx`).
     - Với file `.ts` / `.mts` không có JSX mà không thấy `typescript.js`, Go tự động dùng API tích hợp của **Node 22 (`require('module').stripTypeScriptTypes(code)`)** để trả thẳng JavaScript chuẩn cho trình duyệt.

2. **Chế độ React / Vite Dev Server Proxy (`mode: "react_vite"`)**:
   - Khi thư mục gốc có `package.json` chứa Vite hoặc bạn chọn `React/Vite` ở thanh `UniversalRunBar`, `LiveServerManager` khởi chạy dev server với môi trường cô lập (`NPM_CONFIG_CACHE`, `TEMP` trong `data/`) rồi reverse proxy sạch sẽ qua loopback, giữ nguyên Hot Module Replacement (HMR) và gắn cờ `activeTab.kind === 'live_preview'`.

---

### 7.2. Bộ Giả lập Cloud Cục bộ Không Tốn Phí (`cloudflare_sim.go` & `vps_sim.go`)

Tầng `harness/internal/hosting/` cho phép lập trình viên Full-Stack phát triển và kiểm thử kiến trúc Serverless Edge hoặc Microservices + Reverse Proxy **100% offline, 0 USD chi phí cloud**, điều khiển trực tiếp từ giao diện `HostingSimulator.tsx` hoặc HTTP API:

#### 1. Cloudflare Workers + D1 SQLite Simulator (`harness/internal/hosting/cloudflare_sim.go` — 432 dòng)
- **Local Edge Worker Endpoint**: Nhận `WorkerSpec` (`name`, `entryFile`, `script`, `route`, `d1Binding`, `envVars`), chạy JS/TS Worker qua `node.exe` trên một loopback HTTP port cô lập và theo dõi trạng thái (`Running`, `URL`, `PID`, `DBPath`).
- **Real D1 SQLite WAL Storage (`data/sim/d1/<dbName>.sqlite`)**:
  - Sử dụng driver thuần Go **`modernc.org/sqlite`** (không cần CGO), tự động làm sạch tên database (`safeDBNameRe`), mở tệp SQLite thực thụ tại `data/sim/d1/<dbName>.sqlite` với thiết lập hiệu năng cao:
    ```sql
    PRAGMA journal_mode=WAL;
    PRAGMA synchronous=NORMAL;
    ```
  - Thực thi cả câu lệnh đọc (`SELECT`, `PRAGMA`, `WITH`, `EXPLAIN`, `RETURNING`) lẫn ghi (`CREATE TABLE`, `INSERT`, `UPDATE`, `DELETE`) qua API `POST /api/sim/cloudflare/d1/query`.

#### 2. VPS Reverse Proxy & Systemd Unit Supervisor (`harness/internal/hosting/vps_sim.go` — 297 dòng)
- **Gateway Reverse Proxy (`EnsureGateway()`)**: Khởi tạo một `http.Server` dùng `net/http/httputil.NewSingleHostReverseProxy`, khớp đường dẫn theo tiền tố dài nhất (`ProxyRoute { prefix, upstream, enableTls }`), tự động cắt prefix khi chuyển tiếp yêu cầu (ví dụ `/api/*` -> `http://127.0.0.1:8080/*`) mô phỏng hệt cấu hình Nginx / Caddy trên VPS Linux.
- **Process Unit Supervisor (`UnitSpec`)**: Mô phỏng hành vi của `systemd` với các dịch vụ nền (`name`, `command`, `args`, `workDir`, `port`), hỗ trợ chính sách tự khởi động lại **`restart: "on-failure" | "always" | "never"`**, đếm số lần restart, ghi toàn bộ stdout/stderr vào **`data/sim/logs/<unit>.log`** và cho phép đọc đuôi nhật ký (`TailLogs`) ngay trong tab Hosting Simulator.

#### Ví dụ Triển khai Nhanh Cloudflare Worker + D1 & VPS Unit Cục bộ
Dưới đây là một Worker Edge hoàn chỉnh (`worker.js`) đọc/ghi dữ liệu trên bảng D1 SQLite thông qua `cloudflare_sim.go`:
```javascript
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname === "/api/health") {
      return Response.json({ ok: true, binding: env.DB_NAME || "notes_db", ts: Date.now() });
    }
    if (url.pathname === "/api/items" && request.method === "GET") {
      return Response.json({ items: await env.DB.prepare("SELECT id, title FROM notes ORDER BY id DESC").all() });
    }
    return new Response("OmniIDE Local Edge Worker", {
      headers: { "Content-Type": "text/plain; charset=utf-8", "X-Content-Type-Options": "nosniff" }
    });
  }
};
```
Kết hợp với **VPS Reverse Proxy Simulator** qua PowerShell:
```powershell
$hdr = @{ "X-Omni-Token" = "<harness_token>" }
# 1. Đăng ký Unit kiểu systemd
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/sim/vps/unit" -Headers $hdr -ContentType "application/json" -Body (@{
  action = "add"
  spec   = @{ name = "api-v1"; command = "node.exe"; args = @("server.js"); workDir = "E:\omniIDE\workspace\web"; port = 8080; restart = "on-failure" }
} | ConvertTo-Json -Depth 4)
# 2. Khởi chạy Unit & gắn tuyến Reverse Proxy
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/sim/vps/unit"  -Headers $hdr -ContentType "application/json" -Body '{"action":"start","name":"api-v1"}'
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/sim/vps/route" -Headers $hdr -ContentType "application/json" -Body '{"prefix":"/api","upstream":"http://127.0.0.1:8080"}'
```

---

### 7.3. Portable MCP Hub, 4 Preset Connectors & Kho Khóa Mã hóa

#### 1. Central MCP Multiplexer (`harness/internal/mcp/hub.go` & `builtin.go`)
`harness-daemon` đóng vai trò **Central MCP Hub** phục vụ cả giao thức HTTP (`POST /mcp`) lẫn chế độ **Stdio Bridge** (`harness-daemon.exe --mcp-stdio` để các CLI agent ngoài dùng chung công cụ với IDE). Toàn văn cấu hình gốc **`data/config/mcp_registry.json`** (46 dòng):

```json
{
  "servers": {
    "cloudflare": {
      "type": "http",
      "description": "Cloudflare Workers / D1 / KV / R2 / Pages (remote MCP)",
      "url": "https://bindings.mcp.cloudflare.com/mcp",
      "headers": { "Authorization": "Bearer ${secret:CLOUDFLARE_API_TOKEN}" },
      "enabled": false,
      "timeoutSec": 60
    },
    "filesystem": {
      "type": "builtin",
      "builtin": "filesystem",
      "description": "Read/write files, restricted to the open workspace"
    },
    "gcp": {
      "type": "stdio",
      "description": "Google Cloud (Compute / Storage / Logs) through gcloud",
      "command": "npx",
      "args": ["-y", "@google-cloud/gcloud-mcp"],
      "env": {
        "CLOUDSDK_CONFIG": "${DATA}/config/gcloud",
        "GOOGLE_APPLICATION_CREDENTIALS": "${DATA}/config/gcp-service-account.json"
      },
      "enabled": false,
      "timeoutSec": 60
    },
    "terminal": {
      "type": "builtin",
      "builtin": "terminal",
      "description": "Run shell commands (each one needs your approval)",
      "confirm": true,
      "timeoutSec": 600
    },
    "web": {
      "type": "builtin",
      "builtin": "web",
      "description": "Fetch pages and search the web"
    }
  }
}
```

#### 2. 4 Preset Connectors (`connectors.go` & `data/config/mcp_connectors.json`)
`DefaultConnectors()` nạp và lưu trạng thái tại `data/config/mcp_connectors.json`:
```json
[
  { "kind": "cloudflare",   "displayName": "Cloudflare Workers / D1", "enabled": false, "oauthStatus": "disconnected" },
  { "kind": "google_drive", "displayName": "Google Drive & Docs",     "enabled": false, "oauthStatus": "disconnected", "scopes": ["https://www.googleapis.com/auth/drive.readonly"] },
  { "kind": "github",       "displayName": "GitHub Repositories",     "enabled": false, "oauthStatus": "disconnected" },
  { "kind": "cdp_devtools", "displayName": "Embedded CDP DevTools",   "enabled": true,  "oauthStatus": "connected" }
]
```

#### 3. Kho Khóa Mã hóa AES-GCM (`auth.enc` & `keys.enc`), Smart Router (`providers.json`) & Core Skills (`00_omniide_core.md`)
- **Fallback Gemini API Key (`data/config/auth.enc`)**: Nếu chưa dùng tài khoản `agy.exe`, người dùng có thể nhập `Gemini API Key` vào form `POST /api/auth/config` (`auth_mode` chuyển sang `"api_key"`). Toàn bộ thông tin nhạy cảm được mã hóa AES-GCM trong `data/config/auth.enc`.
- **Toàn văn danh mục Provider (`data/config/providers.json`, 57 dòng)** hỗ trợ cả Cloud API lẫn Ollama Offline:
```json
{
  "providers": [
    {
      "id": "gemini", "name": "Google Gemini", "kind": "gemini",
      "baseUrl": "https://generativelanguage.googleapis.com/v1beta",
      "upstream": "https://generativelanguage.googleapis.com",
      "proxyAuth": "x-goog-api-key",
      "models": ["gemini-2.5-flash", "gemini-2.5-pro", "gemma-3-27b-it"]
    },
    {
      "id": "anthropic", "name": "Anthropic Claude", "kind": "anthropic",
      "baseUrl": "https://api.anthropic.com", "upstream": "https://api.anthropic.com",
      "proxyAuth": "x-api-key",
      "models": ["claude-sonnet-4-5", "claude-opus-4-5", "claude-haiku-4-5"],
      "maxTokens": 8192
    },
    {
      "id": "openai", "name": "OpenAI", "kind": "openai",
      "baseUrl": "https://api.openai.com/v1", "upstream": "https://api.openai.com",
      "proxyAuth": "bearer",
      "models": ["gpt-5", "gpt-5-mini", "gpt-4.1"]
    },
    {
      "id": "gemma-local", "name": "Gemma (local · Ollama)", "kind": "openai",
      "baseUrl": "http://127.0.0.1:11434/v1",
      "models": ["gemma3:4b", "gemma3:12b"],
      "noKey": true
    }
  ],
  "defaultProvider": "gemini",
  "defaultModel": "gemini-2.5-flash"
}
```
- **Quy tắc nền cho mọi Agent Session (`data/skills/00_omniide_core.md`)**: Bắt buộc tuân thủ 4 nguyên tắc bất biến: (1) Zero-`C:`-Leak Isolation, (2) Reuse Built-In `toolchains/` & `core-native.dll`, (3) RAM Ceiling `<= 5.0 GB` / Idle Target `<= 1.5 GB`, (4) Disk Budget `< 30 GB` & xóa sạch `data/temp_build/`.

---

### 7.4. Embedded CDP DevTools Bridge & Chu trình Kiểm toán DevSecOps (`cdp_bridge.go` & `sec_audit.go`)

1. **CDP Bridge (`harness/internal/devsecops/cdp_bridge.go` — 415 dòng)**:
   - Tauri Desktop (`pty_manager.rs`) bật sẵn `--remote-debugging-port=9222` trên WebView2 cố định.
   - Khi gọi `POST /api/devsecops/cdp/attach` (mặc định port `9222`), `CdpBridge` truy vấn `http://127.0.0.1:9222/json`, chọn target `"page"`, kết nối WebSocket (`github.com/coder/websocket`, giới hạn frame `4 MB`), bật **`Runtime.enable`**, **`Network.enable`** và **`DOM.getDocument`**.
   - Thu thập theo thời gian thực mọi lỗi `console.error` / `exceptionThrown` (`ConsoleMessage`), HTTP response error (`NetworkRecord`), hỗ trợ evaluate JS qua `?eval=<biểu_thức>` và cấp thẳng dữ liệu cho `@DevTools` trong Agent Dock.

   Ví dụ phản hồi thực tế của `GET /api/devsecops/cdp?port=9222&eval=document.title`:
   ```json
   {
     "session": { "targetId": "9B2C...", "port": 9222, "title": "OmniIDE Live Preview", "url": "http://127.0.0.1:51234/", "attached": true },
     "console": [
       { "level": "error", "text": "Uncaught TypeError: Cannot read properties of null", "url": "http://127.0.0.1:51234/app.js", "line": 42, "timestamp": "2026-11-27T21:55:00Z" }
     ],
     "network": [
       { "requestId": "req-11", "method": "GET", "url": "http://127.0.0.1:51234/api/notes", "status": 500, "durationMs": 12.4 }
     ],
     "targets": [{ "id": "9B2C...", "title": "OmniIDE Live Preview", "type": "page", "url": "http://127.0.0.1:51234/", "webSocketDebuggerUrl": "ws://127.0.0.1:9222/devtools/page/9B2C..." }],
     "evalResult": "OmniIDE Live Preview"
   }
   ```

2. **Closed-Loop DevSecOps Audit (`harness/internal/devsecops/sec_audit.go` — 219 dòng)**:
   - Mô hình hóa quy trình kiểm toán 5 pha (`build` -> `deploy_sim` -> `red_team` -> `blue_team_patch` -> `verify`) qua endpoint `POST /api/devsecops/audit`.
   - `RunRedTeam()` tự động bắn các bài kiểm tra bảo mật thực chiến vào URL Live Server hoặc Worker đang chạy (kiểm tra thiếu `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, lỗi CORS `Allow-Origin: *` + `Allow-Credentials: true`, canary Reflected XSS `?q=<omni_xss_probe_99>`, lỗi SQLi stack-trace và console exceptions từ CDP).

   Ví dụ báo cáo `AuditReport` trả về khi phát hiện thiếu Security Header:
   ```json
   {
     "startedAt": "2026-11-27T21:56:10+07:00",
     "targetUrl": "http://127.0.0.1:51234",
     "stage": "verify",
     "passed": true,
     "findings": [
       {
         "id": "hdr-missing-content-security-policy",
         "severity": "medium",
         "title": "Missing security header: Content-Security-Policy",
         "target": "http://127.0.0.1:51234",
         "evidence": "HTTP 200 response omitted Content-Security-Policy header",
         "remediation": "w.Header().Set(\"Content-Security-Policy\", \"default-src 'self'; script-src 'self' 'unsafe-inline'\")"
       }
     ]
   }
   ```

---

## CHƯƠNG 8: THAM CHIẾU TOÀN BỘ API NỘI BỘ & GIAO THỨC IPC / JSON-RPC / SSE

### 8.1. Cơ chế Bảo mật & Xác thực Cục bộ (`auth.Middleware` & `/bootstrap.json`)

- Toàn bộ API HTTP và WebSocket trên `harness-daemon.exe` (mặc định `127.0.0.1:4321`, cổng thực tế do Rust `harness::pick_port()` cấp phát ngẫu nhiên nếu cổng mặc định bận) được bọc bởi `auth.Middleware` (`harness/internal/auth/auth.go`):
  - **Header xác thực bắt buộc**: `X-Omni-Token: <token>` hoặc `Authorization: Bearer <token>` (hoặc query `?token=` với WebSocket/SSE từ `EventSource`). So khớp bằng `subtle.ConstantTimeCompare`.
  - **Kiểm tra Origin**: Chỉ chấp nhận loopback (`127.0.0.1`, `localhost`, `tauri.localhost`, `https://tauri.localhost`) hoặc origin dev được cấp phép.
  - **Cơ chế khám phá Token**: Khi khởi chạy cùng `OmniIDE.exe` / `omni-server.exe`, Frontend lấy cấu hình kết nối qua RPC `app.info` -> `info.harness: { url, token }` hoặc endpoint `GET /bootstrap.json`. Khi chạy `harness-daemon.exe` thủ công, token tự sinh được ghi với quyền `0600` tại **`data/run/harness.json`**.

---

### 8.2. Tham chiếu Toàn bộ HTTP / SSE Endpoints của `harness-daemon.exe`

#### Nhóm 1: Hệ thống lõi, Smart Router & MCP Multiplexer (`main.go`)

| Method | Path | Tham số Request / Query / Body | Response Schema / Hành vi |
| :---: | :--- | :--- | :--- |
| `GET` | `/healthz` | Không | `{"ok": true, "version": "...", "pid": 1234, "workspace": "...", "clients": 1}` |
| `WS` | `/ws` | WebSocket JSON-RPC 2.0 (xem Mục 8.3) | Luồng 2 chiều JSON-RPC + broadcast sự kiện |
| `POST` | `/mcp` | JSON-RPC 2.0 chuẩn MCP (`initialize`, `tools/list`, `tools/call`) | Kết quả thực thi tool MCP qua `mcp.NewHandler(hub)` |
| `*` | `/router/{provider}/{subpath}` | Payload chuẩn OpenAI/Anthropic/Gemini gốc | Proxy tự động chèn key từ Vault & xoay vòng quota trong Pool |
| `POST` | `/v1/chat/completions` | Body OpenAI Chat Completions JSON | Alias trỏ thẳng `rt.ProxyTo("openai", "/v1/chat/completions")` |
| `POST` | `/v1/messages` | Body Anthropic Messages JSON | Alias trỏ thẳng `rt.ProxyTo("anthropic", "/v1/messages")` |
| `POST` | `/internal/workspace` | `{"path": "<abs_dir>"}` hoặc `{"workspace": "<abs_dir>"}` | `204 No Content` — Cập nhật workspace cho MCP Hub, `toolsExec` & warm-up `ACPPool` |
| `POST` | `/internal/shutdown` | Empty POST | `204 No Content` — Thoát daemon an toàn |

#### Nhóm 2: Auth & Antigravity CLI (`v2_routes.go`)

| Method | Path | Body / Query Schema | Response JSON / Mã lỗi |
| :---: | :--- | :--- | :--- |
| `GET` | `/api/auth/status` | Query tùy chọn: `?project=<dir>` | `{ authenticated, oauthConnected, authMode, agyAvailable, agyPath, agyVersion, agyConfigDir, endpointStatus, requiresManualCode, hasApiKey, maskedApiKey, clientId, usingDefaultClientId, redirectUri, hasClientSecret, expired, expiry, email, accountEmail, fullName, givenName, avatarUrl, tier, vaultPath, pendingUrl, authUrl, lastError }` |
| `POST` | `/api/auth/login` | Empty POST | `200`: `{ ok: true, status, mode: "agy_cli", agyAvailable, agyPath, agyVersion, requiresManualCode: true, authUrl, vaultPath }` (hoặc `ok: false, status: "canceled"` / `"error"`) |
| `POST` | `/api/auth/manual-callback` | `{"callbackUrl": "https://antigravity.google/oauth-callback?code=..."}` hoặc `{"code": "..."}` | `200`: `{ ok: true, authenticated: true, oauthConnected: true, email, fullName, givenName, avatarUrl, tier }`; `400`: `{"ok":false,"error":"..."}` |
| `POST` | `/api/auth/open-browser` | `{"url": "https://accounts.google.com/..."}` (`authUrl`) | `200`: `{ ok: true, opened }`; chỉ cho phép domain Google/Antigravity/loopback (`400` nếu URL lạ) |
| `GET` | `/api/antigravity/models-usage` | Query: `?refresh=1` (ép gọi live `/usage` & `/model` qua `agy`) | Trả danh sách model khả dụng + dữ liệu `5h limit` / `Weekly limit` cho `Gemini Models` và `Claude and GPT models` |
| `POST` | `/api/antigravity/select-model` | `{"model": "<id>", "effort": "Low\|Medium\|High\|XHigh"}` | `200`: `{ ok: true, activeModel, activeEffort }` |
| `POST` | `/api/auth/config` | `{ clientId?, clientSecret?, redirectUri?, geminiApiKey? }` | Lưu mã hóa vào `data/config/auth.enc`; trả `{ ok, authenticated, hasApiKey, maskedApiKey, clientId, redirectUri, vaultPath }` |
| `POST` | `/api/auth/logout` | Empty POST | Gọi `acpPool.LogoutAll`, đóng toàn bộ worker `agy acp`, xóa phiên auth -> `{ ok: true, authenticated: false }` |

#### Nhóm 3: Antigravity Agent, Sessions, Permissions & Diff/Grep (`v2_routes.go`)

| Method | Path | Body / Query Schema | Response JSON / SSE Stream |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/agent/chat` | `{ project, sessionId, model, effort, prompt, apiKey?, chips?: ContextChip[] }` | **`text/event-stream` (SSE)**: phát các event chuẩn hóa theo bảng 8.2.1; tự động lưu turn vào `.omni/sessions/{id}.json` & xóa cache usage |
| `POST` | `/api/agent/cancel` | `{"project": "...", "sessionId": "..."}` | Gửi `session/cancel` tới `ACPPool` & cancel context -> `{ cancelled: true\|false }` |
| `POST` | `/api/agent/permission` | `{"permissionId": "perm-...", "optionId": "...", "allow": true\|false}` | Giải phóng `session/request_permission` đang đợi -> `{ ok: true\|false }` |
| `GET` | `/api/agent/sessions` | Query: `?project=<dir>` | `{ ok: true, project, sessions: SessionSummary[] }` |
| `POST` | `/api/agent/sessions` | `{ project, id?, title?, model?, effort? }` | `{ ok: true, session: StoredSession }` |
| `GET` | `/api/agent/sessions/{id}` | Query: `?project=<dir>` | `200`: `{ ok: true, session: StoredSession }`; `404` nếu không tồn tại |
| `DELETE` | `/api/agent/sessions/{id}` | Query: `?project=<dir>` | `{ ok: true, id }` — Xóa tệp session `.json` khỏi `.omni/sessions/` |
| `GET` | `/api/agent/files` | Query: `?project=<dir>&q=<filter>&limit=40` (`<=200`) | `{ project, files: [{ path, name }] }` phục vụ menu `@` Mention |
| `GET` | `/api/agent/skills` | Không | `{ skills: [...] }` nạp từ `data/skills/*.md` |
| `POST` | `/api/agent/diff/preview` | `{ path, target?, replacement?, newContent? }` hoặc `{ oldContent, newContent }` | Trả proposal kèm Unified Diff Hunks từ C++ `core-native.dll` (`omni_diff_json_hunks`) |
| `POST` | `/api/agent/diff/apply` | `{"path": "...", "content": "..."}` | `{ ok: true, path }` |
| `GET`/`POST` | `/api/agent/grep` | `{"root": "...", "pattern": "..."}` hoặc `?root=...&pattern=...` | `{ engine: "cpp-native\|go-fallback", matches: [{ file, line, column, preview }] }` |

##### Bảng 8.2.1: Chi tiết 9 Sự kiện SSE của `POST /api/agent/chat`

| Event Name (`event:`) | Ý nghĩa | Các trường dữ liệu chính trong `data:` (`StreamEvent`) |
| :--- | :--- | :--- |
| `thinking` | Khối suy luận nội tâm của Agent (đẩy vào `ThinkingCard`) | `sessionId`, `acpSessionId`, `text` |
| `text` | Đoạn văn bản Markdown trả lời chính | `sessionId`, `acpSessionId`, `text` |
| `tool_call` | Agent bắt đầu gọi một công cụ | `sessionId`, `acpSessionId`, `toolCallId`, `toolName`, `toolKind`, `title`, `target`, `status` (`running`), `args` |
| `tool_call_update` | Cập nhật tiến độ, kết quả hoặc diff từ ACP tool | `toolCallId`, `toolKind`, `title`, `target`, `status` (`running\|done\|error`), `result`, `diffLines`, `added`, `removed`, `isError` |
| `tool_result` | Kết quả trả về của công cụ (chế độ Orchestrator API key) | `toolCallId`, `toolName`, `result`, `diffLines`, `added`, `removed`, `isError` |
| `permission_request` | `agy acp` tạm dừng chờ người dùng duyệt **Allow / Deny** | `sessionId`, `acpSessionId`, `permissionId`, `toolCallId`, `toolName`, `toolKind`, `title`, `target`, `options` |
| `session_title` | ACP cập nhật tự động tiêu đề cuộc hội thoại | `sessionId`, `acpSessionId`, `title` |
| `usage` | Thống kê token sử dụng của lượt chat | `sessionId`, `acpSessionId`, `inputTok`, `outputTok` |
| `error` / `done` | Lỗi thực thi hoặc kết thúc luồng SSE | `sessionId`, `acpSessionId`, `text` (với `error`), `isError` |

#### Nhóm 4: Runner, Live Server, Cloud Simulators, System RAM, Wallpaper, DevSecOps & MCP (`v2_routes.go`)

| Method | Path | Query / Body Schema | Response Schema |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/runner/single` | `{ filePath, language?, args?, stdin?, timeout? }` (Header `Accept: text/event-stream` nếu muốn SSE) | `{ exitCode, stdout, stderr, durationMs, command, tempCleaned }` |
| `POST` | `/api/live/start` | `{ id?, rootDir, entry?, mode?: "static"\|"react_vite", port? }` | `LiveServerState`: `{ id, mode, rootDir, entry, url, port, pid, running, revision }` |
| `POST` | `/api/live/stop` | `{"id": "<server_id>"}` | `{"ok": true, "id": "..."}` |
| `GET` | `/api/live/status` | Không | `{"servers": LiveServerState[]}` |
| `GET` | `/api/live/events` | SSE Stream | Sự kiện `ready` (`{"ok":true}`) và `reload` (`{ serverId, file, revision, ts }`) |
| `POST` | `/api/sim/cloudflare/deploy` | `{ name, entryFile, script?, route?, d1Binding?, envVars? }` | `WorkerStatus`: `{ name, running, url, d1Binding, dbPath, pid }` |
| `POST` | `/api/sim/cloudflare/stop` | `{"name": "..."}` | `{"ok": true, "name": "..."}` |
| `GET` | `/api/sim/cloudflare/workers` | Không | `{"workers": WorkerStatus[]}` |
| `POST` | `/api/sim/cloudflare/d1/query` | `{"dbName": "...", "sql": "...", "params"?: [...]}` | `{"ok": true, "dbName": "...", "rows": [...]}` |
| `POST` | `/api/sim/vps/route` | `{"prefix": "/api", "upstream": "http://127.0.0.1:8080", "enableTls"?: false}` | `{"ok": true, "gatewayUrl": "http://127.0.0.1:...", "routes": [...]}` |
| `POST` | `/api/sim/vps/unit` | `{"action": "add\|start\|stop\|logs", "name"?, "lines"?, "spec"?: UnitSpec}` | Trả `units`, `UnitStatus`, hoặc `{"lines": string[]}` |
| `GET` | `/api/sim/vps/status` | Không | `{"gatewayUrl": "...", "routes": [...], "units": [...]}` |
| `GET` | `/api/system/ram` | Không | `RamSnapshotV2` (`totalRssMb`, danh sách tiến trình, `limits`) |
| `POST` | `/api/system/cleanup` | Query tùy chọn: `?all=1` (dừng cả mọi Live Server) | `{"ok": true, "reclaimed": string[], "snapshot": RamSnapshotV2}` |
| `GET` | `/api/theme/wallpaper` | Query tùy chọn: `?name=...` hoặc `?file=...` | Stream tệp ảnh/video nền từ `data/themes/` |
| `POST` | `/api/theme/wallpaper` | `multipart/form-data` (`file`, `opacity`, `blur`) hoặc JSON (`sourcePath` \| `dataBase64` \| `name` \| `clear: true`) | Lưu vào `data/themes/` & đồng bộ `data/config/settings.json` -> `{ ok, filename, path, settingsPath, url }` |
| `POST` | `/api/devsecops/audit` | `{"targetUrl": "http://127.0.0.1:..."}` | `AuditReport`: `{ startedAt, targetUrl, stage, passed, findings }` |
| `POST` | `/api/devsecops/cdp/attach` | `{"port": 9222}` | `CdpSessionInfo`: `{ targetId, port, title, url, attached }` |
| `GET` | `/api/devsecops/cdp` | Query: `?port=9222&eval=<js_expr>` | `{ session, console, network, targets, evalResult?, evalError? }` |
| `GET` | `/api/mcp/presets` | Không | `{"connectors": ConnectorProfile[]}` |
| `POST` | `/api/mcp/toggle` | `{"kind": "cloudflare\|google_drive\|github\|cdp_devtools", "enabled"?: bool, "startAuth"?: bool}` | `{"ok": true, "authUrl": "...", "connectors": ConnectorProfile[]}` |

---

### 8.3. Tham chiếu 20 WebSocket JSON-RPC Methods trên `/ws` (`main.go`)

Kết nối qua `ws://127.0.0.1:<harness_port>/ws?token=<token>` (hoặc qua proxy `ws://127.0.0.1:1420/harness/ws` của `omni-server`):

| Nhóm | Method | Tham số (`params`) & Chức năng chính |
| :--- | :--- | :--- |
| **Chat & Git AI** | `chat.send` | `ChatParams` -> khởi chạy `rt.Chat()` bất đồng bộ, trả `{ requestId, sessionId }` |
| | `agent.commit_message` | `{ diff, provider, model }` (cắt tại 24,000 ký tự) -> sinh Conventional Commit `{ message, provider, model }` |
| | `chat.cancel` | `{ requestId }` -> hủy lượt router `{ cancelled: bool }` |
| | `chat.sessions` | Liệt kê 100 session gần nhất trong `data/state.db` |
| | `chat.history` | `{ sessionId }` -> tải tin nhắn của session từ SQLite |
| | `chat.delete` | `{ sessionId }` -> xóa session trong `data/state.db` |
| **Providers** | `providers.list` | Trả nội dung cấu hình `data/config/providers.json` |
| | `providers.save` | Ghi cấu hình `router.Config` mới vào `providers.json` |
| **MCP Hub** | `mcp.status` | `{ logs: bool }` -> trạng thái kết nối tất cả server MCP & workspace |
| | `mcp.tools` | Liệt kê toàn bộ tool MCP đang hoạt động |
| | `mcp.call` | `{ name, args }` -> thực thi tool MCP (`{ text, isError }`) |
| | `mcp.reload` | Tải lại `data/config/mcp_registry.json` và restart server nếu đổi |
| | `mcp.registry.get` | Đọc raw JSON của `data/config/mcp_registry.json` |
| | `mcp.registry.set` | `{ text }` -> kiểm chứng JSON hợp lệ, ghi file và gọi `hub.Reload()` |
| | `mcp.confirm.reply` | `{ id, allow }` -> trả lời yêu cầu duyệt tool terminal từ AI |
| **Keys & Secrets** | `keys.list` | Danh sách stats key pool (đã che bí mật) & tên các secret |
| | `keys.add` | Thêm `APIKey` mới vào `data/config/keys.enc` & broadcast `quota.update` |
| | `keys.update` | `{ id, label?, rpm?, tpm?, rpd?, disabled?, resetCooldown? }` |
| | `keys.remove` | `{ id }` -> xóa key khỏi Vault & Pool |
| | `secrets.set` | `{ name, value }` -> lưu secret (như `CLOUDFLARE_API_TOKEN`) vào `keys.enc` |

- **4 Sự kiện Broadcast từ `/ws` tới tất cả cửa sổ UI**: `mcp.confirm`, `mcp.confirm.closed`, `mcp.status`, `quota.update`.

#### 8.3.1. Danh mục 17 Built-in Tools trong MCP Hub (`harness/internal/mcp/builtin.go`)

| Tên Tool (`name`) | Nhóm chức năng | Mô tả & Hành vi thực tế |
| :--- | :--- | :--- |
| `read_file` | Workspace FS | Đọc tệp văn bản trong workspace (`start_line` / `max_lines` cho tệp lớn) |
| `write_file` | Workspace FS | Tạo mới hoặc ghi đè tệp trong workspace |
| `edit_file` | Workspace FS | Thay thế đoạn văn bản chính xác (`old_text`, hỗ trợ `replace_all`) |
| `list_directory` | Workspace FS | Liệt kê tệp và thư mục con |
| `find_files` | Workspace Search | Tìm tệp theo glob pattern (ví dụ `*.rs`, `test_*.py`) |
| `search_files` | Workspace Search | Tìm biểu thức chính quy xuyên workspace (`path:line: text`) |
| `fetch` | Web Built-in | Tải trang web / API URL và trích xuất văn bản sạch |
| `search` | Web Built-in | Tìm kiếm web (DuckDuckGo) trả tiêu đề, URL & snippet |
| `run_command` | Terminal (Confirm) | Chạy lệnh shell trong workspace (**luôn bật modal `mcp.confirm` chờ duyệt**) |
| `cf_d1_list` / `cf_d1_query` | Cloudflare MCP | Liệt kê & thực thi SQL trên Cloudflare D1 qua REST v4 (dùng secret Vault) |
| `cf_workers_list` / `cf_pages_list` / `cf_kv_list` | Cloudflare MCP | Liệt kê Workers scripts, Pages projects & KV namespaces |
| `gcp_storage_list` / `gcp_compute_list` / `gcp_logs_read` | GCP MCP | Liệt kê GCS buckets, Compute instances & đọc Cloud Logging |

---

### 8.4. Tham chiếu Toàn bộ Rust Core RPC Methods, Core Events, Tauri IPC & `omni-server`

#### A. 2 Lệnh Tauri IPC (`crates/omni-tauri/src/main.rs`)
1. `invoke("rpc", { method: string, params: Value })`: Chuyển tiếp đồng bộ trên worker thread vào `Core::dispatch(method, params)`.
2. `invoke("import_wallpaper", { source_path: string })`: Tương đương gọi `Core::dispatch("theme.import", { path: source_path })` sao chép ảnh/video vào `data/themes/`.

#### B. Bảng Chi tiết Đầy đủ 60+ Rust Core RPC Methods (`crates/omni-core/src/lib.rs`)

| Method (`dispatch`) | Tham số đầu vào (`params`) | Kết quả trả về (`result`) / Hành vi |
| :--- | :--- | :--- |
| `app.info` | `{}` | `{ name, version, mode, platform, arch, pid, root, data, themes, dev, workspace, workspaceName, recent, harness, native, warnings }` |
| `app.memory` | `{}` | Snapshot mới nhất của `watchdog.rs` (tổng MB RSS & chi tiết process tree) |
| `env.report` | `{}` | `{ root, isolated, tools, leaks, warnings }` kiểm toán Zero-C-Leak |
| `env.vars` | `{}` | Mảng `[{ name, value }]` (che `TOKEN` thành `"•••"`) |
| `workspace.open` | `{ path }` | Đổi root cho FS watcher, Git, LSP, gửi `/internal/workspace` cho Go -> trả `app.info` |
| `settings.get` / `settings.set` | `{}` / `{ ...partial }` | Đọc hoặc merge đệ quy cấu hình vào `data/config/settings.json` |
| `state.get` / `state.set` | `{ scope, key }` / `{ scope, key, value }` | Đọc/lưu trạng thái phiên (tabs, test cases, recent) vào `data/config/state.json` |
| `fs.roots` / `fs.list` / `fs.stat` | `{ path?, showHidden? }` | Liệt kê ổ đĩa Windows, cây thư mục và metadata tệp |
| `fs.read` / `fs.readBinary` / `fs.write` | `{ path, content? }` | Đọc text UTF-8, đọc base64 binary và ghi tệp xuống workspace |
| `fs.create` / `fs.mkdir` / `fs.rename` / `fs.delete` | `{ path, newPath? }` | Thao tác CRUD tệp/thư mục với đường dẫn sạch (`strip_verbatim`) |
| `search.files` / `search.text` / `search.cancel` | `{ query, pattern?, regex?, caseSensitive?, id }` | Quét tệp/nội dung đa luồng qua crate `ignore`, stream `search.result` & `search.done` |
| `pty.shells` / `pty.list` | `{}` | Liệt kê các shell có sẵn (`pwsh`, `bash`, `cmd`) và danh sách terminal đang mở |
| `pty.spawn` / `pty.attach` | `{ shell?, cwd?, cols, rows, env? }` / `{ id }` | Tạo hoặc kết nối lại PTY (`cmd.env_clear()` + `omni-shell-init.ps1` + CLI router vars) |
| `pty.write` / `pty.resize` / `pty.kill` | `{ id, data? }` / `{ id, cols, rows }` | Gửi phím nhập liệu, đổi kích thước terminal hoặc tắt session |
| `run.start` / `run.tests` / `run.cancel` | `{ id, path, language?, cases?, timeLimitMs? }` | Chạy `F5` tương tác qua PTY hoặc chấm hàng loạt test case (`AC/WA/TLE/RE/OK`) |
| `lsp.status` / `lsp.send` / `lsp.sleep` / `lsp.restart` | `{ lang?, method?, params? }` | Trạng thái 4 LSP, gửi gói LSP JSON-RPC (tự wake nếu sleeping), ép ngủ hoặc restart |
| `git.status` / `git.diff` / `git.stage` / `git.unstage` | `{ path?, staged? }` | Xem trạng thái Git, diff chi tiết, stage/unstage từng file hoặc tất cả |
| `git.commit` / `git.discard` / `git.init` / `git.sync` | `{ message?, remote? }` | Tạo commit, hủy thay đổi, khởi tạo repo và pull/push |
| `git.log` / `git.show` / `git.fileAt` / `git.undo` | `{ limit?, hash?, path? }` | Lịch sử commit, xem commit & Time Machine khôi phục tệp tại thời điểm cũ |
| `git.branches` / `git.checkout` / `git.branch.create` / `git.branch.delete` / `git.remote.set` / `git.pendingPatch` | `{ name?, url?, path? }` | Quản lý nhánh, chuyển nhánh, đặt remote origin và lấy patch chờ |
| `kernel.start` / `kernel.list` | `{ notebook }` / `{}` | Khởi chạy hoặc liệt kê tiến trình `bin/py-kernel.py` gắn theo đường dẫn `.ipynb` |
| `kernel.execute` / `kernel.interrupt` / `kernel.shutdown` | `{ notebook, cellId, code }` | Thực thi ô code Python, gửi `SIGINT` ngắt cell kẹt hoặc tắt kernel |
| `kernel.page` / `kernel.variables` | `{ notebook, tableId, offset, limit }` | Phân trang DataFrame (`TABLES`) và liệt kê biến trong namespace Python |
| `viewer.open` / `viewer.rows` / `viewer.search` / `viewer.close` | `{ path?, id?, start?, count?, query? }` | Mở, đọc từng lát cắt và tìm kiếm tệp CSV/JSONL đa GB qua C++ `omni_index_*` |
| `diff` / `outline` | `{ a, b }` / `{ language, source }` | Tính diff từng dòng & trích AST symbol qua `core-native.dll` |
| `theme.list` / `theme.import` | `{}` / `{ path? \| (name, dataBase64) }` | Liệt kê ảnh/video trong `data/themes/` và nhập mới (`<= 50 MB`) |

#### C. 17 Rust Core Events (`omni://event` trong Tauri hoặc WS push trong `omni-server`)
`fs.changed`, `harness.status`, `workspace.changed`, `pty.data`, `pty.exit`, `run.status`, `run.output`, `run.case`, `lsp.status`, `lsp.message`, `kernel.msg`, `kernel.exit`, `search.result`, `search.done`, `watchdog.stats`, `watchdog.action`, `watchdog.alert`.

#### D. Các Endpoint của Headless Server `bin/omni-server.exe` (`crates/omni-server/src/main.rs`)
- `GET /bootstrap.json`: Cấp thông tin khởi tạo & token phiên cho client trình duyệt.
- `WS /core`: Cầu nối WebSocket JSON-RPC tới `Core::dispatch` + stream 17 Core Events.
- `WS /harness/ws`: Proxy WebSocket song công tới `harness-daemon/ws` kèm token nội bộ.
- `GET /asset?path=<file>`: Phục vụ tệp nhị phân/media an toàn trong workspace & `data/themes/`.
- `GET /*`: Phục vụ giao diện React `dist/` (`index.html` fallback).

---

### 8.5. Đặc tả Giao thức ACP (`agy acp --stdio`) JSON-RPC 2.0 (`acp_daemon.go`)

Go `ACPPool` khởi chạy `agy.exe acp --stdio --disable-telemetry --gemini-dir <abs_gemini_dir>` với `cmd.Dir = projectRoot` và trao đổi các thông điệp JSON-RPC 2.0 phân tách theo từng dòng (`\n`):

1. **`initialize` (Go -> `agy acp`)**:
   ```json
   {
     "jsonrpc": "2.0", "id": 1, "method": "initialize",
     "params": {
       "protocolVersion": 1,
       "clientInfo": { "name": "OmniIDE", "version": "2.0.0" },
       "clientCapabilities": {
         "fs": { "readTextFile": false, "writeTextFile": false },
         "terminal": false
       }
     }
   }
   ```
   `agy acp` trả về `agentCapabilities` cho biết có hỗ trợ `loadSession` và `auth.logout` hay không.

2. **`session/new` hoặc `session/load` (Go -> `agy acp`)**:
   Khi tạo phiên mới hoặc tiếp tục phiên có sẵn (`acpSessionID`), `ensureSession()` gọi `session/new` (truyền `cwd: projectRoot`) hoặc `session/load` (truyền `sessionId`, `cwd`), thu hồi `sessionId`, tier tài khoản và danh sách `availableModels`.

3. **`session/set_model` (Go -> `agy acp`)**:
   ```json
   {
     "jsonrpc": "2.0", "id": 3, "method": "session/set_model",
     "params": { "sessionId": "<acp_sid>", "modelId": "<resolved_model_id>" }
   }
   ```

4. **`session/prompt` (Go -> `agy acp`)**:
   ```json
   {
     "jsonrpc": "2.0", "id": 4, "method": "session/prompt",
     "params": {
       "sessionId": "<acp_sid>",
       "prompt": [{ "type": "text", "text": "<expanded_prompt_with_chips>" }]
     }
   }
   ```

5. **`session/update` (Notification `agy acp` -> Go)**:
   Trong khi đang xử lý `session/prompt`, `agy` gửi liên tiếp các JSON-RPC notification mang `params.update.sessionUpdate` thuộc một trong 6 loại:
   - `"agent_thought_chunk"` / `"thought"` -> `EventThinking`
   - `"agent_message_chunk"` / `"message"` -> `EventText`
   - `"tool_call"` -> `EventToolCall` (`toolCallId`, `kind`, `name`, `rawInput`)
   - `"tool_call_update"` -> `EventToolCallUpdate` (`status`, nội dung output & unified diff `Added`/`Removed`)
   - `"session_info_update"` -> `EventSessionTitle` (tự đặt tiêu đề ngắn gọn cho session)
   - `"usage_update"` -> `EventUsage` (`inputTokens`, `outputTokens`)

6. **`session/request_permission` (Reverse-RPC `agy acp` -> Go -> UI -> `agy acp`)**:
   `agy acp` gửi một JSON-RPC **Request** (có `id`) mang `toolCall` và mảng `options` (các phương án cấp quyền như `allow_once`, `allow_always`, `reject_once`). Go tạm dừng goroutine đọc kết quả tại `pendingPerms[permID]`, phát SSE `permission_request` lên `AgentPanel.tsx`. Khi người dùng bấm **Allow / Deny** qua `POST /api/agent/permission`, Go gọi `w.replyResult(reqID, ...)` trả về kết quả đúng chuẩn ACP cho `agy acp` tiếp tục thực thi.

7. **`session/cancel` (Notification Go -> `agy acp`) & `logout`**:
   Khi người dùng nhấn **Stop** hoặc hết context HTTP, Go gửi notification `{"jsonrpc":"2.0","method":"session/cancel","params":{"sessionId":"<acp_sid>"}}` (không có `id`). Khi người dùng **Sign Out**, `LogoutAll()` gọi RPC `logout` rồi đóng pipe & tiến trình.

---

### 8.6. Bộ Ví dụ Request / Response JSON & Luồng SSE / WS / Rust Core RPC Thực chiến

#### A. Luồng SSE Đầy đủ của một Lượt `POST /api/agent/chat`
Yêu cầu gửi lên (`X-Omni-Token` bắt buộc):
```json
{
  "project": "E:/omniIDE/workspace",
  "sessionId": "sess-1795712100",
  "model": "gemini-2.5-pro",
  "effort": "High",
  "prompt": "Kiem tra loi compile trong file main.cpp",
  "chips": [{ "kind": "terminal", "label": "Terminal", "content": "error: 'vector' was not declared" }]
}
```
Chuỗi sự kiện SSE (`Content-Type: text/event-stream`) trả về theo thời gian thực:
```text
event: thinking
data: {"kind":"thinking","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a","text":"Loi cho thay thieu #include <vector> trong main.cpp."}

event: tool_call
data: {"kind":"tool_call","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a","toolCallId":"call-1","toolName":"read_file","toolKind":"read","title":"Read main.cpp","target":"main.cpp","status":"running"}

event: permission_request
data: {"kind":"permission_request","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a","permissionId":"perm-a1b2c3","toolCallId":"call-2","toolName":"edit_file","toolKind":"edit","title":"Edit main.cpp","target":"main.cpp","options":[{"optionId":"allow_once","label":"Allow"}]}

event: tool_call_update
data: {"kind":"tool_call_update","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a","toolCallId":"call-2","toolKind":"edit","target":"main.cpp","status":"done","added":1,"removed":0,"diffLines":["--- a/main.cpp","+++ b/main.cpp","@@ -1,2 +1,3 @@","+#include <vector>"]}

event: text
data: {"kind":"text","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a","text":"Da bo sung `#include <vector>` vao dong dau cua `main.cpp`."}

event: usage
data: {"kind":"usage","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a","inputTok":842,"outputTok":156}

event: done
data: {"kind":"done","sessionId":"sess-1795712100","acpSessionId":"acp-9c8a"}
```

#### B. Ví dụ Nhóm Auth & Antigravity (`GET /api/auth/status`, `/login`, `/manual-callback`, `/models-usage`)

```json
// GET /api/auth/status?project=E:/omniIDE/workspace
{
  "authenticated": true,
  "oauthConnected": true,
  "authMode": "agy_cli",
  "agyAvailable": true,
  "agyPath": "toolchains/cli/agy.exe",
  "agyVersion": "1.5.18",
  "agyConfigDir": "data/config/agy",
  "endpointStatus": "ready",
  "requiresManualCode": false,
  "hasApiKey": false,
  "email": "developer@gmail.com",
  "fullName": "Nguyen Minh Tuan",
  "givenName": "Tuan",
  "tier": "Google AI Pro"
}
```

```json
// POST /api/auth/login -> Response:
{
  "ok": true,
  "status": "pending",
  "mode": "agy_cli",
  "agyAvailable": true,
  "agyPath": "toolchains/cli/agy.exe",
  "agyVersion": "1.5.18",
  "requiresManualCode": true,
  "authUrl": "https://accounts.google.com/o/oauth2/v2/auth?client_id=1071006060591-...",
  "vaultPath": "data/config/agy"
}
```

```json
// GET /api/antigravity/models-usage?refresh=1 -> Response khớp schema AntigravityModelsUsageV2 (src/lib/v2Types.ts):
{
  "source": "agy_cli",
  "agyAvailable": true,
  "agyPath": "toolchains/cli/agy.exe",
  "agyVersion": "1.5.18",
  "authenticated": true,
  "accountEmail": "developer@gmail.com",
  "activeModel": "gemini-2.5-pro",
  "activeEffort": "Medium",
  "models": [
    {
      "id": "gemini-2.5-pro",
      "name": "gemini-2.5-pro",
      "displayName": "Gemini 2.5 Pro",
      "group": "gemini",
      "defaultEffort": "Medium",
      "effortOptions": [
        { "id": "Low", "label": "Low" },
        { "id": "Medium", "label": "Medium" },
        { "id": "High", "label": "High" },
        { "id": "XHigh", "label": "XHigh" }
      ],
      "available": true
    },
    {
      "id": "claude-sonnet-4-5",
      "name": "claude-sonnet-4-5",
      "displayName": "Claude Sonnet 4.5",
      "group": "claude_gpt",
      "defaultEffort": "Medium",
      "available": true
    }
  ],
  "usage": [
    {
      "id": "gemini",
      "title": "Gemini Models",
      "weeklyLimit": { "percentLeft": 98, "resetText": "Resets in 6d", "known": true },
      "fiveHrLimit": { "percentLeft": 96, "resetText": "Resets in 4h 30m", "known": true }
    },
    {
      "id": "claude_gpt",
      "title": "Claude and GPT models",
      "weeklyLimit": { "percentLeft": 100, "resetText": "Full", "known": true },
      "fiveHrLimit": { "percentLeft": 100, "resetText": "Full", "known": true }
    }
  ],
  "updatedAt": 1795712300000
}
```

#### C. Ví dụ Single-File Runner, Live Server & System RAM (`v2_routes.go`)

```json
// POST /api/runner/single
{
  "filePath": "E:/omniIDE/workspace/sum.cpp",
  "language": "cpp",
  "stdin": "10 25\n"
}
// -> Response:
{
  "exitCode": 0,
  "stdout": "35\n",
  "stderr": "",
  "durationMs": 284,
  "command": "E:\\omniIDE\\toolchains\\cpp\\bin\\g++.exe -std=gnu++17 -O2 ...",
  "tempCleaned": true
}
```

```json
// POST /api/live/start
{ "rootDir": "E:/omniIDE/workspace/web", "entry": "index.html", "mode": "static" }
// -> Response:
{
  "id": "live-1795712500",
  "mode": "static",
  "rootDir": "E:/omniIDE/workspace/web",
  "entry": "index.html",
  "url": "http://127.0.0.1:53104",
  "port": 53104,
  "running": true,
  "revision": 1
}
```

#### D. Ví dụ WebSocket `/ws` JSON-RPC & Rust Core `/core` RPC

```json
// 1. Sinh thông điệp Commit AI qua WS /ws (main.go):
{ "jsonrpc": "2.0", "id": 10, "method": "agent.commit_message", "params": { "diff": "--- a/main.rs\n+++ b/main.rs\n+println!(\"ok\");", "provider": "gemini", "model": "gemini-2.5-flash" } }
// -> { "jsonrpc": "2.0", "id": 10, "result": { "message": "chore(core): add startup log in main", "provider": "gemini", "model": "gemini-2.5-flash" } }

// 2. Xác nhận công cụ MCP Terminal khi nhận broadcast mcp.confirm:
{ "jsonrpc": "2.0", "id": 11, "method": "mcp.confirm.reply", "params": { "id": "9f8e7d6c...", "allow": true } }

// 3. Mở tệp CSV khổng lồ phân trang bằng C++ omni_index_* qua Rust Core /core (viewer.rs):
{ "jsonrpc": "2.0", "id": 21, "method": "viewer.open", "params": { "path": "E:/omniIDE/workspace/big_data.csv" } }
{ "jsonrpc": "2.0", "id": 22, "method": "viewer.rows", "params": { "id": "v-1", "start": 0, "count": 100 } }

// 4. Chấm nhiều test-case C++ qua Rust Core /core (runner.rs):
{
  "jsonrpc": "2.0", "id": 23, "method": "run.tests",
  "params": {
    "id": "tests-1", "path": "E:/omniIDE/workspace/dijkstra.cpp", "timeLimitMs": 1000,
    "cases": [{ "id": "c1", "input": "4 4\n1 2 2\n1 3 5\n2 3 1\n3 4 3\n", "expected": "0 2 3 6" }]
  }
}
```

---

## CHƯƠNG 9: KIỂM TOÁN BẢO MẬT, ZERO-C-LEAK & QUẢN LÝ BỘ NHỚ (MEMORY WATCHDOG)

### 9.1. Bảng Tham chiếu Toàn bộ Biến Môi trường Cô lập Zero-C-Leak

Mỗi khi `Core::boot()` chạy `env_injector::inject()`, `pty.rs` tạo terminal (`cmd.env_clear()`), `omni-shell-init.ps1` khởi động PowerShell, hay `agy_cli.go` gọi `AgyIsolatedEnv()`, hệ thống áp dụng ma trận biến môi trường sau đây (mọi đường dẫn tự động giải phân giải tương đối từ `<OMNI_ROOT>`):

#### A. 5 Biến Ô nhiễm từ Máy chủ bị Tẩy sạch (`remove_var` / `Remove-Item Env:`)
`PYTHONPATH`, `PYTHONHOME`, `VIRTUAL_ENV` (chỉ nạp lại nếu project hiện tại có `.venv`), `CONDA_PREFIX`, `PIP_CONFIG_FILE`.

#### B. 35+ Biến Môi trường Được Tiêm Cứng vào Vùng Portable (`<OMNI_ROOT>/data/` & `<OMNI_ROOT>/toolchains/`)

| Nhóm | Biến môi trường | Giá trị đích trong vùng Portable | Mục đích bảo vệ |
| :--- | :--- | :--- | :--- |
| **Gốc & XDG** | `OMNI_ROOT` / `OMNI_DATA_DIR` | `<OMNI_ROOT>` / `<OMNI_ROOT>/data` | Neo mọi đường dẫn tương đối khi chạy trên USB/ổ đĩa bất kỳ |
| | `HOME` / `XDG_CONFIG_HOME` | `<OMNI_ROOT>/data/config` | Khóa file cấu hình CLI (`~/.config`, `~/.gitconfig`) |
| | `USERPROFILE` / `APPDATA` / `LOCALAPPDATA` | `<OMNI_ROOT>/data/config/profile` (+ `\AppData\Roaming`, `\AppData\Local`) | Chặn mọi thư viện Windows ghi dữ liệu vào `C:\Users\<Name>\AppData` |
| | `XDG_CACHE_HOME` / `TEMP` / `TMP` | `<OMNI_ROOT>/data/caches` / `data/caches/tmp` | Giữ toàn bộ file tạm biên dịch, socket, wheel tải về trong portable |
| | `XDG_DATA_HOME` / `XDG_STATE_HOME` | `data/share` / `data/state` | Cô lập state & data của công cụ chuẩn POSIX |
| **WebView2** | `WEBVIEW2_BROWSER_EXECUTABLE_FOLDER` | `<OMNI_ROOT>/runtime/webview2` | Ép dùng Fixed Runtime x64 đi kèm, không lệ thuộc Edge trên `C:` |
| | `WEBVIEW2_USER_DATA_FOLDER` | `<OMNI_ROOT>/data/webview_profile` | Giữ cache, IndexedDB, LocalStorage trình duyệt hoàn toàn trong `data/` |
| | `WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS` | `--remote-debugging-port=9222` | Mở cổng CDP nội bộ trên loopback cho DevSecOps |
| **Python & uv** | `UV_CACHE_DIR` / `UV_TOOL_DIR` | `data/caches/uv` / `data/caches/uv/tools` | Chặn `uv` tạo cache dưới `%LOCALAPPDATA%\uv` |
| | `UV_PYTHON_INSTALL_DIR` / `UV_SYSTEM_PYTHON` | `toolchains/py312/uv-pythons` / `1` | Cài/tìm Python trên chính `py312` của OmniIDE |
| | `PIP_CACHE_DIR` / `PIP_DISABLE_PIP_VERSION_CHECK` | `data/caches/pip` / `1` | Giữ HTTP wheel cache trong `data/caches/pip`, bỏ kiểm tra mạng chậm |
| | `PYTHONUSERBASE` / `PYTHONNOUSERSITE` | `data/caches/pyuser` / `1` | **Cấm Python đọc `C:\Users\*\AppData\Roaming\Python\site-packages`** |
| | `PYTHONPYCACHEPREFIX` / `PYTHONUTF8` / `PYTHONIOENCODING` | `data/caches/pycache` / `1` / `utf-8` | Đẩy `__pycache__` ra khỏi thư mục code/toolchain; ép UTF-8 trên Windows |
| **Rust & Go** | `CARGO_HOME` / `RUSTUP_HOME` | `data/caches/cargo` / `toolchains/rust/rustup` | Giữ crate registry và toolchain Rust 100% portable |
| | `GOROOT` / `GOPATH` / `GOCACHE` / `GOMODCACHE` | `toolchains/go`, `data/caches/go`, `go-build`, `go/pkg/mod` | Ngăn Go ghi vào `%USERPROFILE%\go` trên ổ `C:` |
| | `GOTELEMETRY` / `GOFLAGS` | `off` / `-buildvcs=false` | Tắt telemetry và tránh lỗi safe-directory trên USB |
| **Node & Git** | `NPM_CONFIG_CACHE` / `NPM_CONFIG_USERCONFIG` | `data/caches/npm` / `data/config/npmrc` | Ngăn `npm`/`npx` ghi `.npmrc` hay `_cacache` lên ổ `C:` |
| | `GIT_CONFIG_GLOBAL` / `GIT_CONFIG_NOSYSTEM` | `data/config/gitconfig` / `1` | Bỏ qua Git config hệ thống trên `C:` |
| **Shell & CLI** | `PSModulePath` / `POWERSHELL_UPDATECHECK` / `POWERSHELL_TELEMETRY_OPTOUT` | `toolchains/pwsh/Modules` / `Off` / `1` | Ngăn PowerShell 7 tải module từ `Documents\PowerShell` trên `C:` |
| | `DOTNET_CLI_HOME` | `data/caches/dotnet` | Cô lập .NET/telemetry nếu sử dụng tool phụ trợ |
| | `GEMINI_CLI_HOME` / `ANTIGRAVITY_HOME` | `data/config/agy` | Khóa cấu hình & trạng thái phiên `agy.exe` trong `data/config/agy/` |
| | `CODEX_HOME` / `CLAUDE_CONFIG_DIR` | `data/config/codex` / `data/config/claude` | Cô lập luôn các CLI agent phụ trợ khi mở trong Omni PowerShell |
| **CLI Router** | `ANTHROPIC_BASE_URL`, `OPENAI_BASE_URL`, `GEMINI_API_BASE`, `OMNI_MCP_URL` | `http://127.0.0.1:<harness_port>/router/...` & `/mcp` | Tự động định tuyến mọi AI CLI trong terminal dùng chung Vault & MCP |

---

### 9.2. Danh sách Đường dẫn Bị cấm Ghi & Quy trình Kiểm toán (`verify-zero-leak.ps1`)

#### 1. Các vị trí Tuyệt đối Bị cấm Ghi trên Máy chủ (`Forbidden Host Paths`)
- Toàn bộ cây người dùng ổ `C:`:
  - `C:\Users\<Username>\.cargo`, `C:\Users\<Username>\.rustup`
  - `C:\Users\<Username>\go`, `C:\Users\<Username>\.gitconfig`
  - `C:\Users\<Username>\.gemini`, `C:\Users\<Username>\.antigravity`
  - `C:\Users\<Username>\AppData\Local\pip`, `uv`, `go-build`, `Temp`, `Microsoft\EdgeWebView`
  - `C:\Users\<Username>\AppData\Roaming\npm`, `npm-cache`, `Python`
  - `C:\Users\<Username>\Documents\PowerShell`
- Khóa Registry hệ thống:
  - Không tự ghi khóa cấu hình lâu dài vào `HKLM\Software\*` hay `HKCU\Software\OmniIDE\*`.

#### 2. Cách thức hoạt động của `scripts/verify-zero-leak.ps1` (201 dòng) & Tab `RAM & Zero-Leak Audit`
1. **Chụp ảnh Baseline trước khi chạy (`Snapshot Host Paths`)**: Quét danh sách tệp, dung lượng và `LastWriteTime` tại các thư mục nhạy cảm trong `%USERPROFILE%`, `%APPDATA%`, `%LOCALAPPDATA%` trước khi khởi động IDE.
2. **Khởi động cô lập & Kiểm tra qua RPC thực tế**:
   - Đọc `env.report` từ `omni-server` hoặc Rust Core để xác nhận: `isolated == true`, mảng `leaks` hoàn toàn rỗng (`[]`), không có biến môi trường nào chứa đường dẫn bên ngoài `OMNI_ROOT` khi đối chiếu `env_injector::leak_check()`.
   - Đọc `app.memory` và `GET /api/system/ram` xác nhận mức RAM nhàn rỗi và tổng cây tiến trình nằm trong ngưỡng kiểm soát.
3. **So sánh Baseline sau khi tắt tiến trình (`Post-Run Diff`)**: Kiểm tra không có tệp mới sinh hoặc bị sửa đổi trong `%USERPROFILE%\.cargo`, `.rustup`, `.gemini`, `AppData\Local\pip`, `AppData\Roaming\npm`, `go`, `Documents\PowerShell`. Nếu phát hiện bất kỳ thay đổi nào ngoài vùng `OMNI_ROOT`, script trả về **Exit Code khác 0** và fail pipeline phát hành.

---

### 9.3. Cơ chế Quản lý Bộ nhớ (Dual Watchdog), Windows Job Object & Bảo mật Nội bộ

#### 1. Dual Memory Watchdog (Rust Core 2s + Go Harness 3s)

| Cơ chế | Rust Watchdog (`crates/omni-core/src/watchdog.rs`) | Go RAM Guard (`harness/internal/supervisor/ram_guard.go`) |
| :--- | :--- | :--- |
| **Chu kỳ lấy mẫu** | Mỗi **2 giây** (bằng crate `sysinfo`) | Mỗi **3 giây** (bằng Win32 `kernel32.dll` `K32GetProcessMemoryInfo` / `psapi.dll`) |
| **Phạm vi đo** | Toàn bộ cây tiến trình xuất phát từ `OmniIDE` PID | Tất cả tiến trình con của OmniIDE + danh sách chi tiết từng process |
| **Mục tiêu Idle / Soft Cap / Hard Cap** | `SOFT_LIMIT_MB = 4,200 MB` / `HARD_LIMIT_MB = 5,000 MB` | `IdleTargetMB = 1,500 MB`, `SoftLimitMB = 4,200 MB`, `HardLimitMB = 5,000 MB`, `IdleSleepTimeout = 5 phút` |
| **Hành động tự động** | > `4,200 MB`: gọi `lsp.sleep_lru()` (cooldown **8s**) phát `watchdog.action`<br>> `5,000 MB`: phát `watchdog.alert` cảnh báo UI | Expose `GET /api/system/ram` cho `ResourceGuardPill`; gọi `POST /api/system/cleanup` để ép giải phóng simulator/LSP rảnh + `runtime.GC()` + `debug.FreeOSMemory()` |

#### 2. Triệt tiêu Tiến trình Mồ côi & Cửa sổ Console Đen
- **Windows Job Object (`crates/omni-core/src/proc.rs`)**: Ngay khi `Core::boot` khởi tạo `JobGuard`, hàm `kill_children_on_exit()` gọi Win32 API `CreateJobObjectW` và `SetInformationJobObject` với cờ **`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`**, gán chính tiến trình hiện tại vào Job Object đó. Mọi tiến trình con cháu (`harness-daemon`, `clangd`, `rust-analyzer`, `gopls`, `pyright`, `py-kernel.py`, `pwsh.exe`, `agy.exe`) tự động kế thừa Job Object này. Ngay cả khi người dùng tắt ngang bằng Task Manager hoặc tiến trình cha bị crash, nhân Windows OS lập tức thu hồi 100% toàn bộ cây tiến trình con không để sót bất kỳ tiến trình zombie nào ăn RAM nền.
- **Ẩn tuyệt đối cửa sổ Console (`CREATE_NO_WINDOW`)**: Mọi lời gọi tiến trình con từ Rust (`crates/omni-core/src/proc.rs` -> `proc::quiet_command()`) và từ Go (`harness/internal/procutil/procutil_windows.go` -> `HideWindow(cmd)`) đều ép buộc `CreationFlags: 0x08000000` (`CREATE_NO_WINDOW`) và `HideWindow: true`, đảm bảo `agy.exe`, `g++`, `gopls`, `taskkill` hay `node.exe` chạy ngầm không bao giờ làm chớp cửa sổ đen trên màn hình người dùng.

#### 3. Thứ tự Thu hồi Đa Tiến trình khi Đóng Cửa sổ (`Core::shutdown` & `v2Runtime::Close`)
Khi người dùng nhấn nút `✕` đóng cửa sổ Tauri (`crates/omni-tauri/src/main.rs`) hoặc dừng `omni-server`:
1. `Core::shutdown()` gọi tuần tự: `pty.shutdown()` -> `kernels.shutdown()` -> `lsp.shutdown()` -> `harness.shutdown()`.
2. `harness.shutdown()` đóng ống `stdin` nối sang `harness-daemon.exe` (kích hoạt goroutine `--exit-on-stdin-close` trong `main.go`) và gọi `POST /internal/shutdown`.
3. `v2Runtime::Close()` gọi `acpPool.CloseAll()` giải phóng mọi `pendingPerms` đang treo và đóng pipe của từng `agy.exe acp`, rồi `hub.Close()` + `st.Close()` đóng MCP servers và `data/state.db`.
4. Cuối cùng, khi tiến trình cha thoát hoàn toàn, **Windows Job Object (`JobGuard`)** tự động quét diệt mọi tiến trình con còn sót ở cấp nhân Windows.

#### 3. Mã hóa Vault & Chống Truy cập Trái phép trên Loopback
- Dữ liệu khóa API và OAuth secrets được mã hóa **AES-GCM** trong `data/config/auth.enc` và `data/config/keys.enc` (khóa bảo vệ lưu cục bộ cô lập trong `data/config/`), tuyệt đối không gửi chuỗi secret thô lên Frontend React (`env.vars` che mọi giá trị có `TOKEN`; `keys.list` chỉ trả key ID, label và chỉ số RPM/TPM/RPD).
- Toàn bộ giao tiếp HTTP/WS nội bộ đều bind duy nhất trên địa chỉ `127.0.0.1` và yêu cầu session token ngẫu nhiên `X-Omni-Token`.

#### 4. Sơ đồ Kiến trúc Phòng vệ Đa tầng & Kiểm soát Tài nguyên

```mermaid
flowchart TD
    Boot["OmniIDE.exe / run_omniide.bat"] --> EnvLock["Lock WEBVIEW2_* & 35+ ENV vars into data/"]
    EnvLock --> ClearEnv["pty.rs env_clear() + xóa PYTHON*/VIRTUAL_ENV"]
    EnvLock --> JobObj["Windows Job Object: JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE"]
    EnvLock --> HideWin["CREATE_NO_WINDOW (0x08000000) cho mọi child proc"]

    subgraph Watchdogs["Giám sát Bộ nhớ Kép (Dual Watchdog)"]
        RustWD["Rust Watchdog (sysinfo, 2s)"] --> CheckSoft{"RAM >= 4,200 MB?"}
        CheckSoft -- "Yes" --> SleepLRU["lsp.sleep_lru() cooldown 8s -> watchdog.action"]
        RustWD --> CheckHard{"RAM >= 5,000 MB?"}
        CheckHard -- "Yes" --> AlertUI["watchdog.alert -> Cảnh báo UI"]
        GoGuard["Go RAM Guard (K32GetProcessMemoryInfo, 3s)"] --> CleanupAPI["GET /api/system/ram & POST /api/system/cleanup"]
    end

    subgraph Security["Bảo mật Nội bộ & Kiểm toán"]
        Vault["AES-GCM Vault (auth.enc / keys.enc)"]
        Loopback["Loopback 127.0.0.1 + X-Omni-Token + Origin Check"]
        AuditScript["verify-zero-leak.ps1 (Baseline Diff + env.report)"]
    end
```

#### 5. Mẫu Dữ liệu Phản hồi Kiểm toán Thực tế (`env.report` & `GET /api/system/ram`)

1. **Kết quả `env.report` qua Rust Core RPC (`/core` hoặc Settings `RAM & Zero-Leak Audit`)**:
   ```json
   {
     "root": "E:/omniIDE",
     "isolated": true,
     "tools": {
       "cpp": { "available": true, "path": "E:/omniIDE/toolchains/cpp/bin/g++.exe" },
       "rust": { "available": true, "path": "E:/omniIDE/toolchains/rust/bin/rustc.exe" },
       "go": { "available": true, "path": "E:/omniIDE/toolchains/go/bin/go.exe" },
       "python": { "available": true, "path": "E:/omniIDE/toolchains/py312/python.exe" },
       "node": { "available": true, "path": "E:/omniIDE/toolchains/node/node.exe" },
       "git": { "available": true, "path": "E:/omniIDE/toolchains/git/cmd/git.exe" },
       "pwsh": { "available": true, "path": "E:/omniIDE/toolchains/pwsh/pwsh.exe" }
     },
     "leaks": [],
     "warnings": []
   }
   ```

2. **Kết quả `GET /api/system/ram` & `POST /api/system/cleanup` (`RamSnapshotV2`)**:
   ```json
   {
     "timestamp": "2026-11-27T21:58:00+07:00",
     "totalRssMb": 872.4,
     "idleTargetMb": 1500,
     "limits": { "idleTargetMb": 1500, "softLimitMb": 4200, "hardLimitMb": 5000, "idleSleepTimeoutSec": 300 },
     "processes": [
       { "pid": 14210, "name": "OmniIDE.exe", "rssMb": 148.2, "role": "desktop_shell" },
       { "pid": 14388, "name": "msedgewebview2.exe", "rssMb": 412.6, "role": "webview2_ui" },
       { "pid": 14512, "name": "harness-daemon.exe", "rssMb": 38.4, "role": "go_daemon" },
       { "pid": 14890, "name": "clangd.exe", "rssMb": 164.0, "role": "lsp" },
       { "pid": 15104, "name": "agy.exe", "rssMb": 109.2, "role": "acp_agent" }
     ]
   }
   ```

3. **Các pha thực thi của `scripts/verify-zero-leak.ps1`**:

| Pha kiểm tra | Tác vụ PowerShell thực hiện | Tiêu chuẩn đạt (`PASS`) |
| :--- | :--- | :--- |
| **Phase 1: Host Snapshot (Before)** | Ghi nhận danh sách file & timestamp tại `%USERPROFILE%\.cargo`, `.rustup`, `go`, `.gitconfig`, `.gemini`, `AppData\Local\pip`, `AppData\Roaming\npm` | Hoàn tất baseline trước chạy |
| **Phase 2: Boot Isolated Core** | Bật `bin\omni-server.exe --no-auth --portable` (hoặc binary đã build) với môi trường `OMNI_ROOT` cô lập | Phản hồi `HTTP 200` trên `/bootstrap.json` |
| **Phase 3: Core Telemetry Audit** | Kết nối WebSocket `/core` gọi `env.report` & `app.memory` | `isolated == true`, `leaks.Count == 0`, `warnings.Count == 0`, RAM idle đúng ngưỡng |
| **Phase 4: Host Snapshot (After)** | Quét lại các thư mục trên ổ `C:` sau khi đóng server an toàn | **0 tệp mới / sửa đổi** trên phân vùng `C:\Users\*` |

---

## CHƯƠNG 10: HƯỚNG DẪN PHÁT TRIỂN, BIÊN DỊCH TỪ MÃ NGUỒN & ĐÓNG GÓI PHÁT HÀNH

### 10.1. Chuẩn bị Toolchain từ con số 0 (Chỉ khi dựng mới Workspace Dev)

Nếu clone mã nguồn thuần chưa có sẵn thư mục `toolchains/` và `runtime/`, chạy tập lệnh bootstrap một lần:
```bat
setup_all_in_one.bat
```
Tập lệnh này gọi `scripts/install-toolchains.ps1 -Root E:\omniIDE` để tải và giải nén toàn bộ 8 toolchain + WebView2 Fixed Runtime vào đúng cấu trúc portable mà không đụng tới ổ `C:`.

---

### 10.2. Quy trình Biên dịch Chi tiết Từng Tầng (5 Tầng)

Bạn có thể biên dịch tự động toàn bộ 5 tầng bằng script chính thức:
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "E:\omniIDE\scripts\build-all.ps1" -Root "E:\omniIDE"
```
Các cờ tùy chọn của `scripts/build-all.ps1` (264 dòng):
- `-UseHostTools`: Cho phép fallback sang MinGW ngoài (như `E:\msys2\ucrt64\bin`) ngoài các toolchain nội bộ.
- `-SkipTests`: Bỏ qua bước chạy unit test C++/Python/Go/Rust sau khi compile.
- `-WithTreeSitter`: Bật macro `-DOMNI_WITH_TREESITTER` khi biên dịch `core-native.dll`.
- `-SkipTauri`: Chỉ build `omni-server.exe`, bỏ qua đóng gói binary desktop `OmniIDE.exe`.
- `-SkipNpmInstall`: Không chạy `npm install` lại nếu `node_modules/` đã tồn tại.

#### Chi tiết Lệnh Biên dịch Thủ công từng Tầng (khi dev sửa riêng từng module):

Trước khi chạy lệnh thủ công từ PowerShell, luôn khóa biến môi trường trỏ về `toolchains/` và `data/caches/`:
```powershell
$Root = "E:\omniIDE"
$env:PATH = "$Root\toolchains\cpp\bin;$Root\toolchains\rust\bin;$Root\toolchains\go\bin;$Root\toolchains\py312;$Root\toolchains\py312\Scripts;$Root\toolchains\git\cmd;$Root\toolchains\node;$Root\toolchains\cli;$Root\bin;$env:SystemRoot\System32;$env:SystemRoot"
$env:RUSTUP_HOME = "$Root\toolchains\rust\rustup"
$env:CARGO_HOME = "$Root\data\caches\cargo"
$env:GOROOT = "$Root\toolchains\go"
$env:GOCACHE = "$Root\data\caches\go-build"
$env:GOMODCACHE = "$Root\data\caches\go\pkg\mod"
$env:NPM_CONFIG_CACHE = "$Root\data\caches\npm"
$env:PYTHONDONTWRITEBYTECODE = "1"
```

1. **Tầng 1 — Biên dịch C++17 Native DLL (`native/` -> `bin/core-native.dll`)**:
   - *Cách 1: Trực tiếp bằng MinGW `g++` (giống `build-all.ps1`, tĩnh 100% không cần DLL MinGW đi kèm)*:
     ```powershell
     g++ -O3 -std=c++17 -shared -static -static-libgcc -static-libstdc++ -pthread `
       -DOMNI_NATIVE_BUILD -I "$Root\native\include" `
       "$Root\native\src\diff.cpp" "$Root\native\src\index.cpp" `
       "$Root\native\src\ts_bridge.cpp" "$Root\native\src\fast_search.cpp" `
       -o "$Root\bin\core-native.dll"
     ```
   - *Cách 2: CMake + Ninja kèm Tree-sitter grammar đầy đủ (`native/CMakeLists.txt`)*:
     ```powershell
     cmake -S "$Root\native" -B "$Root\native\build" -G Ninja -DCMAKE_BUILD_TYPE=Release -DOMNI_WITH_TREESITTER=ON
     cmake --build "$Root\native\build"
     ```

2. **Tầng 2 — Đồng bộ Python 3.12 Micro-Kernel (`kernel/` -> `bin/py-kernel.py`)**:
   ```powershell
   Copy-Item -Force "$Root\kernel\py-kernel.py" "$Root\bin\py-kernel.py"
   ```

3. **Tầng 3 — Biên dịch Go Harness Daemon (`harness/` -> `bin/harness-daemon.exe`)**:
   ```powershell
   Push-Location "$Root\harness"
   $env:CGO_ENABLED = "0"; $env:GOOS = "windows"; $env:GOARCH = "amd64"
   go build -trimpath -ldflags="-s -w" -o "$Root\bin\harness-daemon.exe" ./cmd/harness-daemon
   Pop-Location
   ```

4. **Tầng 4 — Biên dịch Frontend React 19 + TypeScript + CodeMirror 6 (`src/` -> `dist/`)**:
   ```powershell
   Push-Location $Root
   npm install --no-audit --no-fund
   npm run build   # Chạy tsc --noEmit && vite build xuất bundle ra dist/
   Pop-Location
   ```

5. **Tầng 5 — Biên dịch Rust Headless Server & Tauri Desktop App (`bin/omni-server.exe` & `OmniIDE.exe`)**:
   ```powershell
   Push-Location $Root
   $target = "x86_64-pc-windows-gnu"
   cargo build --release --target $target -p omni-server
   Copy-Item -Force "$Root\target\$target\release\omni-server.exe" "$Root\bin\omni-server.exe"

   cargo build --release --target $target -p omni-tauri
   Copy-Item -Force "$Root\target\$target\release\OmniIDE.exe" "$Root\OmniIDE.exe"
   Pop-Location
   ```
   > **Kiểm tra kiến trúc `WebView2Loader.dll` (Bắt buộc)**: Tauri build đôi khi xuất hiện cả bản x86 lẫn x64 trong thư mục `target\...\build\webview2-com-sys*`. Luôn đảm bảo tệp `WebView2Loader.dll` copy ra gốc và `runtime/` có Machine PE Header là **`0x8664` (x64)** giống logic `Find-WebView2LoaderX64` trong `build-all.ps1`, nếu nhầm bản 32-bit thì `OmniIDE.exe` sẽ lỗi ngay lúc khởi động.

---

### 10.3. Chạy Bộ Kiểm thử Toàn diện (Test Suite)

| Thành phần kiểm thử | Lệnh thực thi chuẩn | Nội dung kiểm chứng |
| :--- | :--- | :--- |
| **C++ Native FFI** | Biên dịch `native/tests/native_tests.cpp` thành `native_tests.exe` rồi chạy | Myers diff, RFC4180 CSV quote index, JSONL search, multithreaded grep |
| **Python Micro-Kernel** | `python "$Root\kernel\test_kernel.py"` | State persistence, AST expr eval, Matplotlib Agg base64 PNG, DataFrame paging |
| **Go Harness Daemon** | `Push-Location "$Root\harness"; go test ./...` | Toàn bộ test trong `agent/` (`acp_daemon_test.go`, `agy_cli_test.go`, `antigravity_test.go`, `session_store_test.go`), `devsecops/`, `keys/`, `mcp/`, `router/`, `runner/` |
| **Frontend TypeCheck & Unit** | `npm run build` (`tsc --noEmit && vite build`) & `npm run test:unit` | Toàn vẹn kiểu TypeScript & logic `src/lib/*` |
| **Rust Core Engine** | `cargo test -p omni-core --target x86_64-pc-windows-gnu` | ENV injector, LSP framing, throttle, Git, FS, native bridge |
| **Kiểm toán Zero-C-Leak** | `powershell -NoProfile -ExecutionPolicy Bypass -File "$Root\scripts\verify-zero-leak.ps1" -Root "$Root" -SkipBuild` | Baseline ổ `C:`, RPC `env.report`, RAM idle, 0 rò rỉ |
| **E2E HTTP/SSE Stack** | `powershell -NoProfile -ExecutionPolicy Bypass -File "$Root\scripts\verify-e2e-v2.ps1"` | SingleRunner, LiveServer, Cloudflare D1 WAL, VPS Proxy, RAM Guard |

---

### 10.4. Đóng gói Phát hành Portable, Clean Slate & Mã Kiểm chứng SHA256

#### 1. Đóng gói một lệnh (`build_and_package.bat` hoặc `package-portable.ps1`)
Chạy trọn vẹn build + verify + staging:
```bat
build_and_package.bat
```
Hoặc chạy riêng bước đóng gói vào `dist-portable/OmniIDE/` bằng `scripts/package-portable.ps1` (260 dòng):
```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File "E:\omniIDE\scripts\package-portable.ps1" -Root "E:\omniIDE" -Mode stage
```
*(Script hỗ trợ chế độ `-Mode stage` tạo thư mục sẵn chạy, tạo file nén `.zip`, hoặc đóng gói tự giải nén SFX kèm `scripts/sfx_stub.cpp`).*

#### 2. Quy trình Dọn sạch Dữ liệu Cá nhân (Clean Slate) Trước khi Phát hành

| Đường dẫn cần dọn trong `dist-portable/OmniIDE` | Hành động | Mục đích & Bảo mật |
| :--- | :--- | :--- |
| `data/config/auth_state.json` | Xóa | Xóa tên thật, email, avatar & tier tài khoản Antigravity cá nhân |
| `data/config/auth.enc`, `keys.enc` | Xóa | Xóa toàn bộ Fallback API Keys, OAuth secrets & Cloudflare tokens |
| `data/config/git-credentials` | Xóa | Tránh lộ Personal Access Token GitHub/GitLab trên bản chia sẻ |
| `data/config/agy/` | Xóa toàn bộ thư mục con | Dọn sạch token phiên cục bộ và telemetry tạm của `agy.exe` |
| `data/state.db`, `data/config/state.json` | Xóa | Đặt lại toàn bộ lịch sử session, đồng hồ quota RPM/TPM/RPD và tab mở gần đây |
| `data/webview_profile/` | Xóa sạch nội dung (giữ thư mục) | Xóa cache WebView2, cookie localhost và IndexedDB (~100–300 MB) |
| `data/caches/*`, `data/temp_build/*` | Xóa toàn bộ nội dung | Dọn `cargo`, `go-build`, `npm`, `pip`, `pycache`, `tmp`, `pwsh_history.txt` |
| `toolchains/py312/**/__pycache__` | Xóa đệ quy | Làm sạch bytecode `.pyc` giúp thư mục Python đạt trạng thái nguyên bản |
| `workspace/**/.omni/sessions/` | Xóa | Xóa lịch sử hội thoại Agent thử nghiệm trong workspace mẫu |
| `data/config/settings.json` | Đặt về `{"theme":{"background":"6.jpg"}}` | Khôi phục giao diện Vibe Glass tiêu chuẩn sạch sẽ khi bật lần đầu |

#### 3. Tham chiếu Manifest Phụ thuộc Toàn Stack (`Cargo.toml`, `harness/go.mod`, `package.json`)

Để tái lập môi trường biên dịch chính xác ở mức phiên bản, đối chiếu bảng manifest gốc của cả 3 ngôn ngữ build:

| Tệp Manifest | Khai báo & Phụ thuộc chính xác trong kho mã nguồn |
| :--- | :--- |
| **`Cargo.toml`** (Workspace) | `members = ["crates/omni-core", "crates/omni-server", "crates/omni-tauri"]`, `default-members = ["crates/omni-core", "crates/omni-server"]`, `edition = "2021"`, `[profile.release]`: `opt-level = 2`, `lto = false`, `codegen-units = 16`, `strip = true` |
| **`harness/go.mod`** | `module omniide/harness`, `go 1.23.0` (biên dịch bởi Go `1.27.4`), `github.com/coder/websocket v1.8.13`, `modernc.org/sqlite v1.37.0` (`CGO_ENABLED=0`) |
| **`package.json`** (`dependencies`) | `react 19.0.0`, `react-dom 19.0.0`, `zustand ^5.0.0`, `@tauri-apps/api ^2.2.0`, `@codemirror/{autocomplete,commands,lang-cpp,lang-css,lang-go,lang-html,lang-javascript,lang-json,lang-markdown,lang-python,lang-rust,lang-yaml,language,legacy-modes,lint,search,state,view} ^6.x`, `@xterm/xterm ^5.5.0`, `@xterm/addon-fit ^0.10.0`, `@fontsource-variable/jetbrains-mono ^5.3.0`, `marked ^15.0.0`, `dompurify ^3.2.0`, `katex ^0.16.11`, `pdfjs-dist ^4.10.38`, `wavesurfer.js ^7.8.6`, `lucide-react ^0.469.0` |
| **`package.json`** (`devDependencies`) | `typescript ~5.9.0`, `vite ^7.0.0`, `@vitejs/plugin-react ^5.0.0`, `tailwindcss ^4.1.0`, `@tailwindcss/vite ^4.1.0`, `@tauri-apps/cli ^2.2.0`, `@playwright/test ^1.49.0`, `@types/node ^22.10.0` |

#### 4. Chu trình 3 bước của `build_and_package.bat` & Đóng gói SFX (`scripts/sfx_stub.cpp`)
Khi chạy `build_and_package.bat` ở thư mục gốc, hệ thống thực thi tuần tự 3 giai đoạn kiểm soát chặt exit code:
1. `powershell -File scripts\build-all.ps1 -Root "%ROOT%"` — Compile 5 tầng và tự kiểm tra PE x64 (`0x8664`) của `WebView2Loader.dll`.
2. `powershell -File scripts\verify-zero-leak.ps1 -Root "%ROOT%" -SkipBuild` — Khởi động kiểm toán Zero-C-Leak & ngân sách RAM nhàn rỗi.
3. `powershell -File scripts\package-portable.ps1 -Root "%ROOT%" -Mode stage` — Chỉ chọn lọc các thư mục phát hành (`OmniIDE.exe`, `WebView2Loader.dll`, `run_omniide.bat`, `bin/`, `dist/`, `runtime/`, `toolchains/`, `data/config/`, `data/skills/`, `data/themes/`, `workspace/`), loại bỏ toàn bộ `node_modules/`, `target/`, `crates/`, `harness/`, `native/`, `src/` để tạo ra gói **Single Source of Truth `dist-portable/OmniIDE`** (`75,670 tệp`, `6.36 GB`).

#### 5. Bảng Mã Kiểm chứng Toàn vẹn SHA256 (Single Source of Truth — Đồng nhất Gốc & `dist-portable/OmniIDE`)

| Tệp nhị phân | Dung lượng chính xác (Bytes) | Mã băm SHA256 tham chiếu |
| :--- | :---: | :--- |
| `OmniIDE.exe` | `26,422,272` | `09BBBF360126C97698FFADC886C45D569EBA3440CFE626281322B704AF0AA524` |
| `bin/harness-daemon.exe` | `13,386,240` | `EB82C5C27C9348CB444B2BBC9E6AB2615C877D0FB248587E6354E599F0366353` |
| `bin/omni-server.exe` | `16,604,160` | `E03428C28BE3B1B500C1F3A38DCD0F0A473B6AB00638F96140C6C7B74EA908AE` |
| `bin/core-native.dll` | `3,337,991` | `934B69B9CAB5BAE9FC490B36F2EAF32ED02F0AB0EF0F4DBC7EF469AF757030C3` |
| `toolchains/cli/agy.exe` | `245,461,240` | `A3C1DA45993AFFF85849D15C0C0BDFEF1EED8D048489F9C03F046EC3F8D3221D` |

Kiểm tra nhanh toàn vẹn bằng PowerShell:
```powershell
Get-FileHash -Algorithm SHA256 `
  ".\OmniIDE.exe", ".\bin\harness-daemon.exe", ".\bin\omni-server.exe", `
  ".\bin\core-native.dll", ".\toolchains\cli\agy.exe" | Format-Table Algorithm, Hash, Path -AutoSize
```

---

### 10.5. Tham chiếu Toàn bộ Cờ CLI của Các Nhị phân Thực thi & Script Hệ thống

#### A. Bảng Cờ CLI Đầy đủ của `harness-daemon.exe`, `omni-server.exe` & `agy.exe`

| Binary | Cờ CLI | Giá trị mặc định | Tác dụng & Ngữ cảnh sử dụng |
| :--- | :--- | :--- | :--- |
| `bin\harness-daemon.exe` | `--listen <addr:port>` | `127.0.0.1:4321` | Địa chỉ lắng nghe HTTP/WS của Go Agent Harness |
| | `--data <dir>` | `OMNI_DATA_DIR` hoặc `<root>\data` | Đường dẫn thư mục dữ liệu cô lập chứa `config/`, `state.db`, `caches/` |
| | `--workspace <dir>` | `OMNI_WORKSPACE` | Thư mục gốc workspace mặc định cho MCP `filesystem` & `ACPPool` |
| | `--mcp-stdio` | `false` | Khởi chạy ở chế độ cầu nối MCP JSON-RPC qua `stdin`/`stdout` |
| | `--allow-origin <csv>` | rỗng | Bổ sung origin trình duyệt được phép (chỉ dùng khi dev Vite) |
| | `--exit-on-stdin-close` | `false` | Tự tắt daemon ngay khi pipe `stdin` từ Rust Core đóng (chống orphan) |
| | `--version` | `false` | In `harness-daemon <version>` rồi thoát |
| `bin\omni-server.exe` | `--host <ip>` | `127.0.0.1` | Địa chỉ IP bind HTTP/WS server headless |
| | `--port <u16>` | `1420` | Cổng HTTP/WS phục vụ UI `dist/`, `/core` và `/harness/ws` |
| | `--workspace <dir>` / `--project` | `workspace\` | Mở sẵn thư mục dự án khi server khởi động |
| | `--open` | `false` | Tự mở URL giao diện trên trình duyệt mặc định |
| | `--no-auth` | `false` | Bỏ kiểm tra token loopback (dùng cho test tự động trên `127.0.0.1`) |
| | `--portable` | `false` | Ép lọc bỏ hoàn toàn `PATH` máy chủ trong `env_injector` |
| `toolchains\cli\agy.exe` | `acp --stdio` | — | Chế độ Agent Client Protocol JSON-RPC 2.0 bền vững trên stdin/stdout |
| | `--disable-telemetry` | — | Tắt gửi dữ liệu telemetry ra ngoài |
| | `--gemini-dir <dir>` | `data/config/agy/.gemini` | Khóa thư mục `.gemini` vào vùng portable Zero-C-Leak |
| | `acp --login` | — | Khởi chạy quy trình tạo OAuth URL chính thức của Google Antigravity |

#### B. Tổng hợp Tham số 6 Script trong `scripts/`

| Tệp script | Tham số / Cách chạy | Nhiệm vụ cụ thể |
| :--- | :--- | :--- |
| `scripts\install-toolchains.ps1` | `-Root <path>` | Bootstrap 8 toolchain & WebView2 Fixed Runtime vào đúng `toolchains/` & `runtime/` |
| `scripts\build-all.ps1` | `-Root`, `-UseHostTools`, `-SkipTests`, `-WithTreeSitter`, `-SkipTauri`, `-SkipNpmInstall` | Biên dịch 5 tầng (C++ DLL, Py Kernel, Go Daemon, React `dist/`, Rust Server & Tauri Exe) kèm check PE `0x8664` |
| `scripts\verify-zero-leak.ps1` | `-Root <path>`, `-SkipBuild` | Kiểm toán baseline ổ `C:` trước/sau khi chạy `omni-server`, đọc `env.report` & `app.memory` |
| `scripts\verify-e2e-v2.ps1` | `-Root <path>` | Kiểm thử tích hợp End-to-End API v2 (`/api/runner/single`, `/api/live/*`, `/api/sim/*`, `/api/system/ram`) |
| `scripts\package-portable.ps1` | `-Root <path>`, `-Mode stage\|zip\|sfx` | Đóng gói sạch sẽ sang `dist-portable\OmniIDE`, nén `.zip` hoặc dựng bộ cài tự bung với `sfx_stub.cpp` |
| `scripts\sfx_stub.cpp` | Biên dịch bởi `g++` khi `-Mode sfx` | Stub C++17 Win32 tạo file `.exe` tự giải nén di động không phụ thuộc phần mềm nén ngoài |

---

## CHƯƠNG 11: KỊCH BẢN SỬ DỤNG THỰC TẾ (END-TO-END WORKFLOWS)

### 11.1. Workflow 1: Luyện thi Lập trình Thi đấu (Competitive Programming C++17/20) với `clangd`, `Tests` Judge & Antigravity

Mục tiêu: Giải bài toán **Tìm đường đi ngắn nhất trên đồ thị có trọng số (Dijkstra)** hoàn toàn offline trên USB/SSD di động với khả năng hoàn thiện code từ `clangd`, chấm đồng thời nhiều test case (`AC`/`WA`/`TLE`), chạy nhập tay qua PTY (`F5`) và nhờ Antigravity phân tích độ phức tạp.

#### Bước 1: Tạo tệp mã nguồn & Kiểm tra cấu hình Compiler
1. Mở **Explorer (`Ctrl+Shift+E`)**, chọn **Switch folder...** tới thư mục luyện thi (ví dụ `E:\omniIDE\workspace\cp_practice`).
2. Tạo tệp `dijkstra.cpp`. Ngay khi mở tab `.cpp`, `LspManager` tự đánh thức **`clangd`** (`--background-index=false --pch-storage=disk -j=2`) hiển thị chấm xanh trên `StatusBar`.
3. Mở **Settings -> `Editor, Runner & LSP`** chọn chuẩn `C++ Standard: c++20` và `Build Mode: debug` (khi thi/stress test thì chuyển sang `release` để bật `-O2`).

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <limits>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    if (!(cin >> n >> m)) return 0;
    vector<vector<pair<int, long long>>> adj(n + 1);
    for (int i = 0; i < m; ++i) {
        int u, v;
        long long w;
        cin >> u >> v >> w;
        adj[u].push_back({v, w});
    }

    const long long INF = numeric_limits<long long>::max() / 4;
    vector<long long> dist(n + 1, INF);
    priority_queue<pair<long long, int>, vector<pair<long long, int>>, greater<>> pq;
    dist[1] = 0;
    pq.push({0, 1});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d != dist[u]) continue;
        for (auto [v, w] : adj[u]) {
            if (dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
                pq.push({dist[v], v});
            }
        }
    }

    for (int i = 1; i <= n; ++i) {
        cout << (dist[i] == INF ? -1 : dist[i]) << (i == n ? '\n' : ' ');
    }
    return 0;
}
```

#### Bước 2: Chạy tương tác (`F5`) & Chấm đa Test-Case (`Tests` tab)
- **Chạy tương tác (`F5`)**: Nhấn `F5` (hoặc nút **Run** ở `UniversalRunBar`). IDE lưu file, log lệnh `g++` vào tab **Output**, rồi chuyển con trỏ vào tab **Terminal (PTY)**. Bạn nhập trực tiếp dữ liệu mẫu bằng bàn phím để kiểm tra ngay.
- **Chấm tự động đa test (`Ctrl+J` -> tab `Tests`)**:
  - Bấm `+` tạo 2 test case với thời gian giới hạn `Time limit = 1000 ms`.
  - **Case 1 Input**: `4 4\n1 2 2\n1 3 5\n2 3 1\n3 4 3` -> **Expected**: `0 2 3 6`.
  - **Case 2 Input**: `3 1\n1 2 4` -> **Expected**: `0 4 -1`.
  - Nhấn **Run all**: `runner.rs` (`run.tests`) biên dịch `dijkstra.cpp` **1 lần duy nhất**, chạy tuần tự Case 1 và Case 2, trả verdict **`AC`**, thời gian thực thi (ms), bộ nhớ đỉnh (KB), và `StatusPet` nhảy múa ăn mừng (`celebrate`).

#### Bước 3: Phân tích Độ phức tạp & Sinh bộ test bẫy với Antigravity
1. Bôi đen toàn bộ vòng lặp `while (!pq.empty())` trong `dijkstra.cpp`.
2. Nhấn `Ctrl+Shift+A` mở **Antigravity Agent Dock**, gõ:
   > `/explain @Selection Hãy phân tích độ phức tạp thời gian/không gian và kiểm tra các edge case có thể gây tràn số hoặc TLE trên đồ thị dày.`
3. Sau khi xong phiên luyện tập C++ để chuyển sang việc khác, bấm vào pill **`clangd`** trên StatusBar để ép ngủ đông (`sleeping`) giải phóng ngay hàng trăm MB RAM.

---

### 11.2. Workflow 2: Nghiên cứu Machine Learning / Data Science & Deep Learning Portable (`.ipynb`, `Polars`, `LightGBM`, `PyTorch`)

Mục tiêu: Khám phá bộ dữ liệu dạng bảng lớn, huấn luyện so sánh mô hình GBDT (`LightGBM 4.7.0`, `XGBoost 3.4.1`, `CatBoost 1.2.10`), dựng mạng Neural bằng `PyTorch 2.15.0+cpu` + `einops 0.8.2` và vẽ biểu đồ trực tiếp trong file `.ipynb` mà **không cần cài Anaconda hay Jupyter Server ngoài**.

#### Bước 1: Tạo tệp Notebook `experiment.ipynb` và Khởi chạy `py-kernel.py`
Tạo tệp `experiment.ipynb` trong workspace và mở bằng tab Editor (`NotebookViewer.tsx`). Khi bấm `Ctrl+Enter` ở Cell 1, Rust `KernelManager` khởi chạy `toolchains/py312/python.exe -u bin/py-kernel.py` cô lập với `MPLBACKEND=Agg`.

**Cell 1 (Nạp dữ liệu tốc độ cao với `Polars 2.1.0` & `Pandas 3.1.1`)**:
```python
import numpy as np
import polars as pl
import pandas as pd
from sklearn.datasets import make_classification

X, y = make_classification(
    n_samples=20000, n_features=16, n_informative=10, n_redundant=4, random_state=42
)
df_pl = pl.DataFrame({f"f{i}": X[:, i] for i in range(X.shape[1])}).with_columns(
    pl.Series("target", y)
)
print("Polars shape:", df_pl.shape)
df_pd = df_pl.to_pandas()
df_pd.head(100)  # NotebookViewer tự phân trang ảo DataFrame (application/vnd.omni.table+json)
```
*Quan sát*: `NotebookViewer` chỉ nhận 200 dòng đầu từ `TABLES` của `py-kernel.py` (không làm lag UI), cho phép bạn cuộn và lật trang qua RPC `kernel.page`. Ngoài ra, bạn có thể bấm nút **Variables** để kiểm tra `df_pl` và `df_pd` đang nằm trong namespace.

**Cell 2 (So sánh `LightGBM`, `XGBoost`, `CatBoost` với `scikit-learn 1.9.1`)**:
```python
from sklearn.model_selection import train_test_split
from sklearn.metrics import roc_auc_score
import lightgbm as lgb
import xgboost as xgb
from catboost import CatBoostClassifier

X_tr, X_val, y_tr, y_val = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)

models = {
    "LightGBM": lgb.LGBMClassifier(n_estimators=200, learning_rate=0.05, verbose=-1, random_state=42),
    "XGBoost": xgb.XGBClassifier(n_estimators=200, learning_rate=0.05, eval_metric="logloss", random_state=42),
    "CatBoost": CatBoostClassifier(iterations=200, learning_rate=0.05, verbose=0, random_state=42),
}

scores = {}
for name, clf in models.items():
    clf.fit(X_tr, y_tr)
    prob = clf.predict_proba(X_val)[:, 1]
    scores[name] = roc_auc_score(y_val, prob)
    print(f"{name:10s} ROC-AUC = {scores[name]:.5f}")
```

**Cell 3 (Mạng Neural với `PyTorch 2.15.0+cpu`, `einops 0.8.2`, `torchinfo 1.8.0` & Biểu đồ `Matplotlib`/`Seaborn`)**:
```python
import torch
import torch.nn as nn
from torchinfo import summary
import matplotlib.pyplot as plt
import seaborn as sns

class TabularNet(nn.Module):
    def __init__(self, in_dim: int):
        super().__init__()
        self.net = nn.Sequential(
            nn.Linear(in_dim, 64), nn.GELU(), nn.LayerNorm(64),
            nn.Linear(64, 32), nn.GELU(),
            nn.Linear(32, 1)
        )
    def forward(self, x):
        return self.net(x)

model = TabularNet(X.shape[1])
print(summary(model, input_size=(32, X.shape[1]), verbose=0))

sns.set_theme(style="darkgrid")
fig, ax = plt.subplots(figsize=(6, 3.5))
ax.bar(list(scores.keys()), list(scores.values()), color=["#e8a84c", "#38bdf8", "#a78bfa"])
ax.set_ylim(0.8, 1.0)
ax.set_title("Validation ROC-AUC Comparison (Portable Py312)")
```
*Quan sát*: Ngay khi cell kết thúc, `py-kernel.py` tự động gọi `_capture_figures()`, render biểu đồ `matplotlib 3.11.2` + `seaborn 0.13.2` thành ảnh PNG base64 hiển thị sắc nét ngay dưới cell mà không làm chớp bất kỳ cửa sổ GUI nào.

> Nếu bạn có tệp CSV khổng lồ (ví dụ `train_500mb.csv`), chỉ cần click đúp từ Explorer — `TableViewer.tsx` tự động dùng C++ `omni_index_open(..., OMNI_INDEX_CSV)` lập chỉ mục trong vài trăm mili-giây và tìm kiếm xuyên tệp với RAM gần như bằng 0.

---

### 11.3. Workflow 3: Phát triển Ứng dụng Web Full-Stack Offline (React/TS + Cloudflare Workers/D1 + Live Preview + CDP DevSecOps)

Mục tiêu: Dựng ứng dụng Todo/Notes Full-Stack chạy **Live Preview** trên `live_server.go`, lưu dữ liệu xuống **Cloudflare D1 SQLite WAL thật** thông qua `cloudflare_sim.go`, rồi dùng **CDP DevTools (:9222)** & **SecAuditLoop** phát hiện lỗ hổng XSS/Security Headers và để Antigravity vá lỗi tự động.

#### Bước 1: Tạo D1 Database & Worker API cục bộ
Mở terminal Omni PowerShell (`Ctrl+J`), hoặc gọi trực tiếp qua HTTP API tới `harness-daemon` (thay `$PORT` và `$TOKEN` từ `Settings -> RAM & Zero-Leak Audit` hoặc tab **Hosting Simulator**):

1. Khởi tạo bảng SQLite thật tại `data/sim/d1/notes_db.sqlite`:
   ```powershell
   $hdr = @{ "X-Omni-Token" = $env:ANTHROPIC_AUTH_TOKEN } # Hoặc lấy từ window/bootstrap
   Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/sim/cloudflare/d1/query" -Headers $hdr -ContentType "application/json" -Body (@{
     dbName = "notes_db"
     sql = "CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT NOT NULL, created_at TEXT DEFAULT CURRENT_TIMESTAMP);"
   } | ConvertTo-Json)
   ```
2. Tạo tệp `worker.js` và deploy qua tab **Hosting Simulator** (`POST /api/sim/cloudflare/deploy` với `d1Binding: "notes_db"`). Cloudflare Simulator tự gán một loopback URL (ví dụ `http://127.0.0.1:51234`).

#### Bước 2: Mở Live Preview React/TSX ngay trong Editor
1. Tạo `index.html` và `app.tsx` trong thư mục dự án web.
2. Trên thanh `UniversalRunBar`, chọn chế độ `React/Vite` (hoặc `Static` nếu chỉ dùng HTML + `.tsx` transpile on-the-fly của `live_server.go`), bấm **Live**.
3. Tab **Live Preview: app.tsx** mở ngay trong IDE. Mỗi khi bấm `Ctrl+S`, SSE `/__omni_live_sse` tự động tải lại khung xem trước tức thì.

#### Bước 3: Kiểm toán Bảo mật Đóng vòng với CDP & Antigravity
1. Mở giao diện `HostingSimulator` / gửi request kiểm tra bảo mật vào Live Server URL hoặc Worker URL:
   ```powershell
   Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/devsecops/audit" -Headers $hdr -ContentType "application/json" -Body (@{
     targetUrl = "http://127.0.0.1:51234"
   } | ConvertTo-Json)
   ```
2. Hệ thống `SecAuditLoop` trả về `AuditReport` chỉ rõ nếu thiếu `Content-Security-Policy`, `X-Content-Type-Options: nosniff` hoặc có nguy cơ Reflected XSS.
3. Trong Antigravity Agent Dock, gõ `/fix @DevTools @worker.js Hãy thêm các HTTP security header bị thiếu theo báo cáo kiểm toán DevSecOps và lọc đầu vào trước khi ghi vào D1.` — Agent đọc ngữ cảnh console/network từ cổng CDP `:9222`, tạo bản vá kèm Unified Diff (`+N -M`), bạn kiểm tra diff và bấm **Apply to Editor**.

---

### 11.4. Workflow 4: Phát triển Dịch vụ Hệ thống Hiệu năng cao với Rust & Go + VPS Reverse Proxy

Mục tiêu: Xây dựng hệ thống gồm một API Gateway bằng **Go 1.27.4** và một worker xử lý tính toán bằng **Rust (`x86_64-pc-windows-gnu`)**, định tuyến sau **VPS Reverse Proxy Simulator** và giữ RAM dưới 1 GB.

#### Bước 1: Khởi tạo Dự án Rust & Go Cô lập trong Omni PowerShell (`Ctrl+Shift+\``)
Mọi lệnh `cargo` & `go` dùng trọn `data/caches/cargo` và `data/caches/go` không chạm ổ `C:`:
```powershell
mkdir services; cd services
cargo init compute-worker
mkdir api-gateway; cd api-gateway; go mod init example.com/api-gateway; cd ..
```

#### Bước 2: Mã nguồn Hoàn chỉnh cho 2 Dịch vụ (Code với `rust-analyzer` & `gopls`)
1. **Rust Compute Worker (`services/compute-worker/src/main.rs` — HTTP TCP đơn giản không cần crate ngoài)**:
```rust
use std::io::{Read, Write};
use std::net::TcpListener;

fn main() {
    let listener = TcpListener::bind("127.0.0.1:18081").expect("bind 18081");
    println!("Rust compute-worker listening on http://127.0.0.1:18081");
    for stream in listener.incoming().flatten() {
        let mut s = stream;
        let mut buf = [0u8; 1024];
        let _ = s.read(&mut buf);
        let body = r#"{"service":"compute-worker","engine":"rust-gnu","status":"ok"}"#;
        let resp = format!(
            "HTTP/1.1 200 OK\r\nContent-Type: application/json\r\nContent-Length: {}\r\nConnection: close\r\n\r\n{}",
            body.len(), body
        );
        let _ = s.write_all(resp.as_bytes());
    }
}
```
*Mở `main.rs` -> `rust-analyzer` tự khởi động; nhấn `F5` để biên dịch & chạy thử tức thì trong PTY Terminal.*

2. **Go API Gateway (`services/api-gateway/main.go` — Go `1.27.4` thư viện chuẩn)**:
```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
	"time"
)

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		_ = json.NewEncoder(w).Encode(map[string]any{
			"gateway": "go-1.27",
			"path":    r.URL.Path,
			"ts":      time.Now().UnixMilli(),
		})
	})
	log.Println("Go api-gateway listening on http://127.0.0.1:18082")
	log.Fatal(http.ListenAndServe("127.0.0.1:18082", mux))
}
```

#### Bước 3: Điều phối qua VPS Reverse Proxy Simulator (`vps_sim.go`)
1. Biên dịch bản release cho cả 2 dịch vụ (`cargo build --release`, `go build -o api-gateway.exe .`).
2. Đăng ký 2 unit (`action: "add"`, `restart: "on-failure"`) và cấu hình Reverse Proxy (`POST /api/sim/vps/route`: `/compute` -> `http://127.0.0.1:18081`, `/api` -> `http://127.0.0.1:18082`):
   ```powershell
   $hdr = @{ "X-Omni-Token" = "<harness_token>" }
   Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/sim/vps/route" -Headers $hdr -ContentType "application/json" -Body '{"prefix":"/compute","upstream":"http://127.0.0.1:18081"}'
   $st = Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:4321/api/sim/vps/route" -Headers $hdr -ContentType "application/json" -Body '{"prefix":"/api","upstream":"http://127.0.0.1:18082"}'
   # Gọi thống nhất qua một cổng gatewayUrl duy nhất:
   Invoke-RestMethod "$($st.gatewayUrl)/compute"
   Invoke-RestMethod "$($st.gatewayUrl)/api/health"
   ```
3. Toàn bộ nhật ký stdout/stderr của 2 dịch vụ được lưu tự động trong `data/sim/logs/<unit>.log` và có thể đọc trực tiếp qua tab **Hosting Simulator** hoặc `POST /api/sim/vps/unit` (`action: "logs"`).

#### Bước 4: Tối ưu RAM khi Kiểm thử Tải
Sau khi biên dịch xong binary Rust, bấm vào pill **`rust-analyzer`** trên `StatusBar` để cho ngủ đông tạm thời (`sleeping`, giải phóng ~300–600 MB RAM ngay cho hệ thống), hoặc bấm nút tia sáng trên `ResourceGuardPill` (`POST /api/system/cleanup`) để dọn bộ nhớ tức thì.

---

## CHƯƠNG 12: XỬ LÝ SỰ CỐ (TROUBLESHOOTING), CÂU HỎI THƯỜNG GẶP (FAQ) & LỘ TRÌNH PHÁT TRIỂN

### 12.1. Bảng Xử lý Sự cố Toàn diện (15 Lỗi Thường gặp & Cách Khắc phục)

| STT | Triệu chứng / Thông báo lỗi | Nguyên nhân gốc rễ | Lệnh / Cách chẩn đoán | Cách khắc phục từng bước |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Giao diện Agent báo **`agy CLI binary not found`** hoặc `endpointStatus: "missing"` | Thiếu tệp `toolchains/cli/agy.exe` hoặc giải nén thiếu thư mục `toolchains/` | Kiểm tra `Test-Path .\toolchains\cli\agy.exe` | Sao chép đầy đủ `agy.exe` (`v1.5.18`) và `agy.version.json` vào `<OMNI_ROOT>\toolchains\cli\` rồi khởi động lại IDE. |
| **2** | Google trả lỗi **`400: redirect_uri_mismatch`** hoặc không hoàn tất đăng nhập | Đang dùng bản binary/luồng loopback cổng `43220` cũ hoặc dán sai chuỗi callback | Kiểm tra `Settings -> Antigravity & MCP` xem có chữ `agy CLI` không | Cập nhật bản mới nhất (`harness-daemon.exe` dùng `agy acp --login`); bấm **Sign in with Antigravity**, mở bằng **Open in Browser**, copy toàn bộ URL `https://antigravity.google/oauth-callback?...` (hoặc code) dán vào ô **Verify & Sign In**. |
| **3** | Chuyển sang tài khoản Google mới nhưng `agy` vẫn dùng phiên cũ | Windows Credential Manager giữ keyring cũ của Google Antigravity CLI | Bấm **Sign Out** và xem `GET /api/auth/status` | Bấm **Sign Out** trong Settings (gọi `LogoutAll` + xóa `data/config/agy/`); nếu vẫn lưu từ phiên trước trên Windows, mở *Credential Manager -> Windows Credentials* xóa mục liên quan tới `antigravity` / `agy` rồi đăng nhập lại. |
| **4** | Agent báo hết quota (`5h limit` / `Weekly limit`) giữa lúc đang làm việc | Hạn mức sử dụng mô hình trên tài khoản Antigravity đã chạm ngưỡng | Gõ `/usage` hoặc bấm **View Usage** trong `ModelSelector` | Chuyển sang nhóm model khác còn hạn mức (ví dụ từ `Claude` sang `Gemini Models` hoặc giảm Reasoning Effort), hoặc nhập **Fallback Gemini API Key** trong `Settings -> Antigravity & MCP`. |
| **5** | Cửa sổ **OmniIDE mở lên trắng tinh** hoặc báo thiếu **`WebView2Loader.dll`** | Thiếu `runtime/webview2` hoặc đặt nhầm bản `WebView2Loader.dll` **32-bit (x86)** thay vì **64-bit (x64)** | Chạy PowerShell kiểm tra PE Machine: phải ra `0x8664` (34404), kích thước `160,880 B` | Không xóa thư mục `runtime/webview2`; copy lại đúng `WebView2Loader.dll` x64 ra thư mục gốc và `runtime/`, khởi chạy lại qua `run_omniide.bat`. |
| **6** | Terminal trong IDE lại gọi nhầm **`python` ở `C:\Users\...`** hoặc báo warning `~ensorflow` trên ổ `C:` | Khởi chạy bằng terminal ngoài không qua `omni-shell-init.ps1`, hoặc mở thư mục cũ chưa cấu hình cô lập | Chạy `Get-Command python; $env:PATH` trong terminal | Khởi động lại bằng `run_omniide.bat`; trong terminal kiểm tra prompt có chữ `PS [Omni]` hay chưa; luôn dùng `pip.cmd` / `python` bên trong `Omni PowerShell`. |
| **7** | Lệnh `pip install` trên USB/máy khác báo lỗi đường dẫn Python không tồn tại (`Fatal error in launcher`) | Đang gọi nhầm file `.exe` shebang cứng thay vì wrapper tương đối | Kiểm tra `Get-Command pip` xem đang trỏ tới `pip.cmd` hay `.exe` | Dùng `pip.cmd` (đã trỏ `"%~dp0..\python.exe" -m pip %*`) hoặc chạy chuẩn xác `python -m pip install <tên_gói>` / `uv pip install <tên_gói>`. |
| **8** | **Live Server** với file `.tsx` / `.jsx` báo lỗi `typescript compiler (typescript.js) not found` | Bản portable thiếu gói `typescript` hoặc project chưa có `node_modules/typescript` | Kiểm tra `toolchains/node/node_modules/typescript/lib/typescript.js` | Dùng chế độ `Static` cho `.html`/`.ts` thuần (Node 22 tự strip type không cần `typescript.js`), hoặc cài `typescript` vào `toolchains/node` / project. |
| **9** | Không nhấn **Run** để nhập dữ liệu `cin` / `input()` được (bị treo hoặc không gõ được) | Người dùng đang mở nhầm tab `Output` thay vì xem tab `Terminal`, hoặc chạy bằng API headless thiếu `stdin` | Quan sát tab dưới cùng đang chọn ở Bottom Panel | Nút **Run (`F5`)** luôn chuyển sang **PTY Terminal tương tác** (`BottomPanel -> Terminal`): click vào vùng đen của Terminal để focus bàn phím và gõ `stdin`. |
| **10** | Đang chạy cell Python `.ipynb` bị vòng lặp vô hạn (`while True`) làm kẹt Notebook | Micro-Kernel `py-kernel.py` đang chờ tính toán CPU | Quan sát trạng thái cell đang quay `[*] running` | Nhấn nút **Interrupt** trên thanh công cụ của `NotebookViewer` (gọi `kernel.interrupt` gửi `SIGINT`) để ngắt cell mà giữ nguyên toàn bộ biến đã nạp trước đó. |
| **11** | RAM máy tăng cao (trên `3.5 – 4.2 GB`) khi mở dự án Rust hoặc C++ lớn | `rust-analyzer` hoặc `clangd` đang lập chỉ mục toàn bộ crate/PCH | Nhìn đồng hồ RAM ở `ResourceGuardPill` và `StatusBar` | Bấm vào pill LSP đang bật trên `StatusBar` để ép ngủ đông ngay, hoặc bấm biểu tượng tia sáng (`Reap idle processes`) trên Topbar. Đợi quá `5 phút` không gõ, hệ thống tự ngủ đông. |
| **12** | **Windows Defender / SmartScreen** chặn `OmniIDE.exe` hoặc `harness-daemon.exe`, hoặc **Firewall** hỏi mạng | Binary mới biên dịch nội bộ chưa ký số thương mại (Authenticode EV) hoặc nghe loopback mới | Kiểm tra hộp thoại *Windows Security -> Protection history* | Chọn *Allow on device* / thêm thư mục `<OMNI_ROOT>` vào danh sách loại trừ Defender; với Firewall, cho phép **Private networks** (lưu ý daemon chỉ bind `127.0.0.1` an toàn tuyệt đối). |
| **13** | Cổng `1420` hoặc `4321` báo **Address already in use** khi chạy `omni-server.exe` hoặc daemon thủ công | Đã có một phiên `omni-server` hoặc dịch vụ khác chiếm giữ cổng mặc định | Chạy `netstat -ano \| findstr ":1420 :4321"` | Đóng tiến trình cũ còn kẹt hoặc truyền cổng mới: `omni-server.exe --port 1425`, còn `OmniIDE.exe` tự chọn cổng rảnh ngẫu nhiên nên không bị xung đột. |
| **14** | Lỗi biên dịch C++/Rust/Go khi **đường dẫn thư mục dự án có dấu tiếng Việt có dấu hoặc khoảng trắng quá dài** | Một số công cụ linker GNU cũ (MinGW `ld`, `windres`) xử lý đường dẫn non-ASCII/MAX_PATH kém trên Windows | Kiểm tra `pwd` của workspace và tệp `data/config/gitconfig` | Đặt thư mục OmniIDE và project trong đường dẫn ngắn, không dấu (ví dụ `E:\omniIDE`, `E:\Projects\MyApp`), đảm bảo `longpaths = true` trong Git. |
| **15** | Mất kết nối **`core` đỏ** hoặc **`Agent Harness disconnected`** ở góc trên | `harness-daemon.exe` bị phần mềm diệt virus dừng hoặc token không khớp sau khi restart thủ công | Xem log tại `Output` hoặc chạy `harness-daemon.exe --version` | Nhấn **Restart IDE** bằng `run_omniide.bat`; kiểm tra lại tính toàn vẹn `SHA256` ở Chương 10.4. |

---

### 12.2. Câu hỏi Thường gặp Chuyên sâu (FAQ)

#### 1. Tôi có thể copy toàn bộ thư mục `dist-portable/OmniIDE` lên USB 3.2 hoặc SSD di động rồi cắm sang máy Windows khác chạy thẳng không?
**Có — 100% plug-and-play.** Toàn bộ 8 toolchain (`cpp`, `rust`, `go`, `node`, `py312` cùng 60 gói ML/DL, `cli/agy.exe`, `git`, `pwsh`), `runtime/webview2`, hình nền `data/themes/` và `bin/omni-shell-init.ps1` đều giải phân giải đường dẫn **tương đối** từ vị trí `OmniIDE.exe` / `run_omniide.bat`. Lưu ý: nên dùng phân vùng **NTFS hoặc exFAT** (FAT32 không hỗ trợ file đơn > 4 GB nếu dữ liệu dataset/cargo lớn và xử lý symlink/long path kém hơn NTFS); tốc độ đọc/ghi ngẫu nhiên của SSD NVMe di động qua USB 3.2 (hoặc ổ D:/E: gắn trong) cho trải nghiệm tốt nhất với `rust-analyzer` và PyTorch.

#### 2. Khi di chuyển sang một máy tính Windows mới, những gì đi theo tôi và những gì cần lưu ý?
- **Đi theo nguyên vẹn**: Code trong `workspace/`, 8 toolchain + 60 thư viện Python + bất kỳ gói bạn cài thêm qua `pip`/`cargo`/`npm`, giao diện Vibe Glass (`settings.json`, `data/themes/`), lịch sử chat theo từng dự án (`.omni/sessions/`), database Cloudflare D1 (`data/sim/d1/*.sqlite`), và Fallback API Keys (`data/config/auth.enc`, `keys.enc` trong vùng `data/`).
- **Cần chú ý**: Nếu trên máy cũ bạn từng lưu HTTPS Git credential với đường dẫn tuyệt đối trong `data/config/gitconfig`, hãy chỉnh lại đường dẫn tương ứng trên ổ đĩa mới (hoặc dùng SSH). Ngoài ra, với đăng nhập OAuth của `agy.exe`, nếu máy mới không nhận session từ Windows Credential Manager của máy cũ, chỉ cần bấm **Sign in with Antigravity** lại trong 15 giây.

#### 3. Làm thế nào để cài thêm thư viện Python (ví dụ `transformers`, `fastapi`, `uvicorn`) mà vẫn giữ Zero-C-Leak 100%?
Mở tab **Terminal** bên trong OmniIDE (đảm bảo prompt hiện **`PS [Omni] ...>`**), sau đó chạy trực tiếp một trong hai cách chuẩn:
```powershell
# Cách 1: Dùng pip chuẩn (đã cô lập PIP_CACHE_DIR và PYTHONNOUSERSITE=1)
python -m pip install fastapi uvicorn

# Cách 2: Dùng uv 0.13.9 tích hợp sẵn (cài cực nhanh, tự khóa UV_SYSTEM_PYTHON=1)
uv pip install transformers accelerate
```
Tránh chạy `pip` từ cửa sổ CMD/PowerShell bên ngoài Windows nếu chưa kích hoạt `. \<OMNI_ROOT>\bin\omni-shell-init.ps1`, vì terminal ngoài sẽ trỏ sang Python ổ `C:`.

#### 4. Máy tôi đang cài sẵn VS Code, Anaconda, MinGW và Node.js trên ổ `C:`. Chạy OmniIDE có làm hỏng hay xung đột cấu hình cũ không?
**Hoàn toàn không.** `crates/omni-core/src/env_injector.rs` xóa bỏ hoàn toàn `PYTHONPATH`, `PYTHONHOME`, `VIRTUAL_ENV`, `CONDA_PREFIX`, `PIP_CONFIG_FILE` bên trong tiến trình OmniIDE, và lọc bỏ `PATH` của hệ điều hành ở chế độ portable (chỉ giữ `System32` / `Wbem` / `OpenSSH`). Hai môi trường vận hành song song độc lập tuyệt đối.

#### 5. Tại sao bản phát hành `dist-portable/OmniIDE` nặng `6.36 GB` (75,670 tệp)? Có thể làm nhẹ hơn nếu không dùng C++ hay Rust không?
Dung lượng `6.36 GB` đến từ việc đóng gói trọn vẹn **không thiếu thứ gì**: `py312` với PyTorch/OpenCV/LightGBM/XGBoost/CatBoost/Polars chiếm `~1.68 GB`, MinGW C++ chiếm `~1.46 GB`, Rust GNU chiếm `~1.08 GB`, WebView2 Fixed Runtime chiếm `~0.95 GB`, và Git/Go/Agy/Pwsh/Node. Nếu một dự án chỉ dùng thuần Python & AI, bạn chỉ cần sao chép nguyên bản là dùng trọn đời không cần internet; ngược lại, toàn bộ cấu trúc thư mục được mô-đun hóa rõ ràng để dễ dàng bảo trì từng `toolchains/<tên>`.

#### 6. Tôi muốn sao lưu nhanh toàn bộ cấu hình cá nhân, MCP, phím tắt và hình nền của mình?
Chỉ cần sao lưu thư mục **`data/config/`**, **`data/themes/`**, **`data/skills/`** và tệp **`data/state.db`**. Toàn bộ bộ nhị phân ở `bin/` và `toolchains/` có thể tải/build lại độc lập bất cứ lúc nào.

#### 7. Có thể mở đồng thời nhiều cửa sổ / nhiều dự án OmniIDE độc lập nhau không?
**Có.**
- **Về phía Desktop (`OmniIDE.exe`)**: Mỗi lần khởi chạy một tiến trình `OmniIDE.exe` mới sẽ được Rust `harness::pick_port()` cấp một cổng loopback ngẫu nhiên riêng cho `harness-daemon.exe` và một **Windows Job Object** độc lập. Lưu ý mỗi `OmniIDE.exe` đều mở trong `data/webview_profile`, và các session AI được lưu tách riêng theo `<project_root>/.omni/sessions/` nên lịch sử chat giữa các dự án không bao giờ trộn vào nhau.
- **Về phía Headless Server (`bin/omni-server.exe`)**: Truyền cờ cổng và thư mục dự án khác nhau cho từng phiên bản:
  ```powershell
  # Dự án 1 trên cổng 1420
  .\bin\omni-server.exe --host 127.0.0.1 --port 1420 --workspace "E:\Projects\Backend"
  # Dự án 2 trên cổng 1422
  .\bin\omni-server.exe --host 127.0.0.1 --port 1422 --workspace "E:\Projects\ML"
  ```

#### 8. Tôi muốn chạy AI Assistant 100% Offline không cần Internet bằng mô hình Local (Ollama / Gemma 3)?
**Hoàn toàn được.** Tệp `data/config/providers.json` đã cấu hình sẵn provider `gemma-local` (`baseUrl: "http://127.0.0.1:11434/v1"`, `"noKey": true`, hỗ trợ `gemma3:4b`, `gemma3:12b`):
1. Chạy Ollama cục bộ trên cổng mặc định `11434` (`ollama pull gemma3:4b`).
2. Trong tab **Settings -> Antigravity & MCP** hoặc tab **Router / Legacy** của Agent Dock, chọn provider **`Gemma (local · Ollama)`** (không cần nhập API key) hoặc gửi request qua WS `/ws` (`chat.send` / `agent.commit_message` với `"provider": "gemma-local", "model": "gemma3:4b"`).
3. Toàn bộ dữ liệu code, prompt và diff đều ở lại `127.0.0.1` trên máy bạn.

#### 9. Làm sao dùng chung MCP Hub & Key Pool của OmniIDE với Claude Code hoặc Codex CLI ngoài terminal?
Có **2 cách tích hợp trực tiếp** từ `harness-daemon.exe`:
- **Cách tự động qua Omni PowerShell**: Mọi terminal mở trong OmniIDE (khi `settings.agents.routeCli != false`) tự động được `Core::terminal_env()` tiêm `ANTHROPIC_BASE_URL`, `OPENAI_BASE_URL`, `GEMINI_API_BASE` và `OMNI_MCP_URL` trỏ vào daemon đang chạy.
- **Cách làm Stdio MCP Server độc lập**: Cấu hình CLI agent bên ngoài gọi thẳng:
  ```powershell
  E:\omniIDE\bin\harness-daemon.exe --mcp-stdio --data E:\omniIDE\data --workspace E:\omniIDE\workspace
  ```
  Khi có biến `OMNI_HARNESS_URL` và `OMNI_HARNESS_TOKEN`, daemon tự chuyển tiếp (`HTTPForwarder`) vào Hub đang chạy của IDE; nếu chưa mở IDE, nó tự dựng MCP Hub độc lập qua stdio.

#### 10. Nếu vô tình sửa hỏng file `data/config/settings.json` hoặc bị lỗi giao diện Vibe Glass quá tối/trong suốt?
1. Đóng `OmniIDE.exe`.
2. Mở `data/config/settings.json` bằng Notepad hoặc PowerShell, đưa về tối thiểu chuẩn sạch:
   ```json
   {
     "theme": {
       "background": "6.jpg",
       "dim": 30,
       "accent": "#e8a84c",
       "editor": { "opacity": 84, "blur": 12 },
       "sidebar": { "opacity": 78, "blur": 18 },
       "terminal": { "opacity": 80, "blur": 14 }
     }
   }
   ```
3. Các trường thiếu sẽ tự động được Frontend (`DEFAULT_SETTINGS` trong `src/lib/store.ts`) và Rust Core (`settings.rs`) bù mặc định an toàn ngay khi bật lại.

---

### 12.3. Checklist Chẩn đoán Nhanh trong 60 Giây (Copy-Paste PowerShell)

Khi gặp sự cố trên một máy Windows mới, chạy khối PowerShell sau ngay tại `<OMNI_ROOT>` (ví dụ `E:\omniIDE`) để kiểm tra toàn bộ sức khỏe 5 lớp hệ thống chỉ trong một lần thực thi:

```powershell
$ErrorActionPreference = 'Continue'
$Root = (Get-Location).Path
Write-Host "=== 1. KIEM TRA NHI PHAN & KIEN TRUC PE ===" -ForegroundColor Cyan
Get-ChildItem "$Root\OmniIDE.exe", "$Root\WebView2Loader.dll", "$Root\bin\harness-daemon.exe", `
  "$Root\bin\omni-server.exe", "$Root\bin\core-native.dll", "$Root\toolchains\cli\agy.exe" |
  Select-Object Name, Length, LastWriteTime | Format-Table -AutoSize

# Kiem tra WebView2Loader.dll phai la x64 (0x8664 = 34404)
$bytes = [System.IO.File]::ReadAllBytes("$Root\WebView2Loader.dll")
$peOff = [BitConverter]::ToInt32($bytes, 0x3C)
$mach  = [BitConverter]::ToUInt16($bytes, $peOff + 4)
Write-Host ("WebView2Loader.dll PE Machine = 0x{0:X4} (mong doi: 0x8664 x64)" -f $mach)

Write-Host "`n=== 2. KIEM TRA TOOLCHAIN & DAEMON ===" -ForegroundColor Cyan
& "$Root\bin\harness-daemon.exe" --version
& "$Root\toolchains\cli\agy.exe" --version
& "$Root\toolchains\cpp\bin\g++.exe" --version | Select-Object -First 1
& "$Root\toolchains\rust\bin\rustc.exe" --version
& "$Root\toolchains\go\bin\go.exe" version
& "$Root\toolchains\node\node.exe" --version
& "$Root\toolchains\git\cmd\git.exe" --version

Write-Host "`n=== 3. KIEM TRA PYTHON 3.12 & 60 GOI ML/DL (KHONG CACHE) ===" -ForegroundColor Cyan
$env:PYTHONDONTWRITEBYTECODE = "1"
& "$Root\toolchains\py312\python.exe" -c "import torch, lightgbm, xgboost, catboost, polars, pandas, cv2, matplotlib; print('ML Stack OK:', torch.__version__, polars.__version__, matplotlib.__version__)"

Write-Host "`n=== 4. KIEM TRA CONG MANG LOOPBACK DANG BAN ===" -ForegroundColor Cyan
netstat -ano | Select-String ":1420|:1421|:4321|:9222"

Write-Host "`n=== 5. KIEM TRA RONG RUNTIME WEBVIEW2 & HOOK ===" -ForegroundColor Cyan
Test-Path "$Root\runtime\webview2\msedgewebview2.exe"
Test-Path "$Root\bin\omni-shell-init.ps1"
Test-Path "$Root\bin\py-kernel.py"
```

---

### 12.4. Bảng Tra cứu Nhanh Lệnh CLI & Thao tác Thường dùng (Portable Cheat Sheet)

| Tác vụ hàng ngày | Lệnh / Phím tắt trong OmniIDE | Đường dẫn thực thi thực tế |
| :--- | :--- | :--- |
| Khởi chạy IDE chuẩn Zero-C-Leak | `.\run_omniide.bat` | Khóa 9 biến môi trường rồi mở `OmniIDE.exe` |
| Chạy ở chế độ trình duyệt không cửa sổ Desktop | `.\bin\omni-server.exe --port 1420 --open` | Phục vụ UI tại `http://127.0.0.1:1420` |
| Mở nhanh tệp bất kỳ trong project | `Ctrl + P` -> gõ tên tệp | `search.files` tôn trọng `.gitignore` |
| Biên dịch & chạy tương tác `stdin`/`stdout` | `F5` hoặc nút **Run** trên Topbar | `runner.rs` -> biên dịch log Output -> chạy trong PTY Terminal |
| Chấm nhiều test-case C++/Rust/Go/Python | `Ctrl + J` -> tab **Tests** -> **Run all** | `run.tests` đo `timeMs` & `memoryKb`, chấm `AC/WA/TLE/RE` |
| Ngủ đông / đánh thức LSP thủ công | Click pill `clangd` / `rust-analyzer` / `gopls` / `pyright` trên `StatusBar` | `lsp.sleep` / `lsp.restart` + phát lại `didOpen` |
| Thực thi cell `.ipynb` & phân trang DataFrame | `Ctrl + Enter` trong `NotebookViewer` | `kernel.execute` -> `bin/py-kernel.py` + `kernel.page` |
| Ngắt cell Python đang treo vòng lặp | Nút **Interrupt** trên thanh `NotebookViewer` | `kernel.interrupt` gửi `SIGINT` giữ nguyên biến đã nạp |
| Cài thêm gói Python vào bộ portable | `python -m pip install <pkg>` hoặc `uv pip install <pkg>` trong Omni PowerShell | Ghi vào `toolchains/py312/Lib/site-packages`, cache ở `data/caches/` |
| Chạy kiểm toán Zero-C-Leak đầy đủ | `powershell -NoProfile -ExecutionPolicy Bypass -File .\scripts\verify-zero-leak.ps1 -SkipBuild` | Kiểm tra diff thư mục `C:\Users\*` + RPC `env.report` |
| Ép thu hồi RAM khẩn cấp | Bấm icon tia sáng trên `ResourceGuardPill` ở Topbar | `POST /api/system/cleanup` + `runtime.GC()` + `FreeOSMemory()` |
| Tắt hẳn tiến trình Agent nhưng giữ phiên | Bấm nút **Stop** đỏ trong Unified Glass Composer | `POST /api/agent/cancel` -> `session/cancel` JSON-RPC |

---

### 12.5. Thuật ngữ Kỹ thuật & Từ điển Dự án (Glossary)

| Thuật ngữ | Giải thích chuẩn xác trong kiến trúc OmniIDE |
| :--- | :--- |
| **ACP (`agy acp --stdio`)** | *Agent Client Protocol* — giao thức JSON-RPC 2.0 qua standard I/O biến `toolchains/cli/agy.exe` thành tiến trình nền giữ ngữ cảnh liên tục theo từng dự án. |
| **C ABI (`core-native.dll`)** | Giao diện nhị phân chuẩn ngôn ngữ C (`extern "C"`) giúp cả Rust (`libloading`) và Go (`LazyDLL`) gọi hàm C++17 tốc độ cao mà không phụ thuộc runtime C++. |
| **CDP Bridge (`:9222`)** | Cầu nối *Chrome DevTools Protocol* kết nối vào cổng debug của WebView2 nhúng để đọc lỗi Console, Network HTTP và DOM theo thời gian thực. |
| **Clean Slate** | Quy trình dọn sạch token cá nhân, cache, session lịch sử và profile trình duyệt trong `data/` trước khi đóng gói phát hành bản portable sạch. |
| **D1 SQLite WAL** | Cơ chế lưu trữ SQLite thuần Go (`modernc.org/sqlite`) bật `journal_mode=WAL` tại `data/sim/d1/*.sqlite` để giả lập Cloudflare D1 hoàn toàn offline. |
| **Dual Watchdog** | Hệ thống giám sát bộ nhớ hai lớp (Rust `sysinfo` mỗi 2s + Go Win32 `K32GetProcessMemoryInfo` mỗi 3s) tự ngủ LSP ở `4,200 MB` và cảnh báo ở `5,000 MB`. |
| **Zero-C-Leak Isolation** | Nguyên tắc thiết kế bất biến: 0 byte dữ liệu, cache, cấu hình, profile trình duyệt hay key được phép ghi ra ổ `C:\Users\*` hoặc Registry hệ điều hành. |
| **Windows Job Object** | Đối tượng nhân Windows gắn cờ `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` trong `crates/omni-core/src/proc.rs`, bảo đảm đóng/crash IDE là diệt sạch 100% cây tiến trình con. |
| **Micro-Kernel (`py-kernel.py`)** | Nhân thực thi Python 3.12 thu gọn (`275 dòng`) giao tiếp JSON-lines thay thế `ipykernel`/`pyzmq`, hỗ trợ giữ biến xuyên cell, chụp `matplotlib Agg` và phân trang DataFrame. |
| **Myers O(ND) Diff** | Thuật toán tìm khác biệt dòng tối ưu cài đặt bằng C++17 trong `native/src/diff.cpp` & `fast_search.cpp` phục vụ Git Diff và `ToolActionCard` (`+N -M`). |
| **On-Demand LSP Sleep** | Cơ chế tự cho Language Server (`clangd`, `rust-analyzer`, `gopls`, `pyright`) ngủ đông sau `300s` không dùng và tự động phát lại `didOpen` khi người dùng quay lại. |
| **Reverse-RPC (`session/request_permission`)** | Yêu cầu ngược từ tiến trình con `agy acp` gửi lên Go daemon để bật thẻ **Allow / Deny** cho người dùng duyệt trước khi Agent thực thi thao tác nhạy cảm. |
| **Single Source of Truth (`dist-portable/OmniIDE`)** | Bản dựng portable sạch chuẩn cuối (`75,670` tệp, `6.36 GB`) đã đồng bộ đầy đủ binary và 60 thư viện Python để phát hành hoặc đồng bộ ngược. |
| **Sparse Record Index** | Cấu trúc chỉ mục thưa trên vùng nhớ ánh xạ tệp (`omni_index_open`) cho phép mở tức thì file CSV/JSONL hàng GB với mức RAM tiêu thụ hằng số. |
| **Unified 16px Glass Composer** | Khung soạn thảo prompt thống nhất bo góc `16px` tích hợp `@` mentions, `/` slash commands, `ModelSelector`, chọn Effort và `View Usage`. |
| **Vibe Glass** | Ngôn ngữ giao diện kính mờ trong suốt của OmniIDE kết hợp Win32 Acrylic (`Some((13, 15, 18, 195))`), hình nền tùy biến và CSS `backdrop-filter`. |

---

### 12.6. Lộ trình Phát triển (Development Roadmap)

| Giai đoạn | Hạng mục kiến trúc trọng tâm | Mục tiêu kỹ thuật |
| :--- | :--- | :--- |
| **Ngắn hạn (v0.2)** | Bổ sung bộ cài **Multi-Profile Workspace Presets** & Tối ưu tốc độ nén/giải nén | Cho phép đóng gói tự động bản rút gọn theo chuyên ngành (`Lite CP ~1.5 GB`, `AI/ML Edition ~3.2 GB`, `Full Polyglot 6.36 GB`) ngay trong `package-portable.ps1`. |
| **Trung hạn (v0.3)** | Nâng cấp **MCP Registry UI & Remote Cloud Sync tùy chọn** | Hỗ trợ bật/tắt trực quan từng tool MCP con trên giao diện, đồng thời đóng gói tính năng mã hóa export/import workspace profile giữa các máy. |
| **Dài hạn (v0.4+)** | Mở rộng **Multi-Agent Swarm** trên nền `agy acp` & Hỗ trợ GPU CUDA/DirectML Portable | Phối hợp đa worker ACP (Planner / Coder / Red-Team Auditor) song song theo từng branch Git cô lập và tùy chọn plugin PyTorch GPU/DirectML cho máy trạm có card đồ họa rời. |

---

### 12.7. Tham chiếu Hợp đồng TypeScript Toàn cục (`src/lib/v2Types.ts`) & Hướng dẫn Mở rộng Hệ thống

#### A. Toàn bộ Hợp đồng Giao tiếp UI <-> Go Harness (`src/lib/v2Types.ts`, 281 dòng)
Để đóng góp thêm giao diện hoặc tích hợp công cụ mới vào Frontend React 19, tham chiếu nguyên bản các interface chuẩn hóa dùng chung giữa React UI và Go `harness-daemon`:

```typescript
export type SingleRunLanguage = 'rust' | 'cpp' | 'c' | 'go' | 'python' | 'js' | 'ts';
export type LivePreviewMode = 'static' | 'react_vite';

export interface DiffHunkV2 {
  id: string;
  oldStart: number;
  oldLines: number;
  newStart: number;
  newLines: number;
  lines?: string[];
  removed?: string;
  added?: string;
}

export interface DiffProposalV2 {
  path: string;
  oldContent: string;
  newContent: string;
  hunks: Array<Omit<DiffHunkV2, 'id'>>;
  applied: boolean;
  engine: string;
}

export interface RamSnapshotV2 {
  totalRssMb: number;
  limits: { idleTargetMb: number; softLimitMb: number; hardLimitMb: number };
  softExceeded: boolean;
  hardExceeded: boolean;
  processes: Array<{
    name: string; kind: string; pid: number; rssMb: number;
    state: 'running' | 'sleeping' | 'stopped';
  }>;
}

export interface ContextChipItem {
  id: string;
  kind: 'file' | 'selection' | 'terminal' | 'devtools';
  label: string;
  path?: string;
  range?: string;
  snippet?: string;
}

export interface PermissionOptionV2 { optionId: string; name: string; kind?: string; }
export interface PermissionRequestV2 {
  permissionId: string; toolCallId?: string; toolName?: string;
  title?: string; target?: string; options: PermissionOptionV2[];
}

export interface ToolActionState {
  id: string; name: string;
  kind?: 'read' | 'edit' | 'execute' | 'search' | 'other';
  title?: string; target?: string;
  status: 'running' | 'done' | 'error';
  argsPreview?: string; outputPreview?: string;
  diffLines?: string[]; added?: number; removed?: number; durationMs?: number;
  diffProposal?: DiffProposalV2; diffResolved?: 'accepted' | 'rejected';
  permissionRequest?: PermissionRequestV2; permissionResolved?: 'allowed' | 'denied';
}

export interface AgentStreamEventV2 {
  kind: 'thinking' | 'text' | 'tool_call' | 'tool_call_update' | 'diff_preview'
      | 'tool_result' | 'permission_request' | 'session_title' | 'usage' | 'done' | 'error';
  sessionId?: string; acpSessionId?: string; text?: string;
  toolCallId?: string; toolName?: string;
  toolKind?: 'read' | 'edit' | 'execute' | 'search' | 'other';
  title?: string; target?: string; status?: 'running' | 'done' | 'error';
  args?: any; result?: string; diffJson?: DiffProposalV2;
  diffLines?: string[]; added?: number; removed?: number;
  permissionId?: string; options?: PermissionOptionV2[];
  isError?: boolean; inputTokens?: number; outputTokens?: number;
}

export interface AuthStatusV2 {
  authenticated: boolean;
  oauthConnected?: boolean;
  authMode?: 'agy_cli' | 'oauth' | 'api_key' | 'none';
  agyAvailable?: boolean; agyPath?: string; agyVersion?: string; agyConfigDir?: string;
  endpointStatus?: 'ready' | 'starting' | 'idle' | 'unauthenticated' | 'disconnected' | 'missing';
  requiresManualCode?: boolean;
  hasApiKey?: boolean; maskedApiKey?: string;
  email?: string; accountEmail?: string; fullName?: string; givenName?: string;
  avatarUrl?: string; tier?: string; vaultPath?: string;
  pendingUrl?: string; authUrl?: string; auth_url?: string; lastError?: string;
}

export interface AgentSessionSummaryV2 {
  id: string; acpSessionId?: string; projectRoot: string; title: string;
  model?: string; effort?: string; turnCount: number; createdAt: number; updatedAt: number;
}
export interface AgentSessionV2 extends AgentSessionSummaryV2 { turns: AgentTurnV2[]; }
export interface AgentTurnV2 {
  id: string; userText: string; chips?: ContextChipItem[];
  thinking?: string; thoughtDurationMs?: number; toolCalls?: ToolActionState[];
  assistantText?: string; error?: string; createdAt: number; streaming?: boolean;
}

export interface SingleRunOutputV2 {
  exitCode: number; stdout: string; stderr: string;
  durationMs: number; command: string; tempCleaned?: boolean;
}
export interface LiveServerStateV2 {
  id: string; mode: LivePreviewMode; rootDir: string; entry?: string;
  url: string; port: number; pid?: number; running: boolean; revision: number; lastError?: string;
}
export interface CdpConsoleItem {
  level: 'error' | 'warn' | 'log' | 'info'; text: string; url?: string; line?: number;
}
export interface SecurityFindingV2 {
  id: string; severity: 'critical' | 'high' | 'medium' | 'low' | 'info';
  title: string; target: string; evidence: string; remediation?: string;
}
export interface AuditReportV2 {
  startedAt: string; targetUrl: string; stage: string; passed: boolean;
  findings: SecurityFindingV2[];
}
export interface ConnectorItem {
  kind: 'cloudflare' | 'google_drive' | 'github' | 'cdp_devtools';
  displayName: string; enabled: boolean;
  oauthStatus: 'disconnected' | 'pending' | 'connected';
}
export interface AntigravityModelsUsageV2 {
  source: 'agy_cli' | 'cached' | 'catalog_fallback';
  agyAvailable: boolean; agyPath?: string; agyVersion?: string;
  authenticated: boolean; accountEmail?: string;
  activeModel: string; activeEffort?: string;
  models: Array<{
    id: string; name: string; displayName: string;
    group: 'gemini' | 'claude_gpt'; badge?: string; badgeTone?: 'new' | 'warn' | 'info';
    defaultEffort?: string; effortOptions?: Array<{ id: string; label: string }>; available: boolean;
  }>;
  usage: Array<{
    id: 'gemini' | 'claude_gpt'; title: string;
    weeklyLimit: { percentLeft: number; resetText?: string; known: boolean };
    fiveHrLimit: { percentLeft: number; resetText?: string; known: boolean };
  }>;
  updatedAt: number; error?: string;
}
```

#### B. Hợp đồng Trạng thái Giao diện Zustand Toàn cục (`src/lib/store.ts`, 288 dòng)
Toàn bộ trạng thái layout của cửa sổ IDE (tabs, panels, StatusBar, Runner, Terminal, Settings, FX) được đồng bộ qua Zustand Store và lưu khôi phục vào `data/config/state.json`:

```typescript
export type TabKind = ViewKind | 'diff' | 'live_preview' | 'settings' | 'welcome';
export type SidebarView = 'files' | 'search' | 'git' | 'outline';
export type BottomView = 'terminal' | 'tests' | 'output';

export type DiffSpec =
  | { source: 'git'; path: string; staged: boolean }
  | { source: 'commit'; id: string; parent: string | null; path: string; oldPath?: string | null }
  | { source: 'text'; left: string; right: string; leftLabel: string; rightLabel: string };

export interface Tab {
  id: string; kind: TabKind; path: string; title: string; dirty?: boolean;
  diff?: DiffSpec; previewUrl?: string; previewMode?: 'static' | 'react_vite';
  serverId?: string; source?: boolean;
}

export interface PanelLook { opacity: number; blur: number; }
export interface Theme {
  background: string | null; dim: number; accent: string;
  editor: PanelLook; sidebar: PanelLook; terminal: PanelLook;
}

export interface Settings {
  theme: Theme;
  fx: {
    trail: boolean;
    trailMode: 'polygon-mesh' | 'starlight';
    pet: boolean;
    petKind: 'fox' | 'cat' | 'blob' | 'robot';
  };
  editor: { fontSize: number; tabSize: number; wordWrap: boolean; ligatures: boolean };
  lsp: { idleSleepSec: number; ramWarnMb: number };
  runner: { timeLimitMs: number; cppStd: string; buildMode: 'debug' | 'release' };
  agent: { provider: string; model: string; tools: boolean; context: boolean };
}

export interface TerminalInfo {
  id: string; title: string; shell: string; cwd: string;
  alive: boolean; exitCode: number | null;
}

export interface RunState {
  id: string; path: string;
  phase: 'compiling' | 'running' | 'failed' | 'cancelled' | 'exited';
  terminal?: string;
}

export interface State {
  info: any | null;
  connected: boolean;
  tabs: Tab[];
  active: string | null;
  sidebar: SidebarView;
  sidebarOpen: boolean;
  bottom: BottomView;
  bottomOpen: boolean;
  agentOpen: boolean;
  paletteOpen: boolean;
  settings: Settings;
  toasts: Array<{ id: number; kind: 'info' | 'error' | 'success'; text: string }>;
  reveal: { path: string; line: number; col: number; nonce: number } | null;
  cursor: { line: number; col: number } | null;
  memory: any | null;
  lsp: any[];
  gitBranch: string;
  gitSummary: { modified: number; staged: number; untracked: number; conflicted: number; ahead: number; behind: number } | null;
  harnessConnected: boolean;
  folderPickerOpen: boolean;
  mcpConfirm: { id: string; server: string; tool: string; args: any } | null;
  output: string;
  terminals: TerminalInfo[];
  activeTerminal: string | null;
  run: RunState | null;
}
```

#### C. Hướng dẫn Nhanh Khi Nhà Phát Triển Muốn Mở Rộng OmniIDE

1. **Thêm một Ngôn ngữ Lập trình / LSP Mới**:
   - Đặt binary compiler và LSP vào `toolchains/<ten_ngon_ngu>/`.
   - Khai báo biến môi trường cô lập & thứ tự `PATH` trong `crates/omni-core/src/env_injector.rs` + `bin/omni-shell-init.ps1` + `harness/internal/runner/single_runner.go` (`PortableEnv`).
   - Thêm spec Language Server vào `SPECS` trong `crates/omni-core/src/lsp_manager.rs`.
   - Đăng ký phần mở rộng và CodeMirror grammar vào `LANGS` & `grammarFor()` trong `src/lib/lang.ts`, và thêm nhánh biên dịch/chạy trong `crates/omni-core/src/runner.rs` + `single_runner.go`.

2. **Thêm một MCP Server hoặc Built-in Tool Mới**:
   - Để thêm tool nội bộ chạy ngay trong `harness-daemon.exe`: bổ sung schema & handler vào `harness/internal/mcp/builtin.go` (gắn `Confirm: true` nếu là thao tác shell/mạng nhạy cảm).
   - Để nối một MCP Server ngoài không đụng tới mã nguồn Go: chỉ cần thêm entry `"type": "stdio"` hoặc `"type": "http"` trong tab **Settings -> Antigravity & MCP** (hoặc gửi WS `mcp.registry.set`), lưu trong `data/config/mcp_registry.json`, dùng biến `${DATA}` và `${secret:<TEN_SECRET>}` để giữ nguyên **Zero-C-Leak**.

3. **Thêm một Cổng/API Endpoint cho Frontend**:
   - Định nghĩa route mới trong `harness/cmd/harness-daemon/v2_routes.go` (nhớ dùng `writeJSON`/`writeErr`, mọi endpoint tự động được bảo vệ bởi `auth.Middleware`), khai báo contract TS vào `src/lib/v2Types.ts`, và gọi bằng `apiGet` / `apiPost` trong `src/lib/v2Api.ts`.

4. **Bổ sung hoặc Tùy biến `CanvasFxOverlay` & `StatusPet`**:
   - Hai chế độ vệt con trỏ (`trailMode`) hỗ trợ sẵn là `'polygon-mesh'` và `'starlight'`.
   - Bốn linh vật `StatusPet` tích hợp trên `StatusBar` gồm `'fox'`, `'cat'`, `'blob'` và `'robot'`, lắng nghe bus `onMood` (`'celebrate'` / `'confused'`) từ `src/lib/run.ts`.

---

<p align="center">
  <b>OmniIDE — Portable All-in-One AI Workspace</b><br/>
  <i>Zero-C-Leak · Polyglot Rust/C++17/Go/React 19/Python 3.12 · Persistent Antigravity ACP Endpoint</i>
</p>
