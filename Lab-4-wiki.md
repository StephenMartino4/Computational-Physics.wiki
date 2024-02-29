Lab 4 wiki
## Goal
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.
## Overview
## Background
## Function Warm Up
This part of the lab has to do with using functions and passing in arrays
```python
# your function here
def grade(grades, weights):
  '''This function takes in an array of grades and weights and calculates and returns the weighted final average'''
  final = 0
  for i in range(len(grades)):
    final = final + grades[i]*weights[i]
  return final
```
## Projectile Motion
This part of the lab sees us applying the Euler method to 2d projectile motion.
```python
# enter the mass, radius of cannon ball
m = 10 # what is a good value for the mass of a cannon ball
r = 0.1 #radius of cannon ball

# enter acceleration
g = 9.8

# enter initial conditions
theta0_deg = 30 # degrees
theta0 = np.radians(theta0_deg)
y0 = 100
x0 = 0

# determine the initial x and y velocities
v0 = 100#np.sqrt(2*m*(-g))
v0x = v0*np.cos(theta0)
v0y = v0*np.sin(theta0)

# enter time step dt
dt = 0.2
```
```python
# write your function to calculate the vertical acceleration
def accel_y(vy, B2, m):
  g = 9.8
  if vy<0:
    a = -g+(B2/m)*vy**2
  else:
    a = -g-(B2/m)*vy**2
  return a
```
## Calculate
This part of the lab has to do with computing the Euler solution for position and velocity
```python
def calculate(x0,y0,v0x,v0y,dt,B2,m):
  vx = [v0x]
  vy = [v0y]
  x = [x0]
  y = [y0]
  t = [0]
  i=1
  while (y[i-1]>=0):
    t.append(t[i-1]+dt)
    x.append(x[i-1] + vx[i-1]*dt)
    vx.append(vx[i-1] + accel_x(vx[i-1],B2)*dt)
    y.append(y[i-1] + vy[i-1]*dt)
    vy.append(vy[i-1] + accel_y(vy[i-1],B2,m)*dt)
    i=i+1
  return t, x, y, vx, vy
```
## Plotting Results
This part of the lab shows how we plot the projectiles in order to visualize their trajectory in 2D
```python
# plot your results
plt.figure(figsize = (10,10))

plt.subplot(2,2,1)
plt.plot(t, x)
plt.title("X position vs Time")
plt.xlabel("time(s)")
plt.ylabel("Position(m)")

plt.subplot(2,2,2)
plt.plot(t,y)
plt.title("Y position vs Time")
plt.xlabel("time(s)")
plt.ylabel("Position(m)")

plt.subplot(2,2,3)
plt.plot(t,vx)
plt.title("X velocity vs Time")
plt.xlabel("time(s)")
plt.ylabel("Velocity(m/s)")

plt.subplot(2,2,4)
plt.plot(t,vy)
plt.title("Y velocity vs Time")
plt.xlabel("time(s)")
plt.ylabel("Velocity(m/s)")
```
## Exploring Range
This part allows us to have a range of angles to see different trajectories
```python
theta0_deg = np.arange(15,90,15)
plt.figure(figsize = (10,10))
for j in theta0_deg:
  v0 = 150
  thetaRadians = np.radians(j)
  v0x = v0 * np.cos(thetaRadians)
  v0y = v0 * np.sin(thetaRadians)
  t,x,y,vx,vy = calculate(x0,y0,v0x,v0y,dt,myB2,m)
  plt.plot(x,y,label=r"$\theta$"+f" = {thetaRadians:.2f} radians")

  plt.plot(np.linspace(-10,50,100),np.linspace(100,100,100),'k-',alpha=0.5)
  plt.plot(np.linspace(50,50,100),np.linspace(-10,100,100),'k-',alpha=0.5)
  plt.fill_between([-10,50],-10,100,color='lightgrey')
  plt.xlim(-5,200)
  plt.ylim(0,550)
  plt.legend()
  plt.title("Y vs X for different starting angles")
  plt.xlabel("X(m)")
  plt.ylabel("Y(m)")
```
## Important Plots/Figures
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/0d376074-08f3-4b3d-b59e-27a371f84e56)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/d56a75a8-65dd-456f-b4b3-0661739c892b)
