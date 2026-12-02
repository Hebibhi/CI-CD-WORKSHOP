import os
import shutil
from pathlib import Path

# Mee Downloads folder path (Windows lo default ga ilage untundi)
DOWNLOADS_DIR = Path.home() / "Downloads"

FILE_CATEGORIES = {
    "Images": {".jpg", ".jpeg", ".png", ".gif", ".webp"},
    "Documents": {".pdf", ".doc", ".docx", ".txt", ".ppt", ".pptx", ".xls", ".xlsx", ".csv"},
    "Videos": {".mp4", ".mkv", ".avi", ".mov"},
    "Audio": {".mp3", ".wav", ".aac", ".flac"},
    "Archives": {".zip", ".rar", ".7z", ".tar", ".gz"},
}


def get_category(extension: str) -> str:
    ext = extension.lower()
    for category, extensions in FILE_CATEGORIES.items():
        if ext in extensions:
            return category
    return "Others"


def organize_folder(target_dir: Path) -> None:
    if not target_dir.exists() or not target_dir.is_dir():
        print(f"Folder kanabadaledu: {target_dir}")
        return

    moved_count = 0

    for item in target_dir.iterdir():
        # Folders ni mariyu ee script file ni skip cheyandi
        if item.is_dir() or item.name == Path(__file__).name:
            continue

        category = get_category(item.suffix)
        category_dir = target_dir / category
        category_dir.mkdir(exist_ok=True)

        destination = category_dir / item.name

        # Ade peru tho file already unte overwrite avvakunda rename chestundi
        if destination.exists():
            stem = item.stem
            suffix = item.suffix
            counter = 1
            while destination.exists():
                destination = category_dir / f"{stem}_{counter}{suffix}"
                counter += 1

        shutil.move(str(item), str(destination))
        moved_count += 1
        print(f"Moved: {item.name} -> {category}/{destination.name}")

    print(f"\nPoorti ayindi! Total {moved_count} files organize chesam.")


if __name__ == "__main__":
    organize_folder(DOWNLOADS_DIR)
