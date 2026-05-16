from pathlib import Path
import shutil

src = Path("/mnt/data/svetlana_theme_ready.html")
dst = Path("/mnt/data/index.html")

shutil.copy(src, dst)

print(f"Файл переименован: {dst}")
