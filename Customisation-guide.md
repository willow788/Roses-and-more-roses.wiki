# 🎯 Customization Guide

<div align="center">

**Make these roses truly yours!**

*Time to get creative* 🎨

</div>

---

## 🎨 Quick Customizations

### Change Colors

#### Maurer's Rose: 
```python
pen.color("#a20b4a")  # Original pink-red
pen.color("#00ff00")  # Matrix green
pen.color("#ff00ff")  # Hot magenta
pen.color("#00ffff")  # Cyan
pen.color("#ffff00")  # Yellow
```

#### Rhodonea Rose: 
```python
pen.color("#c01502")  # Original red
pen.color("#4169e1")  # Royal blue
pen.color("#ff1493")  # Deep pink
pen.color("#32cd32")  # Lime green
pen.color("#ffa500")  # Orange
```

### Change Background: 
```python
Screen. bgcolor("black")   # Original
Screen.bgcolor("white")   # Classic
Screen.bgcolor("#1a1a2e") # Dark blue
Screen.bgcolor("#0f0f0f") # Almost black
Screen.bgcolor("#f0f0f0") # Light gray
```

---

## 🔢 Petal Count

### Maurer's Rose:
```python
k = 15  # Original
k = 7   # Fewer petals, simpler pattern
k = 21  # More petals, denser pattern
k = 9   # Nine-pointed star effect
```

### Rhodonea Rose:
```python
k = 20  # Original (40 petals)
k = 5   # Classic 5-petal rose
k = 3   # Simple 3-petal
k = 7   # Beautiful 7-petal
k = 12  # Dense 24-petal (2×12)
```

**Remember:** Odd k = k petals, Even k = 2k petals! 

---

## 📏 Size Adjustments

### Maurer's Rose:
```python
scale = 250  # Original
scale = 150  # Smaller pattern
scale = 350  # Larger pattern
scale = 400  # Maximum before clipping
```

### Rhodonea Rose:
```python
scale = min(screen.window_width(), screen.window_height()) * 0.42  # Original
scale = min(screen.window_width(), screen.window_height()) * 0.30  # Smaller
scale = min(screen.window_width(), screen.window_height()) * 0.48  # Larger
```

---

## ⏱️ Animation Speed

### Faster Animation: 

**Maurer's Rose:**
```python
if i % 8 == 0:              # Original:  update every 8 points
    Screen.update()
    time.sleep(0.1)

# Make it faster: 
if i % 4 == 0:              # Update every 4 points
    Screen.update()
    time.sleep(0.05)        # Shorter delay
```

**Rhodonea Rose:**
```python
if i % 10 == 0:             # Original
    screen.update()
    time.sleep(0.2)

# Make it faster:
if i % 5 == 0:              # Update every 5 points
    screen.update()
    time.sleep(0.05)        # Shorter delay
```

### Instant Drawing (No Animation):
```python
# Comment out the update blocks entirely
# Just keep the final update:
Screen.update()
turtle.done()
```

---

## 🌟 Advanced Customizations

### Multiple Roses (Layered Effect)

Add this at the end of rhodonea.py:

```python
# Draw a second, smaller rose
pen.color("#ff69b4")  # Different color
scale_2 = min(screen.window_width(), screen.window_height()) * 0.25
k_2 = 15

for i in range(POINTS+1):
    t = (2 * math.pi * i) / POINTS
    r = math.cos(k_2 * t)
    x = scale_2 * r * math.cos(t)
    y = scale_2 * r * math. sin(t)
    
    if i == 0:
        pen.penup()
        pen.goto(x, y)
        pen.pendown()
    else:
        pen.goto(x, y)

screen.update()
```

### Rainbow Effect

Add this to the drawing loop:

```python
import colorsys

# Inside the drawing loop: 
hue = i / POINTS  # Changes from 0 to 1
rgb = colorsys.hsv_to_rgb(hue, 1.0, 1.0)
pen.color(rgb)
```

### Different Pen Sizes: 

```python
pen.pensize(2)   # Original
pen.pensize(1)   # Thinner lines
pen.pensize(4)   # Thicker lines
pen.pensize(6)   # Bold lines
```

### Fill Color (Rhodonea):

```python
pen.fillcolor("#ff69b4")
pen.begin_fill()

# ...  drawing code ...

pen.end_fill()
```

---

## 🎲 Fun Parameter Combinations

### Maurer's Rose Presets:

**1. Dense Web:**
```python
n = 720
step_angle = 45
k = 12
scale = 280
pen.color("#00ff00")
```

**2. Simple Pentagon:**
```python
n = 180
step_angle = 72
k = 5
scale = 300
pen.color("#4169e1")
```

**3. Complex Mandala:**
```python
n = 1000
step_angle = 89
k = 21
scale = 250
pen.color("#ff00ff")
```

### Rhodonea Rose Presets: 

**1. Classic Rose:**
```python
k = 5
POINTS = 1000
pen.color("#ff0000")
Screen.bgcolor("white")
```

**2. Daisy Effect:**
```python
k = 6  # 12 petals
POINTS = 1200
pen.color("#ffff00")
Screen.bgcolor("#228b22")
```

**3. Hypnotic Spiral:**
```python
k = 3
POINTS = 1500
pen.color("#9400d3")
Screen.bgcolor("black")
```

---

## 🖼️ Window Customization

### Change Window Size (Rhodonea):

```python
screen.setup(width=900, height=900)   # Original (square)
screen.setup(width=1200, height=900)  # Wider
screen.setup(width=600, height=600)   # Smaller
screen.setup(width=1920, height=1080) # Full HD
```

### Change Window Title: 

```python
Screen.title("Maurer Rose")         # Original
Screen.title("My Custom Rose!  🌹")  # Personalized
Screen.title("Mathematical Beauty")  # Sophisticated
```

---

## 💾 Save Your Creation

Add this before `turtle.done()`:

```python
# Get the canvas
ts = turtle.getscreen()

# Save as PostScript file
ts.getcanvas().postscript(file="my_rose.eps")

# To convert to PNG, you'll need an external tool like ImageMagick: 
# convert my_rose.eps my_rose.png
```

**Note:** Turtle graphics has limited export options. For best results, take a screenshot! 

---

## 🔬 Experimental Ideas

### Try Sine Instead of Cosine:
```python
r = math.sin(k * theta)  # Instead of cos
```

This rotates the entire pattern by 90°! 

### Fractional k Values:
```python
k = 5/2  # Creates multi-loop patterns
k = 7/3  # Interesting overlaps
k = 3/2  # Figure-eight variations
```

### Negative k Values:
```python
k = -6  # Inverts the pattern
```

### Variable Step Angle (Maurer):
```python
step_angle = 71 + (i * 0.1)  # Gradually increasing
```

Creates a spiral-like effect! 

---

## 🎯 Challenge Ideas

1. **Gradient Rose:** Make the color gradually change from center to edge
2. **Multi-Layer:** Draw 3-4 roses of different sizes overlapping
3. **Asymmetric:** Use different k values for x and y coordinates
4. **Animated:** Make the rose slowly rotate after drawing
5. **Interactive:** Add user input to choose k value and colors

---

## 📝 Template for Your Custom Rose

```python
import math
import turtle
import time

# === CUSTOMIZATION SECTION ===
POINTS = 1000           # Change this
K_VALUE = 7             # Change this
PEN_COLOR = "#ff1493"   # Change this
BG_COLOR = "black"      # Change this
PEN_SIZE = 2            # Change this
ANIMATION_SPEED = 0.1   # Change this
# === END CUSTOMIZATION ===

# Setup
pen = turtle.Turtle()
pen.speed(0)
pen.color(PEN_COLOR)
pen.pensize(PEN_SIZE)
pen.hideturtle()

screen = turtle.Screen()
screen.bgcolor(BG_COLOR)
screen.title("My Custom Rose")
screen.setup(width=900, height=900)
screen.tracer(0, 0)

scale = min(screen.window_width(), screen.window_height()) * 0.42

# Draw
for i in range(POINTS+1):
    t = (2 * math.pi * i) / POINTS
    r = math.cos(K_VALUE * t)
    x = scale * r * math.cos(t)
    y = scale * r * math.sin(t)
    
    if i == 0:
        pen.penup()
        pen.goto(x, y)
        pen.pendown()
    else:
        pen.goto(x, y)
    
    if i % 10 == 0:
        screen.update()
        time.sleep(ANIMATION_SPEED)

screen.update()
turtle.done()
```

---

<div align="center">

**Having issues?  Need help?**

[→ Check Troubleshooting](Troubleshooting)

</div>