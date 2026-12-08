# iChanger — Modular Device Profile Manager

Repository gồm source tweak gốc và Profile Core mới. Core/CLI đã build/test trên Windows và macOS. Target **iOS Profile Manager preview** mới ở `ios/iChanger.App`, dùng UIKit và cùng Core .NET; xem `docs/IOS_APP_BUILD.md` trong source archive. Chưa có runtime injection hoặc backup/restore engine. Chỉ ghi nhận device QA khi có báo cáo chạy thật. Không dùng các `.deb` cũ làm release cho iOS 18.1.1/RootHide.

Build cloud: xem tab **Actions → Profile Core build** trong fork. Workflow build/test trên Windows và macOS, xuất CLI cùng báo cáo kiểm chứng. Mã Core được chuyển qua browser trong `ci-source.zip`; giải nén để có source tree đầy đủ. Chi tiết trong `docs/GITHUB_BUILD.md` bên trong archive. macOS Core build chưa phải bản cài iOS.

## Chạy bản CLI Windows đã tạo

Executable local: `artifacts/phase2/windows/iChanger.Cli.exe`. Bản framework-dependent cần .NET 10 runtime; không cần SDK để chạy. Máy hiện tại đã có runtime và bản CLI đã được kiểm tra bằng integration tests.

```powershell
$cli = 'C:\app\ichanger\artifacts\phase2\windows\iChanger.Cli.exe'
$store = Join-Path $env:LOCALAPPDATA 'iChanger\ProfileCore'
& $cli help
& $cli init --store $store
$profile = & $cli import --store $store --file 'C:\app\ichanger\examples\iphone-11-pro-max.profile.json' | ConvertFrom-Json
& $cli list --store $store
& $cli effective --store $store --id $profile.profile_id
& $cli history --store $store --id $profile.profile_id
```

`init` tạo một SQLite store riêng tư và nhập template/base/shared mẫu có nguồn. Không tạo observation hoặc kết nối iPhone. Bare Profile import yêu cầu reference library tương ứng đã tồn tại. Re-import cùng ID/version/desired hash là no-op; lịch sử phân kỳ bị từ chối.

CLI có create/update/set/mode/duplicate/archive/delete/import/export, history/compare/effective/snapshot, Shared Configuration impact/retarget và legacy inspect/review/migrate. Chạy `help` để xem flags. Exit codes: 0 thành công, 2 validation/conflict/review required, 3 storage/database I/O, 1 lỗi nội bộ/resource không dự kiến. Legacy import trả 2 với quarantine ID và review token; đây không phải Profile đã migrate.

## Build và kiểm tra

SDK khóa ở `global.json`: .NET 10.0.404. Script dưới dùng SDK riêng tại `%USERPROFILE%\.codex\toolchains\dotnet-10.0.404` nếu có, hoặc `dotnet` trong PATH. Script không tự tải/cài SDK; dùng nguồn [Microsoft chính thức](https://learn.microsoft.com/en-us/dotnet/core/install/windows) khi cần cài trên máy khác.

```powershell
Set-Location 'C:\app\ichanger'
& .\tools\dotnet.ps1 restore iChanger.slnx --locked-mode
& .\tools\dotnet.ps1 test windows/iChanger.Core.Tests/iChanger.Core.Tests.csproj --no-restore
& .\tools\dotnet.ps1 publish windows/iChanger.Cli/iChanger.Cli.csproj --no-restore -c Release --self-contained false -o artifacts/phase2/windows
$env:PYTHONDONTWRITEBYTECODE = '1'
python -m unittest discover -s tests/integration -v
```

Contract tests Python cần venv jsonschema ngoài repo theo [kế hoạch](docs/IMPLEMENTATION_PLAN.md). Core tests dùng SQLite thật và test double cho observation; bao gồm process writer bị kết thúc đột ngột và mở lại DB. Không có kết quả nào được coi là device QA.

## Tài liệu

- [Phase 2: triển khai, kết quả và giới hạn](docs/PHASE2_CORE.md).
- [Kiến trúc](docs/ARCHITECTURE.md), [schema](docs/PROFILE_SCHEMA.md), [data model](docs/DATA_MODEL.md).
- [Runtime design](docs/RUNTIME_DESIGN.md), [backup/restore design](docs/BACKUP_RESTORE_DESIGN.md), [kế hoạch](docs/IMPLEMENTATION_PLAN.md).
- [Repository audit](docs/REPOSITORY_AUDIT.md), [dependency audit gốc](docs/DEPENDENCY_AUDIT.md), [iOS/RootHide compatibility](docs/IOS_18_COMPATIBILITY.md).
- [Third-party notices](third_party/NOTICE.md), lockfiles và [JCS source provenance](third_party/jcs/UPSTREAM.json).

Source gốc được giữ nguyên trong Git; hai tên file không hợp lệ trên Windows vẫn nằm trong Git object/index và bị loại khỏi sparse working tree. Chưa xác nhận tương thích RootHide, chưa build iOS package hoặc cài lên thiết bị.
