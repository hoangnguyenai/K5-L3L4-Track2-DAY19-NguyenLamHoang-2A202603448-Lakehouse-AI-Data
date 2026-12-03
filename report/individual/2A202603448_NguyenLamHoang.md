# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Nguyễn Lâm Hoàng
- MSSV: 2A202603448
- Lớp: L3/L4
- Repo bài nộp: [K5-L3L4-Track2-DAY19-NguyenLamHoang-2A202603448-Lakehouse-AI-Data](https://github.com/hoangnguyenai/K5-L3L4-Track2-DAY19-NguyenLamHoang-2A202603448-Lakehouse-AI-Data)
- Commit được nộp: `d92a70380287a21b536a9a4685bf996d3400bd8d` (code, bằng chứng kiểm thử và báo cáo).
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10, Windows 10 (build 19045), NumPy 2.0.2 và pytest 8.4.2.

## 2. Tóm tắt cách làm

Bản thực hành hoàn thành M1–M5 và stretch S1 trong [template.py](../../lab/src/template.py). Mỗi bài kiểm tra thao tác bảng dùng warehouse riêng. Trình chạy nạp dữ liệu LogiX-VN, gọi API của engine được cấp và trả về các giá trị đo được từ bảng, catalog, bộ đếm embedder và filesystem.

## 3. Kết quả và bằng chứng

Các lệnh kiểm tra được chạy từ thư mục gốc của repo.

```powershell
python lab/tools/check_frozen.py
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
python lab/tools/test_lab.py lab/tests/autograder -q -m stretch
python lab/tools/test_lab.py -q
```

### M1 — Time Travel và Run Manifest

Nạp tám chunk v1, tính SHA-256 của nội dung và ghi manifest ngay sau commit đầu tiên. Sau khi cập nhật corpus theo `chunk_id`, mở lại manifest từ đĩa và dùng snapshot đã ghi để đọc lại đầu vào lịch sử. Trong lượt chạy, manifest ghim snapshot **1001**. Tám hash lịch sử được khôi phục và `CHUNK-COD-01A` chứa mức phí **1,5%**. Bản hiện hành chứa mức **2,0%** và con trỏ vẫn ở snapshot **1002** sau lần đọc lịch sử. Thao tác time travel ở đây là truy vấn một phiên bản cũ của dữ liệu. [Manifest](../../lab/results/run_manifest.json) · [Log core](../../lab/results/pytest-core.txt)

### M2 — Direct Path và Catalog

Đọc trực tiếp đường dẫn metadata trả về **8 dòng**. API ghi của direct reader ném `PermissionError`. Khi mở lại bảng qua catalog và append một chunk, kết quả tăng lên **9 dòng** và snapshot tiến lên. Catalog cục bộ kiểm tra phiên bản khi commit và cập nhật con trỏ metadata để người đọc thấy phiên bản mới. [Log core](../../lab/results/pytest-core.txt) · [Log kiểm tra biên](../../lab/results/pytest-edge.txt)

### M3 — Delete-But-Still-There

`CHUNK-RECALL-01` được append trong file riêng để theo dõi vòng đời của đúng file cần dọn.

| Sau thao tác | Chunk ở bản mới | Snapshot trước xóa qua API catalog | File thu hồi còn trên đĩa |
|---|---|---|---|
| `logical_delete` | Không còn | Đọc được và vẫn có chunk | Có |
| `expire_snapshots(keep_last=1)` | Không còn | Báo `KeyError` | Có |
| `remove_orphan_files` | Không còn | Đã hết hạn | Không |

Lượt chạy dọn **một file dữ liệu**. Việc lưu snapshot để truy lại dữ liệu và thời điểm dọn file cần được cân nhắc cùng nhau. Trong pipeline RAG thực tế, quy trình thu hồi còn cần kiểm tra các bản sao ở index và cache. [Log core](../../lab/results/pytest-core.txt)

### M4 — Hash-Keyed Incremental Re-Embed

Khóa tái sử dụng là `(chunk_hash, model_id, dimension)`. Bản thực hành sao chép danh sách vector cũ, chỉ gọi embedder cho khóa chưa có và bổ sung khóa ngay sau khi tạo vector. Cách này cũng tránh tính lặp khi một khóa xuất hiện nhiều lần trong một lượt.

| Lượt chạy | Số lần gọi embedder |
|---|---:|
| Corpus v1 ở 64 chiều | 8 |
| Corpus v2 ở 64 chiều | 2 |
| Corpus v2 ở 128 chiều | 8 |

Hai chunk COD đổi nội dung khiến lượt cập nhật chỉ cần **2/8** lần gọi so với tính lại toàn bộ. Sau khi chuyển số chiều, kết quả có **18 bản ghi**, gồm 10 bản ghi 64 chiều và 8 bản ghi 128 chiều. [Log core](../../lab/results/pytest-core.txt)

### M5 — Partition Pruning

Cấu hình `bucket(4, depot_id)` và `truncate(2, region)`, rồi ghi một file cho mỗi bưu cục. Kế hoạch lọc `HN-CG` trong vùng `HN` đọc **1/4 file** và bỏ qua **3 file** dựa vào thông tin phân vùng trong manifest. Kết quả có đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`. [Log core](../../lab/results/pytest-core.txt)

### Stretch S1: v2→v3 (tùy chọn, +5)

Nạp v2, nâng format metadata lên **3** và xóa `CHUNK-SLA-04B`. Snapshot cũ đọc được **8 dòng**. Snapshot mới trả về **7 dòng**, tất cả có `_row_id`. Một file `puffin/dv-*.json` được tạo trên đĩa để mô phỏng deletion vector. SQL tham khảo trong repo minh họa cách truy vấn phiên bản bằng `AT (VERSION => ...)`, cập nhật qua `MERGE INTO` và kiểm tra kế hoạch truy vấn bằng `EXPLAIN` trong môi trường riêng. [Log stretch](../../lab/results/pytest-stretch.txt) · [SQL tham khảo](../../docs/references/duckdb/iceberg_duckdb_reference.sql)

## 4. Quyết định kỹ thuật

Bảng corpus định danh chunk bằng `chunk_id` để cập nhật đúng bản ghi của tài liệu. Kho vector định danh theo hash nội dung, model và số chiều. Vì vậy một chunk giữ nguyên ID nhưng đổi nội dung vẫn tạo vector mới. Đổi cấu hình cũng tạo khóa mới, cho phép chạy song song index cũ và mới trong thời gian chuyển đổi. Đánh đổi là kho vector giữ thêm bản ghi lịch sử. Một hệ thống thật cần có quy định giữ và dọn các vector cũ theo vòng đời của index.

Engine dùng JSON/JSONL, sidecar deletion vector là JSON, và embedder sinh vector xác định bằng hash. Kết quả đo được là số lần gọi và hành vi phiên bản trong mô phỏng. Chất lượng truy hồi ngữ nghĩa, catalog phân tán và khả năng tương thích với tệp Iceberg/Puffin chuẩn cần được kiểm tra riêng trong môi trường thật. SQL tham khảo chưa được chạy trên DuckDB. [Phạm vi mô phỏng](../../docs/references/README.md)

## 5. Khó khăn và cách xử lý

Python có sẵn trên máy nhưng chưa có NumPy. Lượt cài đầu không kết nối được tới chỉ mục gói từ môi trường hạn chế mạng. Sau khi cài theo phiên bản trong [requirements.txt](../../lab/config/requirements.txt) vào `.venv` bằng lượt chạy được phép truy cập mạng, smoke và các nhóm kiểm thử chạy thành công. Việc tách riêng file thu hồi trong M3 cũng giúp phân biệt rõ kiểm tra hiển thị bản ghi và kiểm tra tồn tại của file.

## 6. Tự đánh giá và sử dụng AI

| Phạm vi kiểm thử | Kết quả |
|---|---:|
| Autograder core M1–M5 | 8 đạt |
| Kiểm tra biên và FROZEN | 20 đạt |
| Autograder stretch S1 | 2 đạt |
| Kiểm tra tài liệu và phạm vi nội dung | 5 đạt |
| Checker FROZEN | 17/17 file bảo vệ khớp |

Đối chiếu với rubric, kết quả kiểm tra cục bộ đáp ứng các tiêu chí kỹ thuật tương ứng **100/100 điểm core + 5/5 điểm stretch**. Điểm chính thức do TA xác nhận. [Rubric](../../docs/RUBRIC.md)

Codex hỗ trợ triển khai code và chạy kiểm thử.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành Lab 19](../../docs/student_guide.md)
- [Checkpoint Lab 19](../../docs/CHECKPOINTS.md)
- [Engine mô phỏng được cấp](../../lab/src/lakehouse_engine.py)
- [Phạm vi mô phỏng và nguồn tham khảo](../../docs/references/README.md)
