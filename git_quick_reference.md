# 🌿 Git — Tài liệu tra cứu nhanh

> Cập nhật: 2025 · Git 2.x · Dành cho cả người mới và developer có kinh nghiệm

---

## Mục lục
- [Cấu hình ban đầu](#cấu-hình-ban-đầu)
- [Khởi tạo & Clone](#khởi-tạo--clone)
- [Trạng thái & Lịch sử](#trạng-thái--lịch-sử)
- [Staging & Commit](#staging--commit)
- [Branch](#branch)
- [Merge & Rebase](#merge--rebase)
- [Remote](#remote)
- [Hoàn tác](#hoàn-tác)
- [Stash](#stash)
- [Tag](#tag)
- [Mẹo & Thực hành tốt](#mẹo--thực-hành-tốt)
- [Cheat sheet nhanh](#cheat-sheet-nhanh)

---

## Cấu hình ban đầu

```bash
# Thiết lập danh tính — bắt buộc trước khi commit
git config --global user.name  "Nguyen Van A"
git config --global user.email "a@example.com"

# Editor mặc định
git config --global core.editor "code --wait"   # VS Code
git config --global core.editor "vim"           # Vim

# Xem toàn bộ cấu hình
git config --list

# Cấu hình chỉ cho repo hiện tại (bỏ --global)
git config user.email "work@company.com"
```

---

## Khởi tạo & Clone

```bash
# Tạo repo mới từ thư mục hiện tại
git init

# Tạo repo mới trong thư mục con
git init ten-du-an

# Clone repo từ remote
git clone https://github.com/user/repo.git

# Clone vào thư mục cụ thể
git clone https://github.com/user/repo.git ten-thu-muc

# Clone chỉ 1 branch nhất định
git clone --branch main --single-branch https://github.com/user/repo.git
```

---

## Trạng thái & Lịch sử

```bash
# Xem trạng thái working tree
git status
git status -s          # Dạng ngắn gọn

# Xem lịch sử commit
git log
git log --oneline      # Mỗi commit 1 dòng
git log --oneline --graph --all   # Đồ thị branch

# Xem thay đổi chưa stage
git diff

# Xem thay đổi đã stage (sắp commit)
git diff --staged

# Xem thay đổi của một file cụ thể
git diff ten-file.py

# Xem nội dung một commit cụ thể
git show abc1234
```

---

## Staging & Commit

```bash
# Thêm file vào staging area
git add ten-file.py
git add .              # Tất cả thay đổi trong thư mục hiện tại
git add -p             # Chọn từng đoạn thay đổi (interactive)

# Bỏ file khỏi staging (giữ nguyên thay đổi)
git restore --staged ten-file.py

# Commit
git commit -m "feat: thêm tính năng đăng nhập"

# Thêm vào commit cuối (chưa push)
git commit --amend -m "feat: thêm tính năng đăng nhập (sửa message)"
git commit --amend --no-edit   # Giữ nguyên message, chỉ thêm thay đổi

# Xóa file khỏi repo và ổ đĩa
git rm ten-file.py

# Xóa file khỏi repo nhưng GIỮ trên ổ đĩa (thêm vào .gitignore)
git rm --cached ten-file.py
```

### Quy ước Conventional Commits

```
feat:     Tính năng mới
fix:      Sửa bug
docs:     Cập nhật tài liệu
style:    Format code (không đổi logic)
refactor: Tái cấu trúc code
test:     Thêm / sửa test
chore:    Cập nhật build, dependencies...

# Ví dụ
git commit -m "feat: thêm API đăng ký người dùng"
git commit -m "fix: sửa lỗi validate email trống"
git commit -m "docs: cập nhật README hướng dẫn cài đặt"
```

---

## Branch

```bash
# Liệt kê branch
git branch             # Branch local
git branch -r          # Branch remote
git branch -a          # Tất cả

# Tạo branch mới
git branch ten-branch

# Chuyển sang branch
git switch ten-branch
git checkout ten-branch   # Cách cũ (vẫn hoạt động)

# Tạo và chuyển ngay
git switch -c ten-branch
git checkout -b ten-branch   # Cách cũ

# Đổi tên branch hiện tại
git branch -m ten-moi

# Xóa branch (đã merge)
git branch -d ten-branch

# Xóa branch (chưa merge — cẩn thận!)
git branch -D ten-branch

# Xóa branch remote
git push origin --delete ten-branch
```

---

## Merge & Rebase

```bash
# Merge branch khác vào branch hiện tại
git merge ten-branch

# Merge không tạo merge commit (fast-forward only)
git merge --ff-only ten-branch

# Merge luôn tạo merge commit
git merge --no-ff ten-branch -m "merge: tích hợp feature/login"

# Rebase branch hiện tại lên main
git rebase main

# Rebase tương tác — chỉnh sửa lịch sử commit
git rebase -i HEAD~3   # Chỉnh 3 commit gần nhất

# Khi gặp conflict
# 1. Sửa file conflict
# 2. git add <file-da-sua>
# 3. git merge --continue  hoặc  git rebase --continue
# Hoặc hủy bỏ:
git merge --abort
git rebase --abort
```

> ⚠️ **Không rebase** branch đã push lên remote mà người khác đang dùng

---

## Remote

```bash
# Xem danh sách remote
git remote -v

# Thêm remote
git remote add origin https://github.com/user/repo.git

# Đổi URL remote
git remote set-url origin https://github.com/user/repo-moi.git

# Xóa remote
git remote remove origin

# Lấy thay đổi từ remote (chưa merge)
git fetch origin

# Lấy và merge ngay
git pull origin main

# Pull với rebase thay vì merge commit
git pull --rebase origin main

# Đẩy lên remote
git push origin main

# Push lần đầu và set upstream
git push -u origin ten-branch

# Push tất cả branch
git push --all origin

# Push tag
git push origin --tags
```

---

## Hoàn tác

| Tình huống | Lệnh |
|-----------|------|
| Hủy thay đổi chưa stage | `git restore ten-file.py` |
| Hủy tất cả thay đổi chưa stage | `git restore .` |
| Bỏ khỏi staging (giữ thay đổi) | `git restore --staged ten-file.py` |
| Xóa commit cuối, giữ thay đổi | `git reset --soft HEAD~1` |
| Xóa commit cuối, xóa luôn thay đổi | `git reset --hard HEAD~1` |
| Tạo commit mới để hoàn tác (an toàn) | `git revert abc1234` |
| Khôi phục file từ commit cũ | `git restore --source abc1234 file.py` |

```bash
# ✅ Hoàn tác an toàn nhất — tạo commit mới đảo ngược thay đổi
git revert abc1234

# ⚠️ Reset về commit cũ — mất lịch sử phía sau
git reset --hard abc1234

# Xem lại mọi thao tác git (cứu cánh khi lỡ tay)
git reflog
# → Tìm hash cũ rồi: git reset --hard <hash>
```

> 💡 **`git reflog`** là "lưới an toàn" — lưu toàn bộ lịch sử kể cả sau khi reset

---

## Stash

Dùng khi cần chuyển branch mà không muốn commit thay đổi dang dở.

```bash
# Lưu tạm thay đổi hiện tại
git stash
git stash push -m "dang lam tinh nang X"   # Có tên gọi

# Liệt kê stash
git stash list

# Áp dụng stash gần nhất (giữ trong stash)
git stash apply

# Áp dụng và xóa khỏi stash
git stash pop

# Áp dụng stash cụ thể
git stash apply stash@{2}

# Xóa stash
git stash drop stash@{0}
git stash clear            # Xóa tất cả
```

---

## Tag

```bash
# Tạo tag nhẹ (lightweight)
git tag v1.0.0

# Tạo tag có chú thích (annotated — nên dùng)
git tag -a v1.0.0 -m "Release version 1.0.0"

# Tag cho commit cụ thể
git tag -a v0.9.0 abc1234 -m "Beta release"

# Liệt kê tag
git tag
git tag -l "v1.*"   # Lọc theo pattern

# Xem thông tin tag
git show v1.0.0

# Push tag lên remote
git push origin v1.0.0
git push origin --tags   # Đẩy tất cả tag

# Xóa tag local
git tag -d v1.0.0

# Xóa tag remote
git push origin --delete v1.0.0
```

---

## Mẹo & Thực hành tốt

### 1. File `.gitignore` cần thiết

```gitignore
# Python
__pycache__/
*.pyc
.env
venv/
.venv/

# Node.js
node_modules/
dist/
.env.local

# Editor
.vscode/
.idea/
*.swp

# Hệ điều hành
.DS_Store
Thumbs.db
```

> Tạo nhanh tại: [gitignore.io](https://gitignore.io)

### 2. Commit nhỏ, thường xuyên

```bash
# ❌ Tránh commit "hàng tấn" thay đổi một lúc
git commit -m "update"
git commit -m "fix stuff"

# ✅ Mỗi commit giải quyết một việc rõ ràng
git commit -m "fix: sửa lỗi validate số điện thoại thiếu mã vùng"
git commit -m "feat: thêm endpoint POST /api/users"
```

### 3. Chiến lược branch

```
main        ← Code production, luôn ổn định
develop     ← Tích hợp tính năng
feature/*   ← Mỗi tính năng một branch
fix/*       ← Sửa bug
release/*   ← Chuẩn bị release
```

### 4. Alias hữu ích

```bash
git config --global alias.st "status -s"
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.last "log -1 HEAD"
git config --global alias.undo "reset --soft HEAD~1"

# Dùng
git st
git lg
git undo
```

### 5. Xem ai viết dòng code nào

```bash
git blame ten-file.py

# Xem lịch sử thay đổi của một file
git log --follow -p ten-file.py

# Tìm commit nào giới thiệu bug (binary search)
git bisect start
git bisect bad              # Commit hiện tại có bug
git bisect good abc1234     # Commit này còn tốt
# Git sẽ checkout từng commit để bạn kiểm tra
git bisect good / git bisect bad
git bisect reset            # Kết thúc
```

---

## Cheat sheet nhanh

```
# Khởi tạo
git init                        # Tạo repo mới
git clone <url>                 # Clone repo

# Thay đổi
git status                      # Xem trạng thái
git add .                       # Stage tất cả
git commit -m "message"         # Commit
git diff                        # Xem thay đổi chưa stage
git diff --staged               # Xem thay đổi đã stage

# Branch
git branch                      # Liệt kê branch
git switch -c <branch>          # Tạo và chuyển branch
git switch <branch>             # Chuyển branch
git merge <branch>              # Merge vào branch hiện tại
git branch -d <branch>         # Xóa branch

# Remote
git remote -v                   # Xem remote
git fetch origin                # Lấy thay đổi (chưa merge)
git pull origin main            # Lấy và merge
git push origin <branch>        # Đẩy lên remote

# Hoàn tác
git restore <file>              # Hủy thay đổi chưa stage
git restore --staged <file>     # Bỏ khỏi staging
git reset --soft HEAD~1         # Xóa commit cuối, giữ thay đổi
git revert <hash>               # Hoàn tác an toàn
git reflog                      # Xem toàn bộ lịch sử thao tác

# Stash
git stash                       # Lưu tạm
git stash pop                   # Lấy lại và xóa
git stash list                  # Liệt kê
```

---

*Tham khảo đầy đủ: [git-scm.com/doc](https://git-scm.com/doc)*
*Pro Git book (miễn phí): [git-scm.com/book](https://git-scm.com/book/vi/v2)*
