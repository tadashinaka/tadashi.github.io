# tadashi.github.io

A website about Disaster Research - Understanding Disasters: A Conceptual Framework

## How to Open This Website (Beginner's Guide)

This is a static HTML website. There are **three ways** to view it:

---

### Method 1: Open Directly in Your Browser (Easiest)

1. **Find the file** on your computer:
   - Navigate to the folder where this project is saved
   - Look for the file named `index.html`

2. **Open the file**:
   - **Windows**: Double-click on `index.html`, or right-click and select "Open with" > your browser (Chrome, Firefox, Edge, etc.)
   - **Mac**: Double-click on `index.html`, or right-click and select "Open With" > your browser (Safari, Chrome, Firefox, etc.)
   - **Linux**: Double-click on `index.html`, or right-click and select "Open With" > your browser

3. The website will open in your web browser!

---

### Method 2: Using GitHub Pages (View Online)

If you have pushed this repository to GitHub with the name `<your-username>.github.io`:

1. Go to your GitHub repository
2. Click **Settings** (tab at the top)
3. Scroll down to **Pages** (in the left sidebar)
4. Under "Source", select the branch (usually `main`) and click **Save**
5. Wait a few minutes, then visit: `https://<your-username>.github.io`

---

### Method 3: Using a Local Web Server (For Development)

If you want to run a proper local web server:

#### Option A: Using Python (if installed)

Open a terminal/command prompt in the project folder and run:

```bash
# For Python 3
python -m http.server 8000

# For Python 2
python -m SimpleHTTPServer 8000
```

Then open your browser and go to: `http://localhost:8000`

#### Option B: Using Node.js (if installed)

```bash
# Install http-server globally (one time only)
npm install -g http-server

# Run the server
http-server
```

Then open your browser and go to: `http://localhost:8080`

#### Option C: Using VS Code Live Server Extension

1. Install [Visual Studio Code](https://code.visualstudio.com/)
2. Open this folder in VS Code
3. Install the "Live Server" extension (by Ritwick Dey)
4. Right-click on `index.html` and select "Open with Live Server"

---

## Project Files

| File | Description |
|------|-------------|
| `index.html` | Main homepage of the website |
| `conceptual_note.html` | Conceptual note page |
| `README.md` | This file - setup instructions |

---

## Troubleshooting

**Q: The page looks broken or unstyled**
- Make sure you have an internet connection (the site loads styles from the internet via Tailwind CSS CDN)

**Q: Links don't work when I double-click to open**
- This is normal for some browsers with local files. Try Method 3 (local server) instead

**Q: I see a blank page**
- Check if JavaScript is enabled in your browser
- Try a different browser

---

## Need Help?

If you encounter any issues, please open an issue on the GitHub repository.
