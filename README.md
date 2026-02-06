# 1-Mustaqil-ish
turtle kodlari
import turtle
import math

t = turtle.Turtle()
t.speed(0)
t.width(2)
t.hideturtle()
turtle.bgcolor("black")

def yurak(rang):
    t.color(rang)
    t.begin_fill()
    for x in range(0, 360):
        rad = math.radians(x)
        # Matematik yurak formulasi
        x_val = 16 * math.sin(rad)**3
        y_val = (13 * math.cos(rad)
                 - 5 * math.cos(2 * rad)
                 - 2 * math.cos(3 * rad)
                 - math.cos(4 * rad))
        t.goto(x_val * 10, y_val * 10)
    t.end_fill()

t.penup()
t.goto(0, 0)
t.pendown()

ranglar = ["red", "deeppink", "hotpink", "magenta"]

for r in ranglar:
    t.clear()
    yurak(r)

turtle.done()
