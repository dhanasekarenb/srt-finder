# srt-finder

A small Python script for a movie collection where every movie sits in its own folder. It checks each folder for a `.srt` subtitle file and moves the folders that have none into a separate output folder, so you can see which movies still need subtitles.

```bash
python code -f /path/to/movies -o /path/to/no-subtitles
```

`-f` is the folder that holds the movie folders, and `-o` is where folders without subtitles go. Both must already exist.
