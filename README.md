# Astraeus-Solar-Fuel
Our project, Astraeus Solar Fuel, partners with ESA/ClearSpace-1 to collect space debris. We use solar concentrator mirror arrays to melt debris into reusable fuel via plasma gasification. This creates a self-sustainable energy source for LEO satellites. Our prototype is an interactive Python GUI game for all ages.

import tkinter as tk
import math, random, sys, time
from PIL import Image, ImageTk

# Create window
window = tk.Tk()
window.title("Astraeus Solar Fuel Game!")
window.geometry("800x600")

bgimage = Image.open("Galaxy BG.jpeg")
bgphoto = ImageTk.PhotoImage(bgimage)

WIDTH = 800
HEIGHT = 600
canvas = tk.Canvas(window, width=WIDTH, height=HEIGHT, bg="black")
canvas.pack()

#background image
canvas.create_image(0, 0, image=bgphoto, anchor="nw")

#variables
num_debris = 40
fuel = 0
orbital_decay = 0
target_fuel = 1000
debris = []
collected_debris = []
game_running = True
stability = 0
sun_percent = 0
chamber_heat = 0

object_frame = [200, 350, 780, 550] # x1, y1, x2, y2 for the rectangle where debris cannot spawn

sun_x, sun_y = 50, 50
sun_r = 100
rays = []
ray_outer = sun_r + 40

mirror_x, mirror_y = 300, 400
mirror_r = 60
mirror_rotation = -45

fuel_text = canvas.create_text(700, 520, text="Fuel: 0", fill="white", font=("Arial", 14))
debris_text = canvas.create_text(700, 540, text=f"Debris Left: {num_debris}", fill="white", font=("Arial", 14))
sunpercentage_text = canvas.create_text(300, 470, text="", fill="white", font=("Arial", 14))

top_frame = tk.Frame(window, bg="white")
bottom_frame = tk.Frame(window, bg="white")

def print_coords(event):
  print(f"Mouse clicked at ({event.x}, {event.y})")

def update_hud():
  canvas.itemconfig(fuel_text, text=f"Fuel: {fuel}")
  canvas.itemconfig(debris_text, text=f"Debris Left: {len(debris)}")

def focus_sunlight(event):
  global sun_percent, sunpercentage_text
  if fuel >= 10:
    growth = 5  # how much bigger
    max_growth = 75  # max growth
    for ray in rays:
      ray_id, angle, ray_outer, current_growth = ray
      rad1 = math.radians(angle)
      rad2 = math.radians(angle + 15)
     
      # new outer radius
      new_growth = min(current_growth + growth, max_growth)
      base_outer = ray_outer + new_growth
      ray[3] = new_growth
      x1 = sun_x + (sun_r-10) * math.cos(rad1)
      y1 = sun_y + (sun_r-10) * math.sin(rad1)
      x2 = sun_x + base_outer * math.cos(rad1)          
      y2 = sun_y + base_outer * math.sin(rad1)
      x3 = sun_x + base_outer * math.cos(rad2)
      y3 = sun_y + base_outer * math.sin(rad2)
      x4 = sun_x + sun_r * math.cos(rad2)
      y4 = sun_y + sun_r * math.sin(rad2)
      
      # update polygon coordinates
      canvas.coords(ray_id, x1, y1, x2, y2, x3, y3, x4, y4)
      
    sun_percent = min(sun_percent + 7, 100)
    canvas.itemconfig(sunpercentage_text, text=f"Energy: {sun_percent}%")
  
    if sun_percent >= 80:
      canvas.itemconfig(heat_text, text="Click CHAMBER to heat debris")

def heat_debris(event):
  global plasma_chamber, chamber_heat
  if sun_percent >= 80 and fuel >= 10:
    chamber_heat = min(chamber_heat + 6, 100)

    chamber_color = canvas.itemcget(plasma_chamber, "fill")
    chamber_color = [
      hex(min(int(chamber_color[1:3], 16)+7, 255))[2:], 
      hex(max(int(chamber_color[3:5], 16)-3, 0))[2:], 
      hex(max(int(chamber_color[5:], 16)-15, 0))[2:]]
    for i in range(3):
      if len(chamber_color[i]) == 1:
        chamber_color[i] = "0" + chamber_color[i]
        
    chamber_color = "#" + "".join(chamber_color)
    canvas.itemconfig(plasma_chamber, fill=chamber_color, outline=chamber_color)
    canvas.itemconfig(heat_text, text=f"Heat: {chamber_heat}%")

def stabilize_orbit(event):
  global fuel, stability, fuel_tank
  if not game_running:
    return
  if fuel >= 10:
    fuel -= 10
    stability = min(100, stability + 10)
    canvas.itemconfig(fuel_text, text=f"Fuel: {fuel}", fill = "cyan")
  else:
    canvas.create_text(700, 560, text = "Not enough fuel!", fill ="red")
    canvas.itemconfig(fuel_text, text="Not enough fuel!", fill="white")

#remove debris   
def on_click(event,item):
  global fuel, debris, game_running, canvas, msg_label
  if not game_running:
    return
  if canvas.coords(item):
    new_x = random.randint(400, 550)
    new_y = random.randint(450, 490)
    canvas.delete(item)
    debris.remove(item)

    new_debris = canvas.create_oval(new_x, new_y, new_x+10, new_y+10, fill="gray", outline = "gray")
    collected_debris.append(new_debris)
    fuel+=1
    print("collected debris",item,"fuel:",fuel)
    msg_label.config(text=f"Collected debris (+1 fuel)")
  update_hud()

  if fuel >= 10:
    canvas.itemconfig(sunpercentage_text, text = "Click SUN to charge")

fuel_label = tk.Label(top_frame, text=f"Fuel: {fuel}", font=("Arial", 12), bg="white")
fuel_label.pack(side="right", padx=8)
stab_label = tk.Label(top_frame, text=f"Stability: {int(stability)}", font=("Arial", 12))
stab_label.pack(side="left", padx=8)
debris_label = tk.Label(top_frame, text="Debris left: 0", font=("Arial", 12))
debris_label.pack(side="left", padx=8)
msg_label = tk.Label(window, text="", font=("Arial", 12))
msg_label.pack(side="bottom", pady=6)

#creating debris
for i in range(num_debris):
  while True:
    x = random.randint(0, WIDTH-10)
    y = random.randint(0, HEIGHT-10)
    
    if math.hypot(x - sun_x, y - sun_y) <= sun_r+100:
        continue

    if object_frame[0] <= x <= object_frame[2] and object_frame[1] <= y <= object_frame[3]:
        continue
      
    break
    
  item = canvas.create_oval(x, y, x+10, y+10, fill="gray", outline = "gray")
  debris.append(item)
  canvas.tag_bind(item, '<ButtonPress-1>', lambda event, debrisitem=item: on_click(event, debrisitem))

#create buttons
# SUN
sun_button = canvas.create_oval(sun_x-sun_r, sun_y-sun_r, sun_x+sun_r, sun_y+sun_r, 
                                fill="#ffdd00", outline = "#ffdd00", tags="sun_button")
canvas.tag_bind(sun_button, '<ButtonPress-1>', focus_sunlight)

large_ray = True
for angle in range(0, 360, 20):
  rad1 = math.radians(angle)
  rad2 = math.radians(angle + 15)

  x1 = sun_x + (sun_r-10) * math.cos(rad1)
  y1 = sun_y + (sun_r-10) * math.sin(rad1)
  x2 = sun_x + ray_outer * math.cos(rad1)
  y2 = sun_y + ray_outer * math.sin(rad1)
  x3 = sun_x + ray_outer * math.cos(rad2)
  y3 = sun_y + ray_outer * math.sin(rad2)
  x4 = sun_x + sun_r * math.cos(rad2)
  y4 = sun_y + sun_r * math.sin(rad2)

  ray_id = canvas.create_polygon(x1, y1, x2, y2, x3, y3, x4, y4,
                        fill="#ffdd00", outline="")
  rays.append([ray_id, angle, ray_outer, 0])
  if large_ray:
    ray_outer -= 7
  else:
    ray_outer += 7
  large_ray = not large_ray

# MIRROR
mirror = canvas.create_arc(
  mirror_x - mirror_r, mirror_y - mirror_r,
  mirror_x + mirror_r, mirror_y + mirror_r,
  start=270+mirror_rotation, extent=180,
  fill="silver", outline = "silver", width=2)

triangle_width = mirror_r-20
cosx = math.cos(math.radians(mirror_rotation))
sinx = math.sin(math.radians(mirror_rotation))
tricoords = [
  (mirror_r-10)*cosx + mirror_x, (mirror_r-10)*sinx + mirror_y,
  (mirror_r-10)*(-cosx) + mirror_x, (mirror_r-10)*(-sinx) + mirror_y,
  triangle_width*(-cosx) + mirror_x, triangle_width*sinx + mirror_y
]
reciever = canvas.create_polygon(tricoords, fill="gray", outline="gray")
canvas.create_rectangle(340, 430, 420, 440, fill="silver", outline="silver")

#MOVING THE DEBRIS
def merge_debris(event):
  global collected_debris, targetx, targety, chamber_heat, fuel, game_running
  if chamber_heat == 0:
    return
  if chamber_heat >= 80:
    targetx, targety = 600, 400
    for item in collected_debris:
      canvas.coords(item, targetx, targety, targetx+10, targety+10)
    for item in collected_debris:
      canvas.delete(item)
    collected_debris.clear()
    canvas.itemconfig(heat_text, text="")  
    merged_debris = canvas.create_oval(targetx, targety, targetx+40, targety+40, fill="gray", outline="gray")
    debris.append(merged_debris)
    
    if num_debris <= 5 or fuel >= 35:
      print('endgame')
      game_running = False
      end_text = canvas.create_text(WIDTH // 2, HEIGHT // 2, 
                  text="Congratulations! \n You've successfully collected all the debris \n and stabilized the orbit!", 
                    fill="white", font=("Arial", 16, "bold"), justify="center")
    
    fuel = 0
    chamber_heat = 0
    canvas.itemconfig(plasma_chamber, fill="#97b2e8", outline="#97b2e8")
    
#MANUAL
def generate_manual(event):
  global manual_button, manual_button_text, manual_window, manual_text
  manual_window = tk.Tk()
  
  manual_window.title("SolarFuel Systems Manual")
  manual_window.geometry("450x300")
  manual_window.resizable(False, False)
  
  manual_text = "Manual: \n1. Collect debris by clicking on them \n2. Focus sunlight on debris to heat them up \n3. Collect gaseous fuel from heated debris \n4. Use fuel to stabilize orbit"
  
  label = tk.Label(manual_window, text=manual_text, justify=tk.LEFT,padx=10, pady=10)
  label.pack(padx=10, pady=10, expand=True, fill='both')
  
  exit_button = tk.Button(manual_window,text="Close Manual",command=manual_window.destroy)
  exit_button.pack(pady=10)

#manual_button = canvas.create_rectangle(50, 50, 50, 50, fill="white", outline="black")
manual_button = canvas.create_rectangle(650, 30, 730, 55, fill="#8888AA")
manual_button_text = canvas.create_text(690, 42, text="MANUAL",fill="white",font=("Arial", 10, "bold")
)
canvas.tag_bind(manual_button, '<ButtonPress-1>',generate_manual)
canvas.tag_bind(manual_button_text, '<ButtonPress-1>', generate_manual)

# PLASMA CHAMBER
plasma_chamber = canvas.create_rectangle(WIDTH - 400, HEIGHT - 300, WIDTH - 250, HEIGHT - 100,
                                         fill="#97b2e8", outline = "#97b2e8", tags="plasma_chamber")
canvas.tag_bind(plasma_chamber, '<ButtonPress-1>', heat_debris)

heat_text = canvas.create_text(470, 275, text = "", 
                               fill="white", font=("Arial", 14), justify="center")

box = canvas.create_rectangle(600, 300, 700, 500, outline="black", width=2, tags = "metal")
  
#MELTING DEBRIS
melting_button = canvas.create_rectangle(WIDTH - 170, HEIGHT - 50, WIDTH - 20, HEIGHT - 25, fill="#8888AA")
melting_button_text = canvas.create_text(WIDTH - 100, HEIGHT - 40, text="MELT DEBRIS",fill="white",font=("Arial", 10, "bold")
)
canvas.tag_bind(melting_button, '<ButtonPress-1>',merge_debris)

canvas.bind("<Button-1>", print_coords)
window.mainloop()



"""
1. collect debris
2. focus sunlight
3. heat debris
4. collect gaseous fuel

"""
