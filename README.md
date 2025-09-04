# 🎶 play.sh – Terminal YouTube Music Player

`play.sh` is a simple Bash script that lets you search and play songs from **YouTube** directly in your terminal using [yt-dlp](https://github.com/yt-dlp/yt-dlp) + [mpv](https://mpv.io/). No ads, no distractions — just type, hit enter, and vibe. ✨

## ⚡ Features
- 🔍 Search YouTube by keyword (first result auto-plays)  
- 🎧 Audio-only playback with `mpv`  
- 📊 Shows song info: title, uploader, duration, views  
- 🎮 Native mpv controls (pause, mute, seek, quit)  

## 🛠 Requirements
Make sure these are installed:  
- **yt-dlp**  
- **mpv**  
- **jq**  
- **bc**  

### Install on Debian/Ubuntu
```bash
sudo apt update
sudo apt install yt-dlp mpv jq bc -y

Install on Arch/Manjaro

sudo pacman -S yt-dlp mpv jq bc

🚀 Usage

Clone this repo:

git clone https://github.com/USERNAME/play.sh.git
cd play.sh
chmod +x play.sh

Run it:

./play.sh [search term]

Example:

./play.sh lo-fi hip hop beats

🎮 Controls (mpv built-in)

    p → Pause / Resume

    m → Mute / Unmute

    ← / → → Seek -5s / +5s

    ↓ / ↑ → Volume down / up

    q → Quit

📸 Demo

$ ./play.sh bohemian rhapsody
Boss, I got your order: bohemian rhapsody
Now searching...

Yay! Found your song:
▶️ Bohemian Rhapsody
   Channel: Queen Official
   Duration: 05:55
   Views: 1.2B

⚖️ License

MIT License – free to use, share, and remix.
