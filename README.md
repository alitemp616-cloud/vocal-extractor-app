# Vocal Extractor

A Mac app that downloads YouTube audio, separates the vocals, and reads on-screen subtitles into SRT and TXT files. Processing happens on your Mac.

**[Download the latest version](https://github.com/alitemp616-cloud/vocal-extractor-app/releases/latest)**

Needs an Apple Silicon Mac with macOS 14 or newer.

## Set up

1. Install [Homebrew](https://brew.sh), then the download tools:

   ```bash
   brew install yt-dlp ffmpeg
   ```

2. Install Python 3.14 from [python.org](https://www.python.org/downloads/macos/), then the separation model's packages:

   ```bash
   /Library/Frameworks/Python.framework/Versions/3.14/bin/python3 -m pip install demucs numpy
   ```

3. Open `Vocal-Extractor.dmg` and drag **Vocal Extractor** into **Applications**.
4. The app is not notarized by Apple, so macOS blocks it the first time. Open **System Settings > Privacy & Security** and click **Open Anyway**.

## Use

Paste YouTube video or playlist links and press **Start**. Pick vocals or plain download for each link, then tick the ones that need subtitles and draw a box around them. Save folders are in **Settings**.

**Fixing subtitles:** press **Review** on the results screen to edit text and times, or merge, split, add and delete lines.

**From a channel:** paste one channel link and press **Start**, then go through its videos one at a time. **←** or **→** skips, **↑** picks, **↓** goes back, and **Done** downloads your picks.

Only download content you have the right to use.
