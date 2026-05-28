# 🐍 Python File I/O — Tài Liệu Tra Cứu Toàn Diện

> **Mục tiêu:** Làm chủ đọc/ghi file trong Python — text, binary, CSV, JSON, YAML, Excel và hơn thế nữa.  
> **Nguyên tắc vàng:** Luôn dùng `with open(...)` để tự động đóng file.

---

## 📖 1. MỞ FILE — `open()`

### Bảng các mode

| Mode | Ý nghĩa | File chưa tồn tại | Con trỏ |
|------|---------|-------------------|---------|
| `'r'` | Đọc (mặc định) | ❌ Lỗi | Đầu file |
| `'w'` | Ghi (xóa trắng nếu có) | ✅ Tạo mới | Đầu file |
| `'a'` | Ghi nối vào cuối | ✅ Tạo mới | Cuối file |
| `'x'` | Tạo mới, lỗi nếu đã có | ❌ Lỗi nếu tồn tại | Đầu file |
| `'r+'` | Đọc + Ghi | ❌ Lỗi | Đầu file |
| `'w+'` | Đọc + Ghi (xóa trắng) | ✅ Tạo mới | Đầu file |
| `'a+'` | Đọc + Ghi nối cuối | ✅ Tạo mới | Cuối file |
| `'rb'` | Đọc nhị phân | ❌ Lỗi | Đầu file |
| `'wb'` | Ghi nhị phân | ✅ Tạo mới | Đầu file |

```python
# Cú pháp đầy đủ
open(file, mode='r', encoding=None, errors='strict', newline=None, buffering=-1)

# Ví dụ phổ biến
open("file.txt", "r", encoding="utf-8")
open("file.txt", "w", encoding="utf-8")
open("image.png", "rb")
open("data.bin", "wb")
```

### Encoding thường dùng

```python
"utf-8"       # Chuẩn quốc tế, dùng mặc định
"utf-8-sig"   # UTF-8 có BOM (tương thích Excel/Windows)
"latin-1"     # Western Europe
"cp1252"      # Windows Western
"cp1258"      # Windows tiếng Việt
"ascii"       # Chỉ ASCII thuần

# Phát hiện encoding tự động
# pip install chardet
import chardet
with open("unknown.txt", "rb") as f:
    result = chardet.detect(f.read())
    print(result)  # {'encoding': 'UTF-8', 'confidence': 0.99}
```

---

## 📄 2. ĐỌC FILE VĂN BẢN (Text)

```python
# ✅ Cách chuẩn: dùng with (tự đóng file)
with open("file.txt", "r", encoding="utf-8") as f:

    # Đọc toàn bộ → 1 string
    content = f.read()

    # Đọc từng dòng → list các string (có \n ở cuối)
    lines = f.readlines()

    # Đọc 1 dòng
    line = f.readline()

# ✅ Đọc từng dòng tiết kiệm RAM nhất (lazy)
with open("large_file.txt", encoding="utf-8") as f:
    for line in f:
        line = line.rstrip("\n")   # Xóa newline cuối dòng
        print(line)

# Đọc tất cả dòng, xóa newline, bỏ dòng trống
with open("file.txt", encoding="utf-8") as f:
    lines = [line.strip() for line in f if line.strip()]

# Đọc N ký tự
with open("file.txt", encoding="utf-8") as f:
    chunk = f.read(1024)    # Đọc 1024 ký tự đầu

# pathlib — cách ngắn gọn nhất
from pathlib import Path
content = Path("file.txt").read_text(encoding="utf-8")
lines   = Path("file.txt").read_text(encoding="utf-8").splitlines()
```

---

## ✏️ 3. GHI FILE VĂN BẢN (Text)

```python
# Ghi (xóa nội dung cũ)
with open("output.txt", "w", encoding="utf-8") as f:
    f.write("Dòng đầu tiên\n")
    f.write("Dòng thứ hai\n")

# Ghi nhiều dòng cùng lúc
lines = ["Dòng 1\n", "Dòng 2\n", "Dòng 3\n"]
with open("output.txt", "w", encoding="utf-8") as f:
    f.writelines(lines)   # Không tự thêm \n, phải tự thêm

# Ghi nối vào cuối file
with open("log.txt", "a", encoding="utf-8") as f:
    f.write("2024-01-01 10:00:00 - INFO - Server started\n")

# Dùng print() để ghi (tự thêm \n)
with open("output.txt", "w", encoding="utf-8") as f:
    print("Dòng 1", file=f)
    print("Dòng 2", file=f)
    print("Có", "nhiều", "tham số", sep=", ", file=f)

# pathlib — cách ngắn gọn nhất
from pathlib import Path
Path("output.txt").write_text("Nội dung\n", encoding="utf-8")

# Ghi nối với pathlib
with open(Path("log.txt"), "a", encoding="utf-8") as f:
    f.write("log entry\n")
```

---

## 🔢 4. FILE NHỊ PHÂN (Binary)

```python
# Đọc binary
with open("image.png", "rb") as f:
    data = f.read()           # bytes object
    header = f.read(8)        # Đọc 8 bytes đầu
    chunk = f.read(4096)      # Đọc theo chunk

# Ghi binary
with open("output.bin", "wb") as f:
    f.write(b"\x89PNG\r\n\x1a\n")   # bytes literal
    f.write(bytes([72, 101, 108]))   # từ list số nguyên

# Copy file binary (chunk by chunk — không bị tràn RAM)
def copy_binary(src, dst, chunk_size=65536):
    with open(src, "rb") as fin, open(dst, "wb") as fout:
        while chunk := fin.read(chunk_size):
            fout.write(chunk)

# Đọc binary → pathlib
from pathlib import Path
data = Path("image.png").read_bytes()
Path("copy.png").write_bytes(data)
```

---

## 📊 5. FILE CSV

```python
import csv

# ── ĐỌC CSV ──────────────────────────────────────────────────

# Đọc dạng list of list
with open("data.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.reader(f)
    header = next(reader)          # Đọc dòng tiêu đề
    for row in reader:             # row là list
        print(row[0], row[1])

# Đọc dạng dict (tiện hơn)
with open("data.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:             # row là dict
        print(row["name"], row["age"])

# Đọc toàn bộ vào list
with open("data.csv", "r", encoding="utf-8", newline="") as f:
    rows = list(csv.DictReader(f))

# ── GHI CSV ──────────────────────────────────────────────────

# Ghi dạng list of list
with open("output.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["name", "age", "city"])     # Tiêu đề
    writer.writerow(["Alice", 30, "Hanoi"])
    writer.writerows([                            # Nhiều dòng
        ["Bob", 25, "HCM"],
        ["Charlie", 35, "Da Nang"],
    ])

# Ghi dạng dict
with open("output.csv", "w", encoding="utf-8", newline="") as f:
    fieldnames = ["name", "age", "city"]
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader()
    writer.writerow({"name": "Alice", "age": 30, "city": "Hanoi"})
    writer.writerows([
        {"name": "Bob", "age": 25, "city": "HCM"},
    ])

# ── CSV VỚI PANDAS (dữ liệu lớn) ────────────────────────────

import pandas as pd
df = pd.read_csv("data.csv", encoding="utf-8")
df = pd.read_csv("data.csv", sep=";")              # Dấu phân cách khác
df = pd.read_csv("data.csv", usecols=["a", "b"])   # Chỉ lấy một số cột
df = pd.read_csv("data.csv", nrows=100)             # Chỉ đọc 100 dòng
df.to_csv("output.csv", index=False, encoding="utf-8")
```

---

## 🗂️ 6. FILE JSON

```python
import json

# ── ĐỌC JSON ─────────────────────────────────────────────────

# Đọc từ file
with open("data.json", "r", encoding="utf-8") as f:
    data = json.load(f)      # → dict hoặc list

# Đọc từ string
text = '{"name": "Alice", "age": 30}'
data = json.loads(text)

# ── GHI JSON ─────────────────────────────────────────────────

data = {"name": "Alice", "age": 30, "scores": [95, 88, 72]}

# Ghi ra file
with open("output.json", "w", encoding="utf-8") as f:
    json.dump(data, f, ensure_ascii=False, indent=2)
    # ensure_ascii=False → giữ nguyên tiếng Việt
    # indent=2           → format đẹp, dễ đọc

# Ghi ra string
text = json.dumps(data, ensure_ascii=False, indent=2)

# ── XỬ LÝ NÂNG CAO ──────────────────────────────────────────

# Xử lý kiểu dữ liệu đặc biệt (datetime, Decimal, ...)
import datetime
from decimal import Decimal

class CustomEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, datetime.datetime):
            return obj.isoformat()
        if isinstance(obj, Decimal):
            return float(obj)
        return super().default(obj)

with open("output.json", "w") as f:
    json.dump({"time": datetime.datetime.now()}, f, cls=CustomEncoder)

# Đọc JSON Lines (mỗi dòng 1 JSON object — log, streaming data)
with open("events.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        event = json.loads(line.strip())
        print(event)

# Ghi JSON Lines
with open("events.jsonl", "a", encoding="utf-8") as f:
    f.write(json.dumps({"event": "click", "ts": 1716900000}) + "\n")
```

---

## ⚙️ 7. FILE YAML

```python
# pip install pyyaml
import yaml

# ── ĐỌC YAML ─────────────────────────────────────────────────

with open("config.yaml", "r", encoding="utf-8") as f:
    config = yaml.safe_load(f)      # ✅ safe_load: an toàn hơn load()

# Đọc nhiều document trong 1 file (dùng ---)
with open("multi.yaml", "r", encoding="utf-8") as f:
    docs = list(yaml.safe_load_all(f))

# ── GHI YAML ─────────────────────────────────────────────────

config = {
    "database": {"host": "localhost", "port": 5432},
    "debug": True,
    "allowed_hosts": ["localhost", "127.0.0.1"],
}

with open("config.yaml", "w", encoding="utf-8") as f:
    yaml.dump(config, f, default_flow_style=False, allow_unicode=True, indent=2)
    # default_flow_style=False → format block (dễ đọc)
    # allow_unicode=True       → giữ tiếng Việt
```

---

## 📋 8. FILE INI / CONFIG

```python
import configparser

config = configparser.ConfigParser()

# ── ĐỌC ──────────────────────────────────────────────────────

config.read("settings.ini", encoding="utf-8")

# settings.ini có dạng:
# [database]
# host = localhost
# port = 5432
# [app]
# debug = true

config["database"]["host"]                        # → 'localhost'
config.get("database", "host")                    # → 'localhost'
config.get("database", "timeout", fallback="30")  # → '30' (mặc định)
config.getint("database", "port")                 # → 5432 (parse int)
config.getboolean("app", "debug")                 # → True (parse bool)

# ── GHI ──────────────────────────────────────────────────────

config["database"] = {"host": "localhost", "port": "5432"}
config["app"] = {"debug": "false", "version": "1.0"}

with open("settings.ini", "w", encoding="utf-8") as f:
    config.write(f)
```

---

## 🧊 9. FILE PICKLE (Python Object)

```python
import pickle

# Lưu object Python bất kỳ
data = {"model": [1, 2, 3], "params": {"lr": 0.01}}
with open("model.pkl", "wb") as f:
    pickle.dump(data, f)

# Load object
with open("model.pkl", "rb") as f:
    data = pickle.load(f)

# ⚠️ Cảnh báo: CHỈ load pickle từ nguồn tin cậy!
# Pickle có thể thực thi code tùy ý khi load.

# Thay thế an toàn hơn cho dữ liệu đơn giản: json hoặc joblib
# pip install joblib (tốt cho numpy arrays, sklearn models)
import joblib
joblib.dump(data, "model.joblib")
data = joblib.load("model.joblib")
```

---

## 📦 10. FILE NÉN (ZIP, TAR)

```python
import zipfile
import tarfile

# ── ZIP ───────────────────────────────────────────────────────

# Tạo ZIP
with zipfile.ZipFile("archive.zip", "w", compression=zipfile.ZIP_DEFLATED) as zf:
    zf.write("file1.txt")                        # Thêm file
    zf.write("file2.txt", arcname="renamed.txt") # Thêm với tên khác
    zf.writestr("readme.txt", "Nội dung string") # Thêm từ string

# Đọc ZIP
with zipfile.ZipFile("archive.zip", "r") as zf:
    zf.namelist()               # Danh sách file trong ZIP
    zf.extractall("output_dir") # Giải nén tất cả
    zf.extract("file1.txt", "output_dir")        # Giải nén 1 file
    content = zf.read("file1.txt")               # Đọc không giải nén

# Kiểm tra ZIP hợp lệ
zipfile.is_zipfile("archive.zip")  # → True/False

# ── TAR / TAR.GZ ─────────────────────────────────────────────

# Tạo tar.gz
with tarfile.open("archive.tar.gz", "w:gz") as tf:
    tf.add("folder/", arcname="folder")

# Giải nén tar.gz
with tarfile.open("archive.tar.gz", "r:gz") as tf:
    tf.extractall("output_dir")

# Dùng shutil cho đơn giản
import shutil
shutil.make_archive("archive", "zip", "folder/")    # → archive.zip
shutil.make_archive("archive", "gztar", "folder/")  # → archive.tar.gz
shutil.unpack_archive("archive.zip", "output_dir")
```

---

## 🗺️ 11. CON TRỎ FILE (Seek & Tell)

```python
with open("file.txt", "r+", encoding="utf-8") as f:
    f.tell()                # Vị trí con trỏ hiện tại (bytes)
    f.seek(0)               # Về đầu file
    f.seek(0, 2)            # Về cuối file  (whence=2)
    f.seek(10)              # Đến byte thứ 10
    f.seek(-5, 2)           # 5 bytes trước cuối file

    # Đọc → ghi → về đầu → đọc lại
    content = f.read()
    f.seek(0)
    f.write("New content")
    f.truncate()            # Cắt file tại vị trí con trỏ hiện tại
```

---

## 💡 12. MẸO THỰC TẾ

### Mẹo 1: Ghi file an toàn (atomic write)

```python
import os
import tempfile

def safe_write(filepath, content, encoding="utf-8"):
    """Ghi vào file tạm trước, đổi tên sau → tránh mất dữ liệu nếu crash"""
    dir_ = os.path.dirname(os.path.abspath(filepath))
    with tempfile.NamedTemporaryFile("w", dir=dir_, delete=False,
                                     encoding=encoding, suffix=".tmp") as f:
        f.write(content)
        tmp_path = f.name
    os.replace(tmp_path, filepath)  # Atomic trên cùng filesystem
```

### Mẹo 2: Đọc file lớn theo chunk

```python
def read_in_chunks(filepath, chunk_size=65536):
    """Đọc file lớn không bị tràn RAM"""
    with open(filepath, "rb") as f:
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            yield chunk

for chunk in read_in_chunks("huge_file.bin"):
    process(chunk)
```

### Mẹo 3: Đọc file CSV lớn với pandas

```python
import pandas as pd

# Đọc theo từng chunk thay vì load toàn bộ
for chunk in pd.read_csv("huge.csv", chunksize=10000):
    process(chunk)  # chunk là DataFrame 10000 dòng
```

### Mẹo 4: Xử lý lỗi đọc file

```python
try:
    with open("file.txt", "r", encoding="utf-8") as f:
        content = f.read()
except FileNotFoundError:
    print("File không tồn tại")
except PermissionError:
    print("Không có quyền đọc file")
except UnicodeDecodeError as e:
    print(f"Lỗi encoding: {e}")
    # Thử lại với encoding khác hoặc errors='replace'
    with open("file.txt", "r", encoding="utf-8", errors="replace") as f:
        content = f.read()

# errors options:
# 'strict'   → raise UnicodeDecodeError (mặc định)
# 'ignore'   → bỏ qua ký tự lỗi
# 'replace'  → thay bằng '?'
# 'backslashreplace' → thay bằng \xNN
```

### Mẹo 5: Lock file khi ghi đồng thời

```python
# pip install filelock
from filelock import FileLock

lock = FileLock("data.json.lock")

with lock:
    with open("data.json", "r") as f:
        data = json.load(f)
    data["count"] += 1
    with open("data.json", "w") as f:
        json.dump(data, f)
```

### Mẹo 6: StringIO / BytesIO — file trong RAM

```python
import io

# StringIO: giả lập file text trong RAM
buf = io.StringIO()
buf.write("Hello\nWorld\n")
buf.seek(0)
print(buf.read())   # → 'Hello\nWorld\n'

# Hữu ích khi dùng với csv, json, pandas mà không cần file thực
buf = io.StringIO("name,age\nAlice,30\nBob,25\n")
import csv
rows = list(csv.DictReader(buf))

# BytesIO: giả lập file binary trong RAM
buf = io.BytesIO()
import zipfile
with zipfile.ZipFile(buf, "w") as zf:
    zf.writestr("hello.txt", "Hello!")
buf.seek(0)
zip_bytes = buf.read()  # Upload ZIP mà không cần ghi ra disk
```

---

## ⚠️ 13. NHỮNG THỨ QUAN TRỌNG CẦN NHỚ

### Bảng so sánh cách đọc/ghi

| Tác vụ | Cách | Ghi chú |
|--------|------|---------|
| Text file đơn giản | `open()` + `with` | Luôn dùng `with` |
| Text file nhanh gọn | `Path.read_text()` | Python 3.4+ |
| CSV nhỏ | `csv.DictReader/Writer` | Built-in, chuẩn |
| CSV lớn / phân tích | `pandas.read_csv()` | Nhanh, mạnh |
| JSON | `json.load/dump()` | Built-in |
| YAML | `yaml.safe_load()` | `pyyaml` |
| Config đơn giản | `configparser` | Built-in |
| Object Python | `pickle` / `joblib` | Cẩn thận bảo mật |
| ZIP | `zipfile` | Built-in |
| File tạm | `tempfile` | Built-in |

### Những lỗi hay gặp

```python
# ❌ Lỗi 1: Không đóng file
f = open("file.txt")
content = f.read()
# Quên f.close() → rò rỉ tài nguyên
# ✅ Luôn dùng with:
with open("file.txt") as f:
    content = f.read()

# ❌ Lỗi 2: Không chỉ định encoding
open("file.txt", "r").read()  # Dùng encoding hệ thống → khác nhau giữa máy
# ✅ Luôn chỉ định encoding:
open("file.txt", "r", encoding="utf-8").read()

# ❌ Lỗi 3: Quên newline="" khi đọc/ghi CSV trên Windows
csv.reader(open("data.csv"))  # Có thể sinh dòng trống thừa
# ✅ Đúng:
open("data.csv", newline="", encoding="utf-8")

# ❌ Lỗi 4: Dùng 'w' thay vì 'a' khi muốn ghi nối
open("log.txt", "w")  # Xóa sạch nội dung cũ!
# ✅ Đúng nếu muốn nối:
open("log.txt", "a")

# ❌ Lỗi 5: json.load() thay vì json.loads() (và ngược lại)
json.load('{"a": 1}')         # Lỗi! load() nhận file object
json.loads('{"a": 1}')        # ✅ loads() nhận string
with open("f.json") as f:
    json.load(f)              # ✅ load() nhận file object

# ❌ Lỗi 6: Pickle từ nguồn không tin cậy
data = pickle.load(untrusted_file)  # CỰC KỲ NGUY HIỂM — có thể RCE
# ✅ Dùng json cho dữ liệu cần chia sẻ
```

---

## 🔥 14. SNIPPETS HAY DÙNG NHẤT

```python
# 📌 Đọc file text an toàn
def read_text(path, encoding="utf-8", default=None):
    try:
        return Path(path).read_text(encoding=encoding)
    except (FileNotFoundError, PermissionError):
        return default

# 📌 Ghi JSON đẹp
def write_json(path, data):
    with open(path, "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)

def read_json(path):
    with open(path, "r", encoding="utf-8") as f:
        return json.load(f)

# 📌 Append log line
def log(path, message):
    import datetime
    ts = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    with open(path, "a", encoding="utf-8") as f:
        f.write(f"[{ts}] {message}\n")

# 📌 Đếm dòng file lớn (không load vào RAM)
def count_lines(path):
    with open(path, "rb") as f:
        return sum(1 for _ in f)

# 📌 Tìm & thay thế trong file
def replace_in_file(path, old, new, encoding="utf-8"):
    content = Path(path).read_text(encoding=encoding)
    Path(path).write_text(content.replace(old, new), encoding=encoding)

# 📌 Đọc CSV → list of dict
def read_csv(path):
    with open(path, "r", encoding="utf-8", newline="") as f:
        return list(csv.DictReader(f))

# 📌 Ghi list of dict → CSV
def write_csv(path, rows, fieldnames=None):
    if not rows:
        return
    fieldnames = fieldnames or list(rows[0].keys())
    with open(path, "w", encoding="utf-8", newline="") as f:
        w = csv.DictWriter(f, fieldnames=fieldnames)
        w.writeheader()
        w.writerows(rows)

# 📌 Merge nhiều CSV vào 1
def merge_csv(input_paths, output_path):
    import pandas as pd
    dfs = [pd.read_csv(p) for p in input_paths]
    pd.concat(dfs, ignore_index=True).to_csv(output_path, index=False)

# 📌 Đọc file .env thủ công (không cần thư viện)
def load_dotenv(path=".env"):
    with open(path, encoding="utf-8") as f:
        for line in f:
            line = line.strip()
            if line and not line.startswith("#") and "=" in line:
                key, _, val = line.partition("=")
                os.environ.setdefault(key.strip(), val.strip())
```

---

*Tài liệu biên soạn cho Python 3.8+. Với các tác vụ phức tạp (Excel, Parquet, database), xem thêm `openpyxl`, `pyarrow`, `sqlite3`.*