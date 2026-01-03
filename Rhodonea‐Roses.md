# 🌺 Rhodonea Rose

<div align="center">

**The smooth, flowery, actually-looks-like-a-rose version**

*Named from Greek "rhodon" (rose)*

</div>

---

## 📋 Overview

The Rhodonea Rose is the classic mathematical rose curve that creates smooth, continuous petal patterns. Unlike Maurer's Rose with its angular geometric style, this one actually looks like flower petals! 

---

## 🎯 The Code

```python
File: Python code/Rhodonea rose/rhodonea.py
Lines: 47
Color: #c01502 (Bold Red)
```

---

## ⚙️ Key Parameters

| Parameter | Value | What It Does |
|-----------|-------|--------------|
| `POINTS` | 1000 | Number of points for smooth curve |
| `k` | 20 | Petal factor (even → 2k petals = 40 petals) |
| `scale` | 0.42 × screen | Adaptive sizing based on window |
| `screen size` | 900×900 | Window dimensions |

---

## 🔧 How It Works

### Single Loop:  Calculate and Draw

```python
for i in range(POINTS+1):
    t = (2 * math.pi * i) / POINTS  # Sweep from 0 to 2π
    r = math.cos(k * t)
    
    x = scale * r * math.cos(t)
    y = scale * r * math.sin(t)
    
    if i == 0:
        pen.penup()
        pen.goto(x, y)
        pen.pendown()
    else:
        pen.goto(x, y)
```

**The approach:** Continuously sweep the angle from 0 to 2π, calculate the radius, and draw!  No pre-calculation needed.

### Animation Control

```python
if i % 10 == 0:
    screen.update()
    time.sleep(0.2)
```

Updates screen every 10 points with a 0.2-second pause for smooth, watchable animation.

---

## 🎨 Visual Characteristics

- **Pattern Type:** Smooth, continuous petal curves
- **Symmetry:** Perfect radial symmetry
- **Appearance:** Organic, flowing, floral
- **Vibe:** Like a flower but made of math

---

## 🎛️ Customization Options

### Change Petal Count:

```python
k = 5   # 5 petals (odd number)
k = 7   # 7 petals (odd number)
k = 12  # 24 petals (even number → 2k)
```

### Adjust Smoothness:

```python
POINTS = 500   # Fewer points = slightly angular
POINTS = 2000  # More points = ultra-smooth (but slower)
```

### Resize the Pattern:

```python
scale = min(screen.window_width(), screen.window_height()) * 0.3  # Smaller
scale = min(screen.window_width(), screen.window_height()) * 0.48 # Larger
```

### Color Variations:

```python
pen.color("#ff1493")  # Deep pink
pen.color("#4169e1")  # Royal blue
pen.color("#ffd700")  # Gold
pen.color("#00ff7f")  # Spring green
```

### Background Changes:

```python
screen.bgcolor("white")    # Classic
screen.bgcolor("#1a1a1a")  # Dark gray
screen.bgcolor("#000033")  # Midnight blue
```

---

## 🐛 Common Issues

### Curve Looks Jagged
- **Problem:** Not enough points
- **Solution:** Increase `POINTS` to 1500 or 2000

### Pattern Too Small/Large
- **Problem:** Scale doesn't match screen size
- **Solution:** Adjust the scale multiplier (try 0.35 - 0.45)

### Drawing Too Fast
- **Problem:** Can't see the animation
- **Solution:** Update screen more frequently or increase `time.sleep()`

### Petals Overlap Weirdly
- **Problem:** k value too high for the scale
- **Solution:** Decrease k or increase screen size

---

## 🧪 Experiment Ideas

### Try These Values:

1. **Classic 5-Petal Rose:**
   ```python
   k = 5
   POINTS = 1000
   ```

2. **Dense Flower:**
   ```python
   k = 30  # 60 petals! 
   POINTS = 2000
   ```

3. **Simple 3-Petal:**
   ```python
   k = 3
   POINTS = 800
   ```

4. **Hypnotic 8-Petal:**
   ```python
   k = 4  # Even, so 8 petals
   POINTS = 1200
   ```

---

## 📐 The Math

The Rhodonea curve formula: 

```
r = cos(k × θ)  where θ goes from 0 to 2π
```

### Petal Rules:

- **If k is odd:** You get **k petals**
  - Example: k=7 → 7 petals
  
- **If k is even:** You get **2k petals**
  - Example: k=10 → 20 petals
  
- **If k is a fraction:** You get interesting multi-loop patterns
  - Example: k=1/2 → figure-eight pattern

---

## 🎯 Why 1000 Points?

More points = smoother curves, but also slower drawing. 1000 is the sweet spot where:
- Curves look smooth and continuous
- Animation isn't painfully slow
- The pattern is clearly visible

---

## 💡 Fun Facts

- First studied by Italian mathematician Guido Grandi around 1723
- Also called "rose curves" or "Grandi's roses"
- The same formula with `sin` instead of `cos` rotates the pattern
- Used in mechanical engineering for gear tooth profiles! 

---

## 📸 What You'll See

When you run the code: 
1. 900×900 black window opens
2. Red line starts drawing from a petal tip
3. Smoothly traces each petal in sequence
4. Animation shows the continuous flow
5. Final result: beautiful 40-petal rose

Runtime: ~100 seconds (with animation, totally worth it!)

---

## 🎨 Advanced Tricks

### Gradient Effect (Manual):
Draw multiple roses with decreasing scale and changing colors:

```python
colors = ["#ff0000", "#cc0000", "#990000", "#660000"]
scales = [0.45, 0.35, 0.25, 0.15]

for color, scale in zip(colors, scales):
    pen.color(color)
    # Draw rose with this scale
```

### Different Formula:
Try the sine version:

```python
r = math.sin(k * t)  # Instead of cos
```

This rotates the entire pattern! 

---

<div align="center">

**Want the geometric version instead?**

[→ Check out Maurer's Rose](Maurers-Rose)

</div>