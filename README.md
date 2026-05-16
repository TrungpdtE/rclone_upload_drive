# Upload Large FILE Collections to Google Drive with rclone

Stable solution for uploading thousands of files to Google Drive without browser drag-and-drop.

Test case:
- ~5000 EPUB files
- ~24GB total
- Resume support
- Retry on network failure
- No need to compress files

---

# Why rclone

- Handles thousands of files reliably
- Resume upload automatically
- Retry failed transfers
- Parallel uploads
- Faster and more stable than browser upload
- Cross-platform (Windows / macOS / Linux)

Official site:

- https://rclone.org

---

# Windows Setup

## 1. Download rclone

Download:

- https://rclone.org/downloads/

Choose:
- `Windows AMD64` (most modern PCs)

Extract the zip file.

Move:

```text
rclone.exe
```

to:

```text
C:\rclone\
```

---

## 2. Verify installation

Open CMD:

```bash
C:\rclone\rclone.exe version
```

Expected output:

```text
rclone v1.xx.x
```

---

## 3. Configure Google Drive

Run:

```bash
C:\rclone\rclone.exe config
```

### Setup flow

Create remote:

```text
n
```

Remote name:

```text
gdrive
```

Storage type:

```text
drive
```

Leave empty:

```text
client_id>
client_secret>
```

Scope:

```text
1
```

Leave defaults for:

```text
root_folder_id>
service_account_file>
```

Advanced config:

```text
n
```

Auto config:

```text
y
```

Browser opens automatically.

Login to Google account and allow access.

Shared Drive:

```text
n
```

Save config:

```text
y
```

Exit:

```text
q
```

---

# Upload Files (Windows)

Basic upload:

```bash
C:\rclone\rclone.exe copy "C:\path\to\epubs" gdrive:EPUB --progress
```

Example:

```bash
C:\rclone\rclone.exe copy "C:\Users\username\Downloads\EPUB" gdrive:EPUB --progress
```

---

# Recommended Stable Upload Command

```bash
C:\rclone\rclone.exe copy "C:\path\to\epubs" gdrive:EPUB ^
--transfers 8 ^
--checkers 16 ^
--drive-chunk-size 64M ^
--retries 10 ^
--low-level-retries 20 ^
--progress
```

---

# macOS (Apple Silicon / M1 / M2 / M3)

## 1. Install Homebrew

If Homebrew is not installed:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

---

## 2. Install rclone

```bash
brew install rclone
```

Verify:

```bash
rclone version
```

---

## 3. Configure Google Drive

Run:

```bash
rclone config
```

### Setup flow

```text
n
```

Remote name:

```text
gdrive
```

Storage:

```text
drive
```

Leave empty:

```text
client_id>
client_secret>
```

Scope:

```text
1
```

Defaults:

```text
root_folder_id>
service_account_file>
```

Advanced config:

```text
n
```

Auto config:

```text
y
```

Browser opens automatically.

Login to Google account and allow access.

Shared Drive:

```text
n
```

Save:

```text
y
```

Exit:

```text
q
```

---

# Upload Files (macOS)

Basic upload:

```bash
rclone copy "/Users/username/Books/EPUB" gdrive:EPUB --progress
```

Recommended stable command:

```bash
rclone copy "/Users/username/Books/EPUB" gdrive:EPUB \
--transfers 8 \
--checkers 16 \
--drive-chunk-size 64M \
--retries 10 \
--low-level-retries 20 \
--progress
```

---

# Resume Interrupted Uploads

If upload stops because of:
- network issues
- reboot
- sleep
- Google API interruption

Run the same command again.

rclone automatically skips files already uploaded.

---

# Useful Commands

List configured remotes:

```bash
rclone listremotes
```

Check Google Drive files:

```bash
rclone ls gdrive:
```

Sync instead of copy:

```bash
rclone sync "/local/folder" gdrive:EPUB
```

Warning:
- `sync` deletes files on destination that no longer exist locally.

---

# Notes

- No need to compress EPUB files
- Google Drive browser upload is unreliable for very large file counts
- rclone is significantly more stable for bulk uploads
- Using a custom Google API client is optional for personal usage

---

# Official Documentation

- https://rclone.org/drive/
- https://rclone.org/docs/
