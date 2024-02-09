Lab 3 Wiki
## Goal
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.
## Overview
## Background
An ordinary differential equation is a differential equation that is only dependent on one single independent variable.

A Taylor expansion of a function is an infinite sum of terms that are expressed in terms of the function's derivatives at a single point. Taylor expansions are important because they can be used to calculate the value of an entire function at every point.

The Euler Method is a numerical technique used to approximate the solution to ordinary differential equations. It is based on the idea of approximating the derivative of a function at a given point using a finite difference approximation. The Euler Method is useful for approximating solutions to differential equations because it provides a simple and computationally efficient approach to solving ODEs numerically. It allows us to approximate solutions even for complex differential equations where analytical solutions may not be feasible.
## This Lab
In this lab, we apply the Euler Method to approximate how the number of Uranium atoms declines as a function of time. While it's possible to solve the decay equation analytically, using the Euler Method offers a practical way to introduce numerical methods and explore the impact of different numerical choices on the accuracy of our results.

The time step in the Euler Method plays a crucial role in determining the accuracy of the numerical approximation. A smaller time step typically leads to a more accurate result but requires more computational effort (more points on graph). Conversely, a larger time step may result in faster computations but may sacrifice accuracy. To illustrate the effect of the time step on accuracy, we generated a graph that demonstrates how different time step sizes affect the accuracy of our results. This graph allows us to visualize the trade-off between computational efficiency and accuracy in the Euler Method.
## Function Warm Up
This part of the lab gave us a refresher on writing functions in one cell, and calling it in another cell.
```python
# your function here
def meanSTD(myarray):
  '''This function takes in an array and returns the mean and std of the array'''
  mean = np.mean(myarray)
  std = np.std(myarray)
  return mean, std
```
## Radioactive Decay
This part of the lab got us into the Euler method. We did all the derivations to show how we can get into the code and plots. We initialize the data in a function below.
```python
# write function initialize here
def initialize(N0, tau, tmax, dt):
  '''This function initializes the euler method formula and takes in a few variables from the euler method and returns two arrays from time and the surviving nuclei'''
  nsteps = int(tmax/dt)
  t = np.zeros(nsteps)
  n_nuclei = np.zeros(nsteps)
  n_nuclei[0] = N0
  return t, n_nuclei
```
## Implementing Euler Data
This part of the lab got us into a function that calculates 2 arrays based on specific time steps that are one of the parameters.
```python
# write your calculate function here
def calculate(t, n_nuclei, dt, tau):
  '''This function implements the euler method by looping through an array and returning 2 arrays based on the inputs given'''
  for i in range(1,len(t)):
    n_nuclei[i] = n_nuclei[i-1] - n_nuclei[i-1]/tau * dt
    t[i] = t[i-1] + dt
  return t, n_nuclei
```
## Visualizing Results
This part of the lab has to do with plotting our Euler method calculations with different time steps.
```python
# plot the number of nuclei versus time using black squares
plt.figure()
plt.plot(t, n_nuclei, c = "black", marker = "s", markersize = 4)
plt.title("Plot of Nuclei vs time")
plt.xlabel("Time(s)")
plt.ylabel("Nuclei")
# plot the analytic solution using a solid red line
tline = np.linspace(0, tmax, 100)
yfit = N0*np.exp(-tline/tau)
plt.plot(tline, yfit, c = "red")
``` 
## Important Plots/Figures
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/9515d752-1791-4787-920b-fc0eccae2f83)
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/5d399064-7dcd-4d85-8930-045adc4cacd5)

## Wiki From Lecture 2/7
The Euler Method is particularly useful because it provides a straightforward and computationally efficient approach to solving ODEs numerically. It is widely used in various fields such as physics, engineering, and computer science for modeling dynamic systems and solving differential equations where analytical solutions are not feasible.

In addition to simple forces like gravity, the Euler Method can be extended to model more complicated forces encountered in real-world scenarios. These forces may include air resistance, friction, electromagnetic forces, and more. By incorporating these forces into the equations of motion, we can create more realistic simulations and predictions of the behavior of physical systems.

The smaller the timestep, the more accurate the results. Think of it being an image with a higher resolution.

In regards to what timestep to use, I changed the timestep to different values, and compared the resulting graphs with the original graph. The graphs did not look good by comparison. For example, changing the timestep to 10 seconds resulted in an ugly graph. Keeping a low timestep results in good looking graphs. 
