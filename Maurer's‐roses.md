# 🌟 Maurer's Rose

<div align="center">

**The geometric pattern that looks like a spirograph on steroids**

*Discovered by Peter M. Maurer*

</div>

---

## 📋 Overview

Maurer's Rose creates stunning geometric patterns by sampling a rose curve at fixed angular intervals and connecting the dots in sequence. The result?  Beautiful intersecting lines that form intricate star-like patterns. 

---

## 🎯 The Code

```python
File: Python code/Maurer's Rose/maurer. py
Lines: 60
Color: #a20b4a (Pink-Red)
```

---

## ⚙️ Key Parameters

| Parameter | Value | What It Does |
|-----------|-------|--------------|
| `n` | 361 | Number of points to calculate |
| `step_angle` | 71° | Angular step between points |
| `k` | 15 | Petal factor (controls pattern complexity) |
| `scale` | 250 | Size multiplier to fit the screen |

---

## 🔧 How It Works

### Step 1: Calculate All Points First

```python
coords = []
for i in range(n):
    theta = math.radians(i * step_angle)
    r = math.cos(k * theta)
    
    x = scale * r * math.cos(theta)
    y = scale * r * math.sin(theta)
    coords.append((x, y))
```

**Why pre-calculate? ** Because we need to connect the points in the exact order they're calculated, not in a circular order.  This creates the intersecting pattern! 

### Step 2: Draw the Pattern

```python
for i, (x, y) in enumerate(coords):
    pen.goto(x, y)
    
    if i % 8 == 0:
        Screen.update()
        time.sleep(0.1)
```

The pen connects each point sequentially, and we update the screen every 8 points for a smooth animation.

---

## 🎨 Visual Characteristics

- **Pattern Type:** Geometric star with intersecting lines
- **Symmetry:** Radial symmetry based on k value
- **Appearance:** Angular, sharp, mechanical
- **Vibe:** Like a compass and ruler had a baby

---

## 🎛️ Customization Options

### Change the Number of Petals: 

```python
k = 7   # Try odd numbers for k petals
k = 10  # Try even numbers for 2k petals
```

### Adjust the Step Angle:

```python
step_angle = 89  # Larger angle = fewer intersections
step_angle = 45  # Smaller angle = denser pattern
```

### More Points for Complexity:

```python
n = 720  # Double the points for finer detail
```

### Color Schemes:

```python
pen.color("#00ff00")  # Matrix green
pen.color("#ffff00")  # Electric yellow
pen.color("#ff00ff")  # Hot pink
```

---

## 🐛 Common Issues

### Pattern Looks Incomplete
- **Problem:** Not enough points
- **Solution:** Increase `n` value

### Pattern Too Dense
- **Problem:** Step angle too small
- **Solution:** Increase `step_angle`

### Drawing Too Slow
- **Problem:** Animation delay too long
- **Solution:** Decrease `time.sleep()` value or update screen less frequently

### Pattern Doesn't Fit Screen
- **Problem:** Scale too large
- **Solution:** Decrease `scale` value

---

## 🧪 Experiment Ideas

### Try These Combinations:

1. **Classic Maurer:**
   - n=361, step_angle=71, k=15

2. **Dense Star:**
   - n=720, step_angle=45, k=9

3. **Simple Pentagon:**
   - n=180, step_angle=72, k=5

4. **Complex Web:**
   - n=1000, step_angle=89, k=21

---

## 📐 The Math

Maurer's Rose uses this approach:

```
For i from 0 to n: 
    θ = i × d (where d = step_angle)
    r = cos(k × θ)
    Plot point (r, θ) in Cartesian coordinates
    Connect to previous point
```

The key insight: **71° doesn't divide evenly into 360°**, so the pattern keeps spiraling around, creating intersections!

---

## 💡 Fun Facts

- Peter M. Maurer published this in 1987
- The pattern is deterministic but appears complex
- Different (n, d, k) combinations create vastly different designs
- Used in digital art and pattern generation

---

## 📸 What You'll See

When you run the code, you'll see: 
1. Black background appears
2. Pink-red lines start drawing from the center
3. Pattern gradually builds up with intersections
4. Animation shows the drawing process
5. Final result: intricate geometric rose pattern

Runtime: ~45 seconds (with animation delays)

---

<div align="center">

**Want to see the smooth petal version? **

[→ Check out Rhodonea Rose](Rhodonea-Rose)

</div>