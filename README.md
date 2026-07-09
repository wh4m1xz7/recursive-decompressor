# 🚀 Recursive Decompressor

<h3 align="center">
Automatically extracts recursively compressed files using 7-Zip.
</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Bash-Script-green?style=for-the-badge&logo=gnubash">
  <img src="https://img.shields.io/badge/Linux-Compatible-blue?style=for-the-badge&logo=linux">
  <img src="https://img.shields.io/badge/License-MIT-orange?style=for-the-badge">
</p>

---

# 📖 Description

**Recursive Decompressor** is a Bash script that automatically extracts multiple layers of compressed files until the final file is reached.

This script was developed while solving **OverTheWire – Bandit Level 12**, where several nested compression formats must be extracted sequentially.

---

# ✨ Features

- 📦 Recursive decompression
- ⚡ Fast and lightweight
- 🐧 Linux compatible
- 🛠 Uses 7-Zip
- 🎯 Ideal for CTFs and OverTheWire challenges

---

# 📂 Supported Formats

- gzip (.gz)
- bzip2 (.bz2)
- tar (.tar)
- zip
- xz
- and every format supported by **7z**

---

# 🚀 Usage

```bash
chmod +x descompressor.sh
./descompressor.sh
```

---

# 📷 Example

```text
[+] New extracted file: data2.bz2
[+] New extracted file: data3.tar
[+] New extracted file: data4.gz
[+] New extracted file: data5.tar
...
```

---

# ⚙️ Requirements

- Linux
- Bash
- 7-Zip (`7z`)

Install 7-Zip:

```bash
sudo apt install p7zip-full
```

---

# 📁 Project Structure

```text
recursive-decompressor/
│
├── descompressor.sh
├── README.md
└── LICENSE
```

---

# 👨‍💻 Author

**Luis F. Vera**

- 🔐 Cybersecurity Student
- 🐧 Linux Enthusiast
- 🎯 CTF Player
- 💻 Backend & Security

---

<h2 align="center">
⭐ If you found this project useful, consider giving it a Star ⭐
</h2>
