Lab 5 wiki
## Goal
In the first part of this week's lab, we will collect data for the position of a mass oscillating on a spring as a function of time.
## Overview
## Background
The general solution to describe the motion of a mass oscillating on a spring is
x(t)=Acos(ωt−ϕ)
## Collecting Data
![IMG_2240](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/0e2b0da1-2242-45c6-8d6d-b4956a19c343)
We gathered a ring stand and a spring. We hung the spring from the stand over the edge of the table, attaching a 100 gram weight to the spring. We put the motion sensor on the floor directly below the weight. The sensor was connected to the laptop via bluetooth. By pulling on the spring, we could begin the data collection into the software that generated a graph and CSV for us.
## Upload data into Colab
We upload our csv from the sensor into the colab notebook
```python
# upload your data
from google.colab import files
uploaded = files.upload()
for fn in uploaded.keys():
  print('User uploaded file "{name}" with length {length} bytes'.format(
      name = fn, length =len(uploaded[fn])))
```
## Visualize Data
We will plot the data to see position vs time
```python
# code to plot your position vs time data here
plt.figure(figsize= (10,10))
plt.subplot(2,1,1)
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
plt.plot(time,position,color='orange')
plt.title("Time vs Position")
plt.subplot(2,1,2)
plt.plot(time,new_position)
plt.xlabel("Time(s)")
plt.ylabel("Mean Position(m)")
plt.title("Time vs Position")
```
Analytic Solution
```python
# enter your code to plot your data and analytic solution
# be sure to use your function
plt.figure(figsize = (15,6))
myPos = calc_position(A, omega, 0.35, time)
plt.scatter(time,myPos,5,color = 'blue',label="Experimental")
plt.plot(time,new_position,color = 'red',label="Analytical")
plt.legend()
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
plt.title("Time vs Position")
```
## Important Plots/Figures
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/0a9852ba-4841-4dc1-96af-6719d6ee1563)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/bf62ed5a-c272-4eef-8b3e-2bb4e0e050a0)

## Part 2
## Calculate Acceleration
We define a function to return acceleration
```python
# acceleration function here
# write the multi-line comment at the beginning
def acceleration(k,m,dx):
  """
  description:
  This function calculates the acceleration using hooke's law
  parameters:
  k (spring constant), m (mass), dx (change in x)
  return:
  acceleration
  """
  # your code here
  a = (-k/m)*dx
  return a
```
## Create and Initialize Arrays
Initialize time, position, and velocity arrays
```python
# write your initialize function
# be sure to include your multi-line comment string

def initialize(x0,v0,tmax,dt):
  """
  description:
  initializes arrays for time, pos, and vel
  parameters:
  x0 (initial pos), v0 (initial vel), tmax (max time), dt (time step)
  return:
  time, position, and velocity arrays
  """
  nsteps = int(tmax/dt)
  time = np.zeros(nsteps)
  position = np.zeros(nsteps)
  velocity = np.zeros(nsteps)
  position[0] = x0
  velocity[0] = v0
  return time, position, velocity
```
## Calculate Euler
We use the initialized arrays to calculate the time, position, and velocity arrays at each step
```python
# write your calculate function here
def calculate(time,pos,vel,A,k,m,dt):
  """
  description:
  calculates using euler the time, pos, and vel arrays
  parameters:
  time, pos, vel, A (amplitude), k (spring constant), m (mass), dt (time step)
  return:
  time, pos, and vel arrays
  """
  omega = np.sqrt(k/m)
  phi = 0.35
  for i in range(1,len(time)):
    vel[i] = vel[i-1]+acceleration(k,m,pos[i-1])*dt
    pos[i] = pos[i-1]+vel[i-1]*dt
    time[i] = time[i-1]+dt
  # your code here
  return time, pos, vel
```
## Main Program
This program calls all the functions. This is where the values are initialized and sent to each function.
```python
# define the values for the initial position and velocity
# use the values you determined from Part 1
x0 = 0.10333099841321168
vx0 = 0.1823030394026927

# set the amplitude, mass and spring constant to the values from Part 1
A = 0.11
m = 0.1
k = 2.3360010416779544
phi = 0.35
# Enter the period you determined from Part 1
T = 1.3
# set the time step to a small fraction of the period
dt = T/100

# set tmax to 5x the period
tmax = T*5


# call initialize
t, pos, vel = initialize(x0,vx0,tmax,dt)


# call calculate
time, position, velocity = calculate(t, pos, vel, A, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
plt.figure(figsize = (8,6))
plt.plot(time, position)



# overplot your analytic solution from Part 1
omega = (2*np.pi)/T
print(omega)
analytical = calculate_position(A,omega,phi,time)
plt.plot(time,analytical)
plt.title("Position vs Time")
plt.xlabel("Time(s)")
plt.ylabel("Position(m)")
```
## Conservation of Energy
This part deals with the energy being conserved with the Euler method
```python
# Your plot of energy vs time here
E = 0.5*m*vel**2+0.5*k*pos**2
plt.plot(time,E)
plt.title("Energy vs Time")
plt.xlabel("Time(s)")
```
## Euler Cromer Method
This fascinating method details how we can conserve energy and keep a consistent amplitude
```python
# your euler_cromer_calculate
def euler_cromer_calculate(time,pos,vel,A,k,m,dt):
  """
  description:
  calculates using euler-cromer the time, pos, and vel arrays
  parameters:
  time, pos, vel, A (amplitude), k (spring constant), m (mass), dt (time step)
  return:
  time, pos, and vel arrays
  """
  for i in range(1,len(time)):
    vel[i] = vel[i-1]+acceleration(k,m,pos[i-1])*dt
    pos[i] = pos[i-1]+vel[i]*dt
    time[i] = time[i-1]+dt
  return time, pos, vel
```
## Important plots/figures
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/5d071ac6-53e1-43eb-9dfe-b8ac8a22cd7b)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/ce2962cd-02ae-4f47-82d0-a406b12eb310)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/3a653c19-5262-4fe2-bed6-a534c5dbcd8d)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/8a7f6e8d-2a82-4e8f-bc29-2c546f8bf634)
