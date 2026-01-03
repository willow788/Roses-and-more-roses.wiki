# 📐 Mathematics Behind Rose Curves

<div align="center">

**Don't worry, I'll make this painless!** 

*No advanced degree required* 😄

</div>

---

## 🌹 The Basic Formula

All rose curves are based on this beautiful polar equation:

```
r = cos(k × θ)
```

or alternatively:

```
r = sin(k × θ)
```

### Breaking It Down:

| Symbol | Name | What It Means |
|--------|------|---------------|
| `r` | Radius | Distance from the center (origin) |
| `θ` (theta) | Angle | Direction in radians (0 to 2π) |
| `k` | Petal Factor | Determines number of petals |

---

## 🎯 How Many Petals?

The number of petals depends on `k`:

| k value | Number of Petals | Example |
|---------|------------------|---------|
| k is **odd** | `k` petals | k=5 → 5 petals |
| k is **even** | `2k` petals | k=6 → 12 petals |
| k is a **fraction** | Complex patterns | k=1/2 → interesting loops |

### Examples in This Repo:

- **Maurer's Rose:** k=15 (odd) → **15 petals** (sort of...  it's complicated!)
- **Rhodonea Rose:** k=20 (even) → **40 petals**

---

## 🔄 Polar vs.  Cartesian Coordinates

Computers need Cartesian coordinates (x, y) to draw on screens, but our formula gives us polar coordinates (r, θ). 

### The Conversion:

```python
x = r × cos(θ)
y = r × sin(θ)
```

### In Code:

```python
theta = math.radians(angle)  # Convert degrees to radians
r = math.cos(k * theta)      # Rose curve formula

# Convert to Cartesian
x = scale * r * math.cos(theta)
y = scale * r * math.sin(theta)
```

The `scale` factor is just to make it fit nicely on your screen! 

---

## 🌟 Maurer's Rose:  The Twist

Maurer's Rose is a special variation discovered by Peter M. Maurer. Instead of drawing a continuous curve, it: 

1. Samples the rose curve at **regular angular intervals** (like every 71°)
2. Connects these points **in the order they're calculated**
3. Creates intricate geometric patterns

### The Formula:

```
For i = 0 to n: 
    θ = i × d  (where d is the step angle)
    r = cos(k × θ)
```

### Key Parameters: 

- `n` = number of points (361 in our code)
- `d` = step angle (71° in our code)
- `k` = petal factor (15 in our code)

The magic happens because 71° doesn't evenly divide 360°, creating those cool intersecting patterns!

---

## 🌺 Rhodonea Rose: The Classic

Named after the Greek word for rose ("rhodon"), this is the traditional rose curve. 

### The Approach:

1. Sweep `θ` continuously from 0 to 2π
2. Calculate `r` for each tiny step
3. Draw a smooth, continuous curve

### In Code:

```python
for i in range(POINTS):
    t = (2 * math.pi * i) / POINTS  # Sweep from 0 to 2π
    r = math.cos(k * t)
    
    # Convert and draw
    x = scale * r * math.cos(t)
    y = scale * r * math.sin(t)
```

More points = smoother curve.  We use 1000 points for silky-smooth petals!

---

## 📊 Visual Comparison

| Aspect | Maurer's Rose | Rhodonea Rose |
|--------|---------------|---------------|
| **Method** | Discrete sampling | Continuous tracing |
| **Visual** | Geometric star | Smooth petals |
| **Points** | 361 | 1000 |
| **Sampling** | 71° intervals | Even distribution |
| **Pattern** | Intersecting lines | Curved petals |

---

## 🎨 Why It Works

The cosine function oscillates between -1 and 1, which means:
- When `r` is positive → draw outward
- When `r` is negative → draw in the opposite direction (creating "inner" petals)
- The frequency of oscillation (controlled by `k`) determines petal count

---

## 🤔 Fun Facts

- Rose curves were first studied by **Guido Grandi** in 1723
- They're related to Lissajous curves and other parametric equations
- You can create 3D versions using spherical coordinates (maybe a future project?)
- The patterns have applications in antenna design and signal processing! 

---

## 📚 Want to Learn More?

Check out the **[Resources & Credits](Resources-and-Credits)** page for links to tutorials, papers, and interactive demos!

---

<div align="center">

**Next: Try customizing these formulas!**

[→ Go to Customization Guide](Customization-Guide)

</div>