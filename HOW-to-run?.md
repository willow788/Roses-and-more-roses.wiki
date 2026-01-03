# ⚙️ How to Run

<div align="center">

**Getting these roses blooming on your machine! **

*It's easier than you think* 🌹

</div>

---

## 📋 Prerequisites

### What You Need: 

1. **Python 3.x** (Python 3.6 or higher recommended)
2. **Standard libraries** (already included with Python):
   - `turtle`
   - `math`
   - `time`
3. **A computer** (shocking, I know)
4. **5 minutes of your time**

### Check Your Python Version:

```bash
python --version
# or
python3 --version
```

If you see something like `Python 3.8.x` or higher, you're good to go!

---

## 📥 Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/willow788/Roses-and-more-roses.git
```

### Step 2: Navigate to the Directory

```bash
cd Roses-and-more-roses
```

### Step 3: You're Done!

No, seriously.  There are no external dependencies to install.  Everything uses Python's standard library!

---

## 🚀 Running the Programs

### Option 1: Rhodonea Rose (Recommended First)

```bash
python "Python code/Rhodonea rose/rhodonea.py"
```

**Or on some systems:**

```bash
python3 "Python code/Rhodonea rose/rhodonea.py"
```

### Option 2: Maurer's Rose

```bash
python "Python code/Maurer's Rose/maurer.py"
```

**Or:**

```bash
python3 "Python code/Maurer's Rose/maurer.py"
```

---

## 🖥️ Platform-Specific Instructions

### 🪟 Windows

1. Open **Command Prompt** or **PowerShell**
2. Navigate to the repository folder
3. Run:
   ```cmd
   python "Python code\Rhodonea rose\rhodonea.py"
   ```

**Note:** Use backslashes (`\`) instead of forward slashes on Windows! 

### 🍎 macOS

1. Open **Terminal**
2. Navigate to the repository folder
3. Run:
   ```bash
   python3 "Python code/Rhodonea rose/rhodonea.py"
   ```

**Note:** macOS usually requires `python3` instead of `python`

### 🐧 Linux

1. Open your terminal emulator
2. Navigate to the repository folder
3. Run:
   ```bash
   python3 "Python code/Rhodonea rose/rhodonea.py"
   ```

---

## 🎬 What to Expect

### When You Run Rhodonea Rose:

1. A **900×900 pixel window** opens with black background
2. A red line starts drawing from the center
3. Watch as **40 smooth petals** form gradually
4. **Animation duration:** ~100 seconds (be patient, it's worth it!)
5. Window stays open when done — close it manually

### When You Run Maurer's Rose:

1. A window opens with black background (default turtle size)
2. A pink-red line starts creating geometric patterns
3. Watch **361 points** connect in intricate ways
4. **Animation duration:** ~45 seconds
5. Final result: beautiful star-like geometric rose

---

## ⏩ Speed Controls

### Want It Faster?

Edit the `time.sleep()` value in the code:

**Rhodonea Rose:**
```python
time.sleep(0.2)  # Original
time.sleep(0.05) # Faster
time.sleep(0)    # Instant (no animation)
```

**Maurer's Rose:**
```python
time.sleep(0.1)  # Original
time.sleep(0.02) # Faster
time.sleep(0)    # Instant
```

### Want to See It Instantly?

Comment out the screen update lines: 

```python
# if i % 10 == 0:
#     screen.update()
#     time.sleep(0.2)
```

And add one final update at the end:

```python
screen.update()
turtle.done()
```

---

## 🐛 Troubleshooting

### "Python is not recognized as a command"

**Solution:** Python isn't in your PATH. Try: 
- `python3` instead of `python`
- Reinstall Python and check "Add to PATH" during installation
- Use the full path:  `C:\Python39\python.exe script.py`

### "No module named 'turtle'"

**Solution:** This is rare but can happen: 
- Make sure you're using standard Python (not Anaconda)
- Reinstall Python
- Try:  `pip install PythonTurtle` (as a last resort)

### "File not found" Error

**Solution:** You're not in the right directory: 
```bash
# Check where you are
pwd  # macOS/Linux
cd   # Windows

# Navigate to the correct folder
cd path/to/Roses-and-more-roses
```

### Turtle Window Doesn't Open

**Solution:** 
- Check if you're running from a headless environment (needs GUI)
- Try running with `pythonw` instead of `python` on Windows
- Make sure you're not SSH'd into a remote machine without X11 forwarding

### Program Runs But Nothing Draws

**Solution:**
- The window might be behind other windows — check your taskbar
- Try maximizing the turtle window
- Code might be running — wait for the animation to start

---

## 🎯 Quick Reference

| Command | What It Does |
|---------|--------------|
| `git clone <url>` | Downloads the repository |
| `cd Roses-and-more-roses` | Enters the project folder |
| `python script.py` | Runs a Python script |
| `python3 script.py` | Runs with Python 3 (macOS/Linux) |
| `Ctrl+C` | Stops a running program |
| Click X on window | Closes the turtle graphics window |

---

## 📂 File Structure

```
Roses-and-more-roses/
│
├── Python code/
│   ├── Maurer's Rose/
│   │   └── maurer.py          ← Run this for Maurer's
│   │
│   └── Rhodonea rose/
│       └── rhodonea.py         ← Run this for Rhodonea
│
└── README.md
```

---

## 💡 Tips

- **Run Rhodonea first** — it's smoother and more impressive
- **Watch the full animation** at least once — it's mesmerizing
- **Try different parameters** after the first run (see Customization Guide)
- **Take screenshots** — your friends will think you're a math wizard
- **Close the window** manually when you're done admiring

---

<div align="center">

**Ready to customize your roses?**

[→ Go to Customization Guide](Customization-Guide)

</div>