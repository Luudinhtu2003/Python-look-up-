# 🐍 Python `os` Module — Tài Liệu Tra Cứu Toàn Diện

> **Mục tiêu:** Làm chủ module `os` để thao tác hệ điều hành trực tiếp từ Python.  
> **Import:** `import os` | `import os.path` | `from pathlib import Path` (hiện đại hơn)

---

## 📁 1. ĐƯỜNG DẪN (Path)

### 1.1 Xây dựng & Tách đường dẫn

```python
import os

# ✅ Nối đường dẫn đúng cách (tự động dùng / hay \ tùy OS)
os.path.join("home", "user", "docs", "file.txt")
# → 'home/user/docs/file.txt'  (Linux/Mac)
# → 'home\user\docs\file.txt' (Windows)

# Tách thư mục và tên file
os.path.split("/home/user/docs/file.txt")
# → ('/home/user/docs', 'file.txt')

# Tách phần mở rộng
os.path.splitext("report.pdf")
# → ('report', '.pdf')

# Lấy tên file (basename)
os.path.basename("/home/user/docs/file.txt")   # → 'file.txt'

# Lấy thư mục cha (dirname)
os.path.dirname("/home/user/docs/file.txt")    # → '/home/user/docs'

# Đường dẫn tuyệt đối
os.path.abspath("../config.yaml")             # → '/home/user/config.yaml'

# Chuẩn hóa đường dẫn (xóa //, ./, ../)
os.path.normpath("/home//user/../user/./docs") # → '/home/user/docs'
```

### 1.2 Kiểm tra đường dẫn

```python
os.path.exists("/home/user/docs")    # Tồn tại không?        → True/False
os.path.isfile("/home/user/a.txt")   # Có phải file không?   → True/False
os.path.isdir("/home/user/docs")     # Có phải thư mục không?→ True/False
os.path.isabs("/home/user")          # Đường dẫn tuyệt đối?  → True/False
os.path.islink("/usr/bin/python")    # Có phải symlink không?→ True/False

# Kích thước file (bytes)
os.path.getsize("data.csv")          # → 204800

# Thời gian chỉnh sửa cuối (timestamp)
os.path.getmtime("data.csv")         # → 1716900000.0
# Chuyển sang datetime:
import datetime
datetime.datetime.fromtimestamp(os.path.getmtime("data.csv"))
```

### 1.3 Đường dẫn đặc biệt

```python
os.getcwd()              # Thư mục làm việc hiện tại
os.path.expanduser("~")  # Thư mục home: '/home/username'
os.path.expanduser("~/Downloads")  # '/home/username/Downloads'

# Separator
os.sep        # '/' trên Linux/Mac, '\' trên Windows
os.pathsep    # ':' trên Linux, ';' trên Windows (dùng trong PATH)
os.linesep    # '\n' trên Linux, '\r\n' trên Windows
os.curdir     # '.'
os.pardir     # '..'
```

---

## 📂 2. THƯ MỤC (Directory)

### 2.1 Tạo & Xóa thư mục

```python
# Tạo 1 thư mục
os.mkdir("new_folder")

# Tạo nhiều cấp thư mục cùng lúc (an toàn hơn)
os.makedirs("a/b/c/d", exist_ok=True)  # exist_ok=True → không báo lỗi nếu đã tồn tại

# Xóa thư mục rỗng
os.rmdir("empty_folder")

# Xóa nhiều cấp thư mục rỗng
os.removedirs("a/b/c/d")  # xóa từ sâu nhất lên nếu rỗng

# Xóa thư mục CÓ nội dung (dùng shutil)
import shutil
shutil.rmtree("folder_with_files")
```

### 2.2 Di chuyển & Đổi tên

```python
os.rename("old_name.txt", "new_name.txt")   # Đổi tên / di chuyển
os.replace("src.txt", "dst.txt")            # Giống rename nhưng ghi đè nếu dst tồn tại

# Di chuyển linh hoạt hơn (khuyên dùng)
import shutil
shutil.move("file.txt", "backup/file.txt")
shutil.move("folder/", "new_location/folder")
```

### 2.3 Liệt kê & Duyệt thư mục

```python
# Liệt kê nhanh (không có đủ thông tin)
os.listdir(".")           # → ['file1.txt', 'folder1', 'file2.py', ...]

# ✅ Liệt kê đầy đủ thông tin (khuyên dùng)
with os.scandir(".") as entries:
    for entry in entries:
        print(entry.name, entry.is_file(), entry.is_dir(), entry.stat().st_size)

# Duyệt đệ quy toàn bộ cây thư mục
for dirpath, dirnames, filenames in os.walk("/home/user/project"):
    print(f"📂 {dirpath}")
    for f in filenames:
        print(f"   📄 {f}")
    # Loại bỏ thư mục ẩn khỏi duyệt
    dirnames[:] = [d for d in dirnames if not d.startswith('.')]
```

### 2.4 Thay đổi thư mục làm việc

```python
os.getcwd()           # Lấy thư mục hiện tại
os.chdir("/tmp")      # Đổi thư mục làm việc

# ✅ Pattern an toàn: luôn quay lại thư mục cũ
original = os.getcwd()
try:
    os.chdir("/some/other/dir")
    # ... làm việc ...
finally:
    os.chdir(original)
```

---

## 📄 3. TỆP TIN (File)

### 3.1 Tạo, xóa, sao chép

```python
# Tạo file rỗng (nếu chưa tồn tại)
open("newfile.txt", "w").close()

# Xóa file
os.remove("unwanted.txt")
# hoặc:
os.unlink("unwanted.txt")

# Xóa an toàn (kiểm tra trước)
if os.path.isfile("file.txt"):
    os.remove("file.txt")

# Sao chép file (dùng shutil)
import shutil
shutil.copy("src.txt", "dst.txt")         # Copy file, không copy metadata
shutil.copy2("src.txt", "dst.txt")        # Copy file + metadata (timestamp, ...)
shutil.copyfile("src.txt", "dst.txt")     # Copy nội dung thuần
```

### 3.2 Thông tin file

```python
stat = os.stat("data.csv")
stat.st_size    # Kích thước (bytes)
stat.st_mtime   # Thời gian chỉnh sửa cuối
stat.st_ctime   # Thời gian tạo (Windows) / thay đổi inode (Linux)
stat.st_atime   # Thời gian truy cập cuối
stat.st_mode    # Quyền hạn (octal)
stat.st_uid     # User ID chủ sở hữu
stat.st_gid     # Group ID
```

### 3.3 Quyền hạn (Permissions)

```python
import stat

# Đặt quyền hạn (chmod)
os.chmod("script.sh", 0o755)    # rwxr-xr-x
os.chmod("secret.key", 0o600)   # rw-------

# Kiểm tra quyền
os.access("file.txt", os.R_OK)  # Có quyền đọc?
os.access("file.txt", os.W_OK)  # Có quyền ghi?
os.access("file.txt", os.X_OK)  # Có quyền thực thi?
os.access("file.txt", os.F_OK)  # Tồn tại không?

# Đọc quyền dạng chuỗi
mode = os.stat("script.sh").st_mode
print(stat.filemode(mode))  # → '-rwxr-xr-x'
```

### 3.4 Symlink

```python
os.symlink("target.txt", "link.txt")    # Tạo symbolic link
os.readlink("link.txt")                 # Đọc nơi link trỏ tới
os.path.realpath("link.txt")            # Đường dẫn thực (resolve toàn bộ symlink)
```

---

## 🌍 4. BIẾN MÔI TRƯỜNG (Environment Variables)

### 4.1 Đọc biến môi trường

```python
# Lấy giá trị (raise KeyError nếu không tồn tại)
os.environ["HOME"]
os.environ["PATH"]

# ✅ An toàn hơn: dùng .get() với giá trị mặc định
os.environ.get("DATABASE_URL")              # → None nếu không tồn tại
os.environ.get("PORT", "8080")              # → '8080' nếu không tồn tại
os.environ.get("DEBUG", "false").lower() == "true"  # Parse boolean

# Liệt kê tất cả biến môi trường
for key, value in os.environ.items():
    print(f"{key}={value}")
```

### 4.2 Đặt & Xóa biến môi trường

```python
# Đặt biến (chỉ có hiệu lực trong process Python hiện tại)
os.environ["MY_VAR"] = "hello"
os.environ["DEBUG"] = "1"

# Xóa biến
del os.environ["MY_VAR"]
os.environ.pop("MY_VAR", None)  # An toàn, không lỗi nếu không tồn tại

# Kiểm tra biến có tồn tại không
"DATABASE_URL" in os.environ   # → True/False
```

### 4.3 Pattern thực tế với `.env`

```python
# Dùng python-dotenv để load file .env
# pip install python-dotenv
from dotenv import load_dotenv
load_dotenv()  # Load từ file .env trong thư mục hiện tại

db_url = os.environ.get("DATABASE_URL", "sqlite:///default.db")
secret = os.environ.get("SECRET_KEY")
if not secret:
    raise ValueError("SECRET_KEY chưa được đặt!")
```

---

## ⚙️ 5. TIẾN TRÌNH (Process)

### 5.1 Thông tin tiến trình

```python
os.getpid()     # PID của tiến trình hiện tại
os.getppid()    # PID của tiến trình cha
os.getuid()     # User ID (Linux/Mac)
os.getgid()     # Group ID (Linux/Mac)
os.getlogin()   # Tên user đang đăng nhập
```

### 5.2 Chạy lệnh hệ thống

```python
# ❌ Cũ, không lấy được output
os.system("ls -la")
os.system("mkdir backup && cp *.py backup/")

# ✅ Hiện đại: subprocess (luôn dùng cái này)
import subprocess

# Chạy và lấy output
result = subprocess.run(["ls", "-la"], capture_output=True, text=True)
print(result.stdout)
print(result.stderr)
print(result.returncode)   # 0 = thành công

# Chạy shell command
result = subprocess.run("echo $HOME", shell=True, capture_output=True, text=True)

# Raise exception nếu lệnh thất bại
result = subprocess.run(["git", "pull"], check=True, capture_output=True, text=True)
```

### 5.3 Thông tin hệ thống

```python
os.name         # 'posix' (Linux/Mac) hoặc 'nt' (Windows)
os.cpu_count()  # Số CPU/core

import platform
platform.system()    # 'Linux', 'Darwin', 'Windows'
platform.release()   # '5.15.0-...', '14.0', '10'
platform.machine()   # 'x86_64', 'arm64', ...
platform.python_version()  # '3.11.4'

import sys
sys.platform        # 'linux', 'darwin', 'win32'
sys.version         # Phiên bản Python đầy đủ
sys.argv            # Danh sách tham số dòng lệnh
sys.executable      # Đường dẫn tới Python đang chạy
sys.path            # Danh sách thư mục Python tìm module
```

### 5.4 Exit & Signals

```python
import sys
sys.exit(0)      # Thoát thành công
sys.exit(1)      # Thoát lỗi

os._exit(0)      # Thoát ngay lập tức (không chạy finally, atexit)

# Đăng ký hàm chạy khi thoát
import atexit
@atexit.register
def cleanup():
    print("Đang dọn dẹp...")
```

---

## 💡 6. MẸO THỰC TẾ

### Mẹo 1: Dùng `pathlib` thay vì `os.path` (Python 3.4+)

```python
from pathlib import Path

p = Path("/home/user/project")
p.exists()          # Tồn tại không?
p.is_file()         # Là file?
p.is_dir()          # Là thư mục?
p.name              # 'project'
p.stem              # 'project' (không có extension)
p.suffix            # '.py' (extension)
p.parent            # Path('/home/user')
p / "src" / "main.py"  # Nối đường dẫn bằng /

# Đọc/ghi file cực ngắn
Path("output.txt").write_text("Hello!")
content = Path("input.txt").read_text(encoding="utf-8")

# Tìm file theo pattern
list(Path(".").glob("*.py"))            # File .py trong thư mục hiện tại
list(Path(".").rglob("*.py"))           # Đệ quy tất cả cấp
list(Path(".").glob("**/*.json"))       # Tương đương rglob
```

### Mẹo 2: Xử lý đường dẫn đa nền tảng

```python
# ✅ Luôn dùng os.path.join() hoặc pathlib / thay vì ghép string
# ❌ Sai: "/home/user" + "/" + "docs"
# ✅ Đúng:
os.path.join("/home/user", "docs", "file.txt")
Path("/home/user") / "docs" / "file.txt"
```

### Mẹo 3: Tìm kiếm file hiệu quả

```python
import fnmatch

# Tìm file Python trong một thư mục
py_files = [f for f in os.listdir(".") if fnmatch.fnmatch(f, "*.py")]

# Tìm đệ quy
matches = []
for root, dirs, files in os.walk("."):
    dirs[:] = [d for d in dirs if d not in {'.git', '__pycache__', 'node_modules'}]
    for f in fnmatch.filter(files, "*.log"):
        matches.append(os.path.join(root, f))
```

### Mẹo 4: Thư mục tạm (Temporary)

```python
import tempfile

# Tạo file tạm (tự xóa khi đóng)
with tempfile.NamedTemporaryFile(mode='w', suffix='.csv', delete=True) as f:
    f.write("col1,col2\n1,2\n")
    print(f.name)  # Đường dẫn thực

# Tạo thư mục tạm (tự xóa)
with tempfile.TemporaryDirectory() as tmpdir:
    temp_path = os.path.join(tmpdir, "output.txt")
    # ... làm việc với tmpdir ...
# tmpdir đã bị xóa tại đây
```

### Mẹo 5: Context Manager thay đổi thư mục

```python
import contextlib

@contextlib.contextmanager
def cd(path):
    old = os.getcwd()
    os.chdir(path)
    try:
        yield
    finally:
        os.chdir(old)

# Sử dụng:
with cd("/tmp"):
    print(os.getcwd())  # /tmp
# Tự động quay lại thư mục cũ
```

### Mẹo 6: Xử lý lỗi OS chuẩn

```python
# Bắt lỗi cụ thể thay vì Exception chung
try:
    os.remove("file.txt")
except FileNotFoundError:
    print("File không tồn tại")
except PermissionError:
    print("Không có quyền xóa file")
except OSError as e:
    print(f"Lỗi OS: {e.errno} - {e.strerror}")

# Xóa an toàn không cần try/except
import contextlib
with contextlib.suppress(FileNotFoundError):
    os.remove("maybe_exists.txt")
```

---

## ⚠️ 7. NHỮNG THỨ QUAN TRỌNG CẦN NHỚ

### Bảng so sánh `os` vs `pathlib` vs `shutil`

| Tác vụ | `os` | `pathlib` | `shutil` |
|--------|------|-----------|----------|
| Nối đường dẫn | `os.path.join()` | `Path() / "sub"` | — |
| Kiểm tra tồn tại | `os.path.exists()` | `p.exists()` | — |
| Tạo thư mục | `os.makedirs()` | `p.mkdir(parents=True)` | — |
| Xóa thư mục rỗng | `os.rmdir()` | `p.rmdir()` | — |
| Xóa thư mục có nội dung | ❌ | ❌ | `shutil.rmtree()` |
| Copy file | ❌ | ❌ | `shutil.copy2()` |
| Di chuyển | `os.rename()` | `p.rename()` | `shutil.move()` |
| Đọc file | — | `p.read_text()` | — |

### Thứ tự ưu tiên khi chọn tool

```
1. pathlib.Path   → Thao tác đường dẫn, đọc/ghi file đơn giản
2. shutil         → Copy, move, xóa thư mục có nội dung, nén/giải nén
3. os             → Biến môi trường, chmod, stat, os.walk
4. subprocess     → Chạy lệnh shell (thay os.system)
5. tempfile       → File/thư mục tạm
```

### Những lỗi hay gặp

```python
# ❌ Lỗi 1: Quên exist_ok → FileExistsError
os.makedirs("dir")           # Lỗi nếu 'dir' đã tồn tại
os.makedirs("dir", exist_ok=True)  # ✅ An toàn

# ❌ Lỗi 2: Dùng \ trong string trực tiếp trên Windows
path = "C:\new\folder"       # \n, \f là ký tự đặc biệt!
path = r"C:\new\folder"      # ✅ Raw string
path = "C:\\new\\folder"     # ✅ Escape
path = os.path.join("C:\\", "new", "folder")  # ✅ Tốt nhất

# ❌ Lỗi 3: os.rename() không hoạt động cross-device
os.rename("/tmp/file", "/home/file")   # Có thể lỗi nếu khác partition
shutil.move("/tmp/file", "/home/file") # ✅ Luôn hoạt động

# ❌ Lỗi 4: os.system() không raise exception khi lỗi
os.system("rm important_file")         # Thất bại mà không biết
subprocess.run(["rm", "important_file"], check=True)  # ✅ Raise nếu lỗi

# ❌ Lỗi 5: Quên encode khi đọc file trên Windows
open("file.txt").read()                 # Có thể lỗi encoding
open("file.txt", encoding="utf-8").read()  # ✅
```

---

## 🔥 8. SNIPPETS HAY DÙNG NHẤT

```python
# 📌 Lấy thư mục chứa script đang chạy
script_dir = os.path.dirname(os.path.abspath(__file__))
config_path = os.path.join(script_dir, "config.yaml")

# 📌 Tạo thư mục output nếu chưa có
output_dir = os.path.join(os.getcwd(), "output")
os.makedirs(output_dir, exist_ok=True)

# 📌 Liệt kê file theo extension
def find_files(directory, ext):
    return [
        os.path.join(root, f)
        for root, _, files in os.walk(directory)
        for f in files if f.endswith(ext)
    ]
csv_files = find_files("data/", ".csv")

# 📌 Đọc biến môi trường bắt buộc
def require_env(key: str) -> str:
    val = os.environ.get(key)
    if not val:
        raise EnvironmentError(f"Biến môi trường '{key}' chưa được đặt!")
    return val

# 📌 Xóa file/thư mục an toàn
def safe_remove(path):
    if os.path.isfile(path) or os.path.islink(path):
        os.remove(path)
    elif os.path.isdir(path):
        shutil.rmtree(path)

# 📌 Lấy kích thước thư mục
def get_dir_size(path):
    total = 0
    for dirpath, _, filenames in os.walk(path):
        for f in filenames:
            fp = os.path.join(dirpath, f)
            if not os.path.islink(fp):
                total += os.path.getsize(fp)
    return total  # bytes

# 📌 Kiểm tra OS
import sys
IS_WINDOWS = sys.platform == "win32"
IS_MAC     = sys.platform == "darwin"
IS_LINUX   = sys.platform.startswith("linux")

# 📌 Chạy lệnh và lấy output gọn
def run(cmd: list[str]) -> str:
    return subprocess.run(cmd, capture_output=True, text=True, check=True).stdout.strip()

git_branch = run(["git", "branch", "--show-current"])
```

---

*Tài liệu biên soạn cho Python 3.8+. Khuyến khích ưu tiên `pathlib` và `subprocess` cho code mới.*