# Music Player

Simple static music player you can open in a browser. Features:

- Load local audio files (file input or drag & drop)
- Playlist with remove and clear
- Play / pause / next / prev
- Progress seek and time display
- Volume control
- Shuffle and repeat modes
- Keyboard shortcuts (Space, arrow keys)

How to run:

Open `index.html` in your browser. On Windows you can double-click the file or run from PowerShell:

```powershell
start .\index.html
```

Notes:

- Files are loaded using object URLs; they won't persist across page reloads.
- Tested in modern browsers (Chrome, Edge, Firefox).
