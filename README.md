import turtle
import time
import math

# Screen setup
screen = turtle.Screen()
screen.bgcolor("white")

t = turtle.Turtle()
t.hideturtle()
t.speed(0)

# Function to draw a circle
def draw_circle(x, y, radius, color):
    t.penup()
    t.goto(x, y - radius)
    t.pendown()
    t.color(color)
    t.begin_fill()
    t.circle(radius)
    t.end_fill()

# Plate
def draw_plate():
    draw_circle(0, -50, 200, "lightgrey")
    draw_circle(0, -50, 150, "white")

# Mochinut (8 balls in a ring)
def draw_mochinut(cx, cy, color):
    balls = []
    ring_radius = 40

    for i in range(8):
        angle = math.radians(i * 45)
        x = cx + ring_radius * math.cos(angle)
        y = cy + ring_radius * math.sin(angle)

        draw_circle(x, y, 20, color)
        balls.append((x, y))

    return balls

# Pocky
def draw_pocky(x, y):
    t.penup()
    t.goto(x, y)
    t.pendown()
    t.color("burlywood")
    t.begin_fill()
    for _ in range(2):
        t.forward(80)
        t.left(90)
        t.forward(10)
        t.left(90)
    t.end_fill()
    return x, y

# Matcha crumbs
def draw_crumbs(x, y):
    for i in range(10):
        draw_circle(x + i * 5, y + (i % 2) * 5, 3, "darkgreen")

# Thai tea waffle
def draw_waffle(x, y):
    t.penup()
    t.goto(x, y)
    t.pendown()
    t.color("wheat")
    t.begin_fill()
    for _ in range(4):
        t.forward(40)
        t.left(90)
    t.end_fill()

    t.color("saddlebrown")
    for i in range(3):
        t.penup()
        t.goto(x, y + 10 + i * 10)
        t.pendown()
        t.forward(40)

    t.left(90)
    for i in range(3):
        t.penup()
        t.goto(x + 10 + i * 10, y)
        t.pendown()
        t.forward(40)
    t.right(90)

# Erase helpers
def erase_rectangle(x, y, w, h):
    t.penup()
    t.goto(x, y)
    t.pendown()
    t.color("white")
    t.begin_fill()
    for _ in range(2):
        t.forward(w)
        t.left(90)
        t.forward(h)
        t.left(90)
    t.end_fill()

def erase_circle(x, y, r):
    draw_circle(x, y, r, "white")

# --- DRAW SCENE ---
draw_plate()

# Chocolate mochinut
chocolate_balls = draw_mochinut(-120, 30, "sienna")
pocky_pos = draw_pocky(-155, 65)

# Matcha
draw_mochinut(0, 90, "darkolivegreen")
draw_crumbs(-10, 115)

# Thai tea
draw_mochinut(120, 30, "chocolate")
draw_waffle(105, 65)

# --- ANIMATION ---
time.sleep(0.6)

# Pocky disappears
erase_rectangle(pocky_pos[0], pocky_pos[1], 80, 10)

# Mochinut balls disappear one by one
for ball in chocolate_balls:
    time.sleep(0.3)
    erase_circle(ball[0], ball[1], 20)

turtle.done()
