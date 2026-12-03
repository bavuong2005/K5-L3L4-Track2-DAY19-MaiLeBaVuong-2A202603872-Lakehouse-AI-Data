# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- **Họ và tên:** Mai Lê Bá Vương
- **MSSV:** 2A202603872
- **Lớp:** L3L4-Track2
- **Repo bài nộp:** https://github.com/bavuong2005/K5-L3L4-Track2-DAY19-MaiLeBaVuong-2A202603872-Lakehouse-AI-Data
- **Commit code & log được nộp:** `38cb00d` (kèm commit báo cáo kế tiếp trên nhánh `main`)
- **Python, hệ điều hành và phiên bản dependency thực tế:**
  - Hệ điều hành: Windows (win32)
  - Python: `3.11.9` (trong `.venv`)
  - Dependencies: `pytest==8.4.2`, `numpy==2.0.2` (cài từ `lab/config/requirements.txt`)

## 2. Tóm tắt cách làm

Trong Lab 19, tôi hoàn thiện toàn bộ 5 milestone core (**M1–M5**) và phần nâng cao tùy chọn (**Stretch S1**) trong [lab/src/template.py](../../lab/src/template.py), giữ nguyên hoàn toàn 17 file khóa trong `lab/config/FROZEN.sha256` (`python lab/tools/check_frozen.py` báo `FROZEN OK: 17/17 protected files match.`).

- **Ghim Run Manifest & Time Travel (M1):** Tạo hợp đồng tái lập (`run_manifest.json`) ghim cố định `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. Sau khi cập nhật bảng từ corpus v1 (`1.5%`) sang v2 (`2.0%`), đọc lại `run_manifest.json` từ đĩa và truy vấn `table.read_rows(snapshot_id=...)` để dựng lại chính xác dữ liệu cũ mà không làm rollback `current_snapshot_id`.
- **Direct Path vs. Catalog (M2):** Đối chiếu `DirectPathTableReader` (chỉ đọc trực tiếp từ `metadata.json` và chặn ghi bằng `PermissionError`) với `LocalIcebergCatalog` (quản lý con trỏ metadata và commit atomic tạo snapshot mới).
- **Xóa logic và xóa vật lý (M3):** Tách chunk thu hồi `CHUNK-RECALL-01` vào một commit/file riêng để quan sát đầy đủ 3 pha: `logical_delete` → `expire_snapshots(keep_last=1)` → `remove_orphan_files()`.
- **Cập nhật vector gia tăng theo content hash (M4):** Dùng khóa tổng hợp `(chunk_hash, model_id, dimension)` để bỏ qua các chunk không đổi và bảo toàn toàn bộ hàng vector cũ khi nâng cấp chiều MRL `64 → 128`.
- **Partition Pruning (M5):** Cấu hình `bucket(4, depot_id)` và `truncate(2, region)`, tách 8 chunks thành 4 file theo `depot_id` để tầng manifest bỏ qua các file không khớp trước khi quét dữ liệu.
- **Stretch S1 (v2 → v3):** Nâng cấp bảng từ `format-version=2` lên `3` (`upgrade_to_v3()`), bật `_row_id`, thực hiện xóa logic sinh sidecar JSON mô phỏng Puffin Deletion Vector (`puffin/dv-*.json`), và kiểm chứng Time Travel xuyên suốt giữa snapshot v2 và v3.

**Giới hạn của môi trường mô phỏng:**
- `LocalIcebergCatalog` / `LocalIcebergTable` dùng định dạng **JSON/JSONL** mô phỏng khái niệm Iceberg v2/v3 trên filesystem cục bộ (lock file + `os.replace`), không sinh bảng Iceberg/Parquet chuẩn cho DuckDB/Spark mở trực tiếp và không phải REST Catalog phân tán.
- `DeterministicMrlEmbedder` là test double tạo vector L2 từ hash token + prefix slicing để kiểm đếm số lần gọi, không tải model Qwen và không đo chất lượng ngữ nghĩa.
- `bucket_transform` dùng MD5 thay vì Murmur3 của Iceberg production; sidecar `puffin/dv-*.json` là JSON mô phỏng thay vì file Puffin binary chuẩn.

## 3. Kết quả và bằng chứng

- **Code bài làm:** [lab/src/template.py](../../lab/src/template.py) (commit `38cb00d`)
- **Log tự kiểm Core (M1–M5):** [lab/results/pytest-core.txt](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected in 0.64s`)
- **Log Edge Cases & FROZEN:** [lab/results/pytest-edge.txt](../../lab/results/pytest-edge.txt) (`20 passed in 3.10s`)
- **Log Stretch S1:** [lab/results/pytest-stretch.txt](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected in 0.30s`)
- **Run Manifest do M1 tạo:** [lab/results/run_manifest.json](../../lab/results/run_manifest.json)

### M1 — Time Travel và Run Manifest

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m1 -v` (và tổng hợp trong [pytest-core.txt](../../lab/results/pytest-core.txt))
- **Kết quả quan sát được:**
  - `snap_v1 = 1001`, `snap_v2 = 1002`, `current_snapshot_after_time_travel = 1002`, `read_did_not_rollback = True`.
  - Đọc ngược [run_manifest.json](../../lab/results/run_manifest.json) ghim `snapshot_id: 1001`, truy vấn Time Travel trả về `CHUNK-COD-01A` với phí COD `1.5%` và đủ `8` `chunk_hash` lịch sử.
  - Truy vấn bảng mới nhất trả về `CHUNK-COD-01A` với phí COD `2.0%`; con trỏ hiện tại của bảng vẫn giữ nguyên ở `snap_v2 = 1002` (không bị rollback).
  - **2/2 tests PASSED.**

### M2 — Direct Path và Catalog

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m2 -v` (tổng hợp trong [pytest-core.txt](../../lab/results/pytest-core.txt))
- **Kết quả quan sát được:**
  - `DirectPathTableReader` đọc được đúng `8` dòng từ `metadata.json` và ném `PermissionError` khi gọi `write_rows(...)` (`direct_write_blocked = True`).
  - Ghi thêm 1 chunk mới qua `LocalIcebergCatalog` thành công, tổng số dòng tăng lên `9` (`catalog_count_after_write = 9`) và snapshot tiến lên (`catalog_snapshot_advanced = True`).
  - **1/1 test PASSED.**

### M3 — Delete-But-Still-There

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m3 -v` (tổng hợp trong [pytest-core.txt](../../lab/results/pytest-core.txt))
- **Kết quả quan sát được:**
  - **Sau `logical_delete(["CHUNK-RECALL-01"])`:** `present_in_latest = False`, nhưng `present_in_prior_snapshot = True` và file vật lý vẫn còn trên đĩa (`physical_file_exists_after_delete = True`).
  - **Sau `expire_snapshots(keep_last=1)`:** Đọc snapshot cũ qua API catalog ném `KeyError` (`prior_snapshot_readable_after_expire = False`), nhưng file vật lý vẫn chưa bị xóa (`physical_file_exists_after_expire_before_orphan = True`).
  - **Sau `remove_orphan_files()`:** Engine xóa file mồ côi (`removed_orphan_files` chứa file data của chunk thu hồi) và lúc này `physical_file_exists_after_orphan_cleanup = False`.
  - **2/2 tests PASSED.**

### M4 — Hash-Keyed Incremental Re-Embed

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m4 -v` (tổng hợp trong [pytest-core.txt](../../lab/results/pytest-core.txt))
- **Kết quả quan sát được:**
  - Lượt 1 (corpus v1, 64d): `initial_embed_calls = 8`.
  - Lượt 2 (corpus v2, 64d — chỉ 2 chunks đổi nội dung): `incremental_embed_calls = 2` (6 chunks không đổi tái sử dụng vector cũ).
  - Lượt 3 (cutover 128d trên corpus v2): `cutover_dim128_calls = 8`.
  - Tổng cộng `total_embedding_rows = 18` (`8 + 2 + 8`) và `has_both_dim64_and_dim128 = True`, chứng minh hai chiều vector cùng tồn tại song song không ghi đè lẫn nhau.
  - **2/2 tests PASSED.**

### M5 — Partition Pruning

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m5 -v` (tổng hợp trong [pytest-core.txt](../../lab/results/pytest-core.txt))
- **Kết quả quan sát được:**
  - 8 chunks được chia thành `total_files = 4` data files theo 4 bưu cục (`HN-CG`, `HN-DD`, `SG-Q1`, `DN-HC`).
  - Khi gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`: `files_pruned = 3` (≥ 2), `files_scanned = 1`, và trả về đúng `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.
  - **1/1 test PASSED.**

### Stretch S1: v2→v3 (tùy chọn, +5)

- **Lệnh kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -m stretch -v` (lưu tại [pytest-stretch.txt](../../lab/results/pytest-stretch.txt))
- **Kết quả quan sát được:**
  - Bảng khởi tạo ở v2 với `8` dòng (`snap_v2`), sau khi gọi `upgrade_to_v3()` thì `format_version_after_upgrade = 3`.
  - Sau khi gọi `logical_delete(["CHUNK-SLA-04B"])` ở v3: sinh sidecar JSON mô phỏng deletion vector tại `puffin/dv-*.json` (`puffin_dv_created = True`), tất cả dòng ở `snap_v3` đều có `_row_id` (`row_ids_present = True`).
  - Time Travel đồng thời đọc được `v2_snapshot_count = 8` và `v3_snapshot_count = 7` (chênh lệch đúng 1 chunk đã xóa).
  - **2/2 stretch tests PASSED.**

## 4. Quyết định kỹ thuật

- **Quyết định:** Trong `reembed_incremental` (M4), khởi tạo danh sách kết quả bằng bản sao toàn bộ `existing_embeddings` (`output = list(existing_embeddings)`) và lập chỉ mục bằng khóa tổng hợp `(chunk_hash, model_id, dimension)` thay vì chỉ dùng `chunk_id` hoặc ghi đè danh sách cũ.
- **Đầu vào / Đầu ra:** Đầu vào gồm danh sách `chunks`, `existing_embeddings`, `embedder`, `model_id`, `dimension`; đầu ra là tập vector hợp nhất giữ nguyên mọi hàng cũ và chỉ append thêm các bản ghi mới có khóa chưa xuất hiện.
- **Đánh đổi (Trade-off):** Lưu song song các chiều vector cũ (64d) và mới (128d) làm tăng dung lượng lưu trữ tạm thời (18 hàng thay vì 8 hàng), nhưng đổi lại cho phép **zero-downtime cutover** và truy hồi lịch sử theo đúng `run_manifest.json` cũ mà không làm gián đoạn hệ thống đang phục vụ.
- **Phân biệt với production:** Trong production (ví dụ Iceberg + DuckDB/Spark + Qwen thật), bảng vector thường lưu trên Parquet phân vùng theo `(model_id, dimension)` và dọn phiên bản cũ bằng chính sách retention/expire snapshots; còn trong bài này toàn bộ được mô phỏng in-memory kết hợp hash embedder xác định để cô lập và kiểm chứng logic tái sử dụng vector.

## 5. Khó khăn và cách xử lý

- **Lỗi thực tế gặp phải:** Khi chạy `pytest` trên Windows, các test sử dụng fixture `tmp_path` gặp lỗi `PermissionError: [WinError 5] Access is denied: 'C:\\Users\\ASUS\\AppData\\Local\\Temp\\pytest-of-ASUS'` ở bước setup do thư mục temp cũ bị giới hạn quyền truy cập.
- **Cách tái hiện:** Chạy `python lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch"` với thư mục temp mặc định của Windows.
- **Cách xử lý & kiểm tra lại:** Giữ nguyên toàn bộ file test và cấu hình `FROZEN`, chỉ truyền cờ `--basetemp=<thư_mục_tạm_sạch>` khi chạy `test_lab.py`. Sau khi truyền `--basetemp`, toàn bộ **8/8 core tests**, **2/2 stretch tests**, **20/20 edge + frozen tests** và **5/5 content scope tests** đều đạt `PASSED` và `check_frozen.py` giữ nguyên `FROZEN OK: 17/17`.

## 6. Tự đánh giá và sử dụng AI

- **Tự đánh giá theo `docs/RUBRIC.md`:**
  - CP1 / M1 (25đ — bắt buộc): Đạt đủ tiêu chí (2/2 test pass, có `run_manifest.json`).
  - CP2 / M2 (10đ): Đạt đủ tiêu chí (1/1 test pass).
  - CP3 / M3 (25đ — bắt buộc): Đạt đủ tiêu chí (2/2 test pass).
  - CP4 / M4 (25đ — bắt buộc): Đạt đủ tiêu chí (2/2 test pass).
  - CP5 / M5 (15đ): Đạt đủ tiêu chí (1/1 test pass).
  - Tổng điểm core tự đánh giá: **100/100**.
  - Stretch S1 (+5đ bonus tách riêng): Đạt đủ tiêu chí (2/2 stretch test pass) → **+5/5**.
- **Sử dụng AI & tự kiểm chứng:**
  - Công cụ AI đã sử dụng: **Antigravity** (hỗ trợ đọc tài liệu repo, tổng hợp checklist, gợi ý triển khai `lab/src/template.py`, chẩn đoán lỗi `PermissionError` của `pytest` trên Windows và rà soát checklist nộp bài).
  - Cách tự kiểm chứng: Mọi hàm đều được chạy kiểm chứng trực tiếp bằng `.venv\Scripts\python.exe` trên máy cá nhân với `check_frozen.py`, `template.py`, `test_lab.py` (core, stretch, edge cases, frozen, content scope), và toàn bộ log trong `lab/results/` đều được sinh nguyên trạng từ lần chạy thật, không chỉnh sửa tay.

## 7. Tài liệu tham khảo

- Tài liệu đề bài trong repo: `README.md`, `docs/student_guide.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/RULES.md`, `docs/SUBMISSION.md`, `docs/references/README.md`, `docs/references/duckdb/iceberg_duckdb_reference.sql`.
- Apache Iceberg Table Specification: https://iceberg.apache.org/spec/
- Apache Iceberg Puffin Specification: https://iceberg.apache.org/puffin-spec/
