# ecto

**ecto** is a fast, simple, and powerful command-line tool to clear metadata from files and folders using [ExifTool](https://exiftool.org/). It supports recursive cleaning, backups, dry-run mode, and works on Linux and macOS.  

---

## Features

- Clear all metadata from files (images, PDFs, etc.)  
- Recursive folder support (`-r`)  
- Optional backup of original files (`-b`)  
- Dry-run mode to preview changes (`-d`)  
- Colored output for easy readability  
- Simple installation and usage  

---

## Installation

### From GitHub

```bash
git clone https://github.com/mohameddaali/ecto.git
cd ecto/src
chmod +x ecto
sudo mv ecto /usr/local/bin/
