Lab 6 wiki
## Goal
The goal of this lab is to model the motion of a planet orbiting a star. We will start by modeling the Earth's motion around the Sun, but we write the code in such a way that it can be easily adapted to model other 2-body systems.
## Overview
## Background
In class, we reviewed the units that we will use in the lab, namely our distances will be in Astronomical Units (AU, where 1 AU is the mean distance between the Earth and Sun), and our time will be measured in years.

We will assume that the Sun is fixed at a central position, and the Earth revolves around it.
## Initialize Function
We will use this function to initialize arrays for position and velocity in 2D
```python
# write your initialize function here
def initialize(x0,y0,v0x,v0y,tmax,dt):
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  x = np.zeros(nsteps)
  y = np.zeros(nsteps)
  vy = np.zeros(nsteps)
  vx = np.zeros(nsteps)
  x[0] = x0
  y[0] = y0
  vx[0] = v0x
  vy[0] = v0y
  return time, x, y, vx, vy
```
## Distance Function
We use this to calculate the distance between the Earth and Sun
```python
# write your distance function here
def distance(x,y):
  r = np.sqrt(x**2 + y**2)
  return r
```
## Calculate Function
This function calculates the time, position, and velocity arrays with and without cromer
```python
# write your calculate function
def calculate(time,x,y,vx,vy,dt,cromer):
  for i in range(1,len(time)):
    rse = distance(x[i-1],y[i-1])
    vx[i] = vx[i-1]-((4*np.pi**2)/rse**3)*x[i-1]*dt
    vy[i] = vy[i-1]-((4*np.pi**2)/rse**3)*y[i-1]*dt
    if cromer == True:
      x[i] = x[i-1]+vx[i]*dt
      y[i] = y[i-1]+vy[i]*dt
    else:
      x[i] = x[i-1]+vx[i-1]*dt
      y[i] = y[i-1]+vy[i-1]*dt
    time[i] = time[i-1]+dt
  return time, x, y, vx, vy
```
## Make Plots
This function plots the data that we have
```python
# write your make_plots function here
def make_plots(time, x, y, vx, vy):
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.subplot(1,3,1)
  plt.scatter(x,y,c=time,s=5)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')
  plt.title("Position vs Time")
  plt.xlabel("Time(yr)")
  plt.ylabel("Position(AU)")


  plt.subplot(1,3,2)
  # show x vs time
  r = np.sqrt(x**2+y**2)
  plt.scatter(time,x,s=5,label="x vs time")
  plt.scatter(time,y,s=5,label="y vs time")
  plt.scatter(time,r,s=5,label="r vs time")
  plt.title("Distance vs Time")
  plt.xlabel("Time(yr)")
  plt.ylabel("Distance(AU)")
  plt.legend()

  plt.subplot(1,3,3)
  v = np.sqrt(vx**2+vy**2)
  plt.scatter(time,vx,s=5,label="vx vs time")
  plt.scatter(time,vy,s=5,label="vy vs time")
  plt.scatter(time,v,s=5,label="v vs time")
  plt.title("Velocity vs Time")
  plt.xlabel("Time(yr)")
  plt.ylabel("Velocity(AU/yr)")
  plt.legend()
```
## Main Function
This calls on functions, sending them parameters.
```python
# write your main function here
def main(x0,y0,v0x,v0y,tmax,dt,cromer):
  time,x,y,vx,vy = initialize(x0,y0,v0x,v0y,tmax,dt)
  time,x,y,vx,vy = calculate(time,x,y,vx,vy,dt,cromer=cromer)
  make_plots(time,x,y,vx,vy)
  return time,x,y,vx,vy
```
## Run the Program
Initialize values and call the main function
```python
x0 =  1# initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi # initial y velocity in AU/yr
tmax = 1 # time in years
dt = 0.002 # time step in years
cromer = True

# call main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```
## Modifying the Initial Velocity
This hypothesizes if the Earth's velocity suddenly increased and then suddenly decreased.
```python
# write your code here to increase the initial velocity by one

x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi+1 # initial y velocity in AU/yr
tmax = 1.9# time in years
dt = 0.002# time step in years
cromer = True

# call main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```
 ```python
# write code to decrease initial velocity by one
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y = 2*np.pi-1 # initial y velocity in AU/yr
tmax = 0.7 # time in years
dt = 0.002 # time step in years
cromer = True

# call main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```
## Stability of the Orbital Model
We now are adjusting the tmax to increase it to 2, 3, and 4 years.
```python
x0 = 1 # initial x position in AU
y0 =  0# initial y position in AU
v0x =  0# initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 2# time in years
dt = 0.01# time step in years
cromer = True

# call main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
tmax = 3# time in years
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
tmax = 4# time in years
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```
## Euler vs Euler Cromer
This compares and contrasts the basic Euler method vs the Euler Cromer method.
```python
x0 = 1 # initial x position in AU
y0 = 0 # initial y position in AU
v0x = 0 # initial x velocity in AU/yr
v0y =  2*np.pi# initial y velocity in AU/yr
tmax = 4# time in years
dt = 0.01# time step in years
cromer = False

# call main
time,x,y,vx,vy = main(x0,y0,v0x,v0y,tmax,dt,cromer=cromer)
```
## Adapt your Model
We now model a new planet (Mars).
```python
#Mars
x0_mars = 1
y0_mars = 0
rsm = 1.52 #AU
T_mars = 1.88 #years
vy_mars = (2*np.pi*rsm)/T_mars
vx_mars = 0
tmax_mars = 0.65
dt_mars = 0.01
cromer = True

time,x,y,vx,vy = main(x0_mars,y0_mars,vx_mars,vy_mars,tmax_mars,dt_mars,cromer=cromer)
```
## Important Plots/Figures
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/5e6edbb9-d8b3-4c61-a991-6e1b26bfb10d)
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/c1770132-2d6b-4f1c-9765-52e524f88445)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/46add7ef-0edf-42e5-bf38-b0d90e5aee18)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/22d61e20-8e58-4fbd-83b4-c89aa508656b)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/2bd4c2f2-f1ef-4224-b981-f63551d230cc)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/348fbbc8-a3f2-499b-9b3d-b45f11fe5177)

