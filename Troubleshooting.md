# 🐛 Troubleshooting

<div align="center">

**When things don't go as planned**

*Don't worry, we've all been there!* 😅

</div>

---

## 🚫 Common Errors

### 1. "Python is not recognized as a command"

**Error Message:**
```
'python' is not recognized as an internal or external command
```

**Causes:**
- Python not installed
- Python not in system PATH

**Solutions:**

#### Option A: Use `python3`
```bash
python3 "Python code/Rhodonea rose/rhodonea. py"
```

#### Option B: Add Python to PATH (Windows)
1. Search for "Environment Variables" in Windows
2. Click "Environment Variables"
3. Under "System Variables", find "Path"
4. Click "Edit" → "New"
5. Add your Python installation path (e.g., `C:\Python39\`)
6. Restart Command Prompt

#### Option C:  Reinstall Python
- Download from [python.org](https://python.org)
- **Check "Add Python to PATH"** during installation

---

### 2. "No module named 'turtle'"

**Error Message:**
```
ModuleNotFoundError: No module named 'turtle'
```

**Causes:**
- Using a non-standard Python distribution (like Anaconda)
- Corrupted Python installation

**Solutions:**

#### Option A: Install turtle module
```bash
pip install PythonTurtle
```

#### Option B: Use system Python
If using Anaconda, try system Python instead:
```bash
# On Windows
where python

# On macOS/Linux
which python
which python3
```

#### Option C: Reinstall Python
Download and install standard Python from [python.org](https://python.org)

---

### 3. "File not found" or "No such file or directory"

**Error Message:**
```
FileNotFoundError: [Errno 2] No such file or directory
```

**Cause:** You're not in the correct directory

**Solutions:**

#### Check Current Directory: 
```bash
# Windows
cd

# macOS/Linux
pwd
```

#### Navigate to Correct Location:
```bash
cd path/to/Roses-and-more-roses
```

#### Verify Files Exist:
```bash
# Windows
dir "Python code"

# macOS/Linux
ls "Python code"
```

#### Use Absolute Path:
```bash
python "/full/path/to/Roses-and-more-roses/Python code/Rhodonea rose/rhodonea.py"
```

---

### 4. Turtle Window Doesn't Appear

**Symptoms:** Code runs but no window shows

**Solutions:**

#### Check Behind Other Windows
- Look in your taskbar
- Minimize other applications
- Try Alt+Tab (Windows) or Cmd+Tab (macOS)

#### Run with pythonw (Windows):
```cmd
pythonw "Python code\Rhodonea rose\rhodonea.py"
```

#### Check if Running Headless:
- Can't run turtle graphics without a display
- If SSH'd into a server, enable X11 forwarding
- Or run on your local machine

---

### 5. Pattern Draws Too Fast / No Animation

**Cause:** Screen updates happening too quickly

**Solution:**

Ensure these lines are present:
```python
screen.tracer(0, 0)  # At the beginning

# In the loop:
if i % 10 == 0:
    screen.update()
    time.sleep(0.2)  # Add this if missing
```

---

### 6. Pattern Doesn't Fit in Window

**Symptoms:** Rose is cut off at edges

**Solutions:**

#### Decrease Scale (Rhodonea):
```python
scale = min(screen.window_width(), screen.window_height()) * 0.35  # Instead of 0.42
```

#### Decrease Scale (Maurer):
```python
scale = 200  # Instead of 250
```

#### Increase Window Size:
```python
screen.setup(width=1200, height=1200)  # Instead of 900×900
```

---

### 7. Code Runs But Nothing Draws

**Symptoms:** Window appears black, no drawing

**Possible Causes & Solutions:**

#### Pen Color Same as Background:
```python
# Make sure these are different! 
screen.bgcolor("black")
pen.color("#ffffff")  # Use white, not black
```

#### Pen is Up:
```python
pen.pendown()  # Make sure this is called
```

#### Scale is Zero or Too Small:
```python
# Check scale value
print(f"Scale: {scale}")
```

---

### 8. "IndentationError"

**Error Message:**
```
IndentationError: unexpected indent
```

**Cause:** Python is sensitive to indentation (spaces/tabs)

**Solution:**
- Use consistent indentation (all spaces or all tabs)
- Most editors default to 4 spaces
- Check for mixed tabs and spaces

---

### 9. Program Won't Stop / Window Won't Close

**Symptoms:** Can't close turtle window, program hangs

**Solutions:**

#### Force Quit:
- **Windows:** Ctrl+C in terminal, or Ctrl+Alt+Delete → End Task
- **macOS:** Cmd+Q on window, or Cmd+C in terminal
- **Linux:** Ctrl+C in terminal, or `killall python`

#### Proper Exit:
Make sure code ends with: 
```python
turtle.done()  # Waits for window close
# or
turtle.mainloop()  # Alternative
```

---

### 10. "AttributeError: module 'turtle' has no attribute..."

**Error Message:**
```
AttributeError: module 'turtle' has no attribute 'Screen'
```

**Cause:** You have a file named `turtle.py` in your directory conflicting with the turtle module

**Solution:**
```bash
# Check for conflicting file
ls turtle.py  # macOS/Linux
dir turtle.py  # Windows

# Rename or delete it if found
mv turtle.py my_turtle.py  # macOS/Linux
ren turtle.py my_turtle. py  # Windows
```

---

## 🎨 Visual Issues

### Colors Look Wrong

**Issue:** Colors don't match what you set

**Solutions:**

#### Use Hex Colors: 
```python
pen.color("#ff0000")  # Reliable
```

#### Check Color Mode:
```python
screen.colormode(255)  # For RGB values 0-255
pen.color(255, 0, 0)  # Red in RGB
```

### Lines Are Jagged / Not Smooth

**Solution:** Increase number of points

```python
POINTS = 2000  # Instead of 1000 (Rhodonea)
n = 720        # Instead of 361 (Maurer)
```

### Pattern Has Gaps

**Cause:** Not enough points or scale too large

**Solutions:**
- Increase `POINTS` or `n`
- Decrease `scale`
- Ensure `pen.pendown()` is called

---

## ⚠️ Performance Issues

### Drawing is Extremely Slow

**Solutions:**

#### Reduce Animation Updates:
```python
if i % 50 == 0:  # Instead of every 10
    screen.update()
```

#### Remove Animation Delay:
```python
# Comment this out: 
# time.sleep(0.2)
```

#### Disable Animation Entirely:
```python
screen.tracer(1, 0)  # Normal speed drawing
```

### Computer Freezes

**Cause:** Too many points or infinite loop

**Solutions:**
- Use reasonable values (POINTS < 5000)
- Check for infinite loops
- Close other applications

---

## 🔧 Platform-Specific Issues

### macOS:  "Python is not installed"

Even though you have Python: 

**Solution:**
```bash
python3 "Python code/Rhodonea rose/rhodonea. py"
```

macOS system Python is 2.7; use `python3` for Python 3.x

### Windows: Turtle Window Immediately Closes

**Solution:** Add at the end:
```python
turtle.exitonclick()  # Instead of turtle.done()
```

### Linux: "TclError" or Display Issues

**Solutions:**

#### Install Tkinter: 
```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# Fedora
sudo dnf install python3-tkinter

# Arch
sudo pacman -S tk
```

#### Check DISPLAY variable:
```bash
echo $DISPLAY  # Should show something like :0
```

---

## 📞 Still Having Issues?

### Checklist: 

- [ ] Python 3.6+ installed
- [ ] Running from correct directory
- [ ] File paths are correct (check quotes and slashes)
- [ ] Turtle module available (`python -c "import turtle"`)
- [ ] Display/GUI available (not SSH without X11)
- [ ] No file named `turtle.py` in directory
- [ ] Code hasn't been modified incorrectly

### Getting Help:

1. **Check the error message carefully** — it usually tells you what's wrong
2. **Google the exact error message** — someone's probably had it before
3. **Verify Python version:** `python --version`
4. **Test turtle module:** `python -c "import turtle; print('Works!')"`
5. **Try a simple test:**
   ```python
   import turtle
   turtle.forward(100)
   turtle.done()
   ```

---

<div align="center">

**Everything working now?**

[→ Try Customizing Your Rose](Customization-Guide)

</div>