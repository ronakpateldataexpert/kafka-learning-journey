# Step 01 — WSL2 Ubuntu Setup

## Goal
Install Ubuntu via WSL2 on Windows 11 and move it from C drive to D drive
to preserve disk space.

---

## 1. Install Ubuntu

From PowerShell (Admin):
```bash
wsl --install -d Ubuntu
```

Set your username and password when prompted.
- Username: `ronak`
- Password: `ronak123`

---

## 2. Move WSL2 from C Drive to D Drive

**Export the distro:**
```bash
wsl --export Ubuntu D:\WSL\ubuntu-backup.tar
```

**Unregister from C drive:**
```bash
wsl --unregister Ubuntu
```

**Import to D drive:**
```bash
wsl --import Ubuntu D:\WSL\Ubuntu D:\WSL\ubuntu-backup.tar
```

**Set default user back to ronak:**
```bash
echo -e "[user]\ndefault=ronak" | sudo tee /etc/wsl.conf
```

Restart WSL:
```bash
wsl --shutdown
wsl -d Ubuntu
```

---

## 3. Update Ubuntu and Install Java
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-17-jdk
java -version
```

Expected output:
```
openjdk version "17.0.18" ...
```

---

## Result

| Item | Value |
|------|-------|
| Distro | Ubuntu (WSL2) |
| Location | D:\WSL\Ubuntu |
| Default user | ronak |
| Java | OpenJDK 17 |
