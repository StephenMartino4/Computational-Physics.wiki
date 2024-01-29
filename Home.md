Welcome to the Computational-Physics wiki!
## Goal
The goal of this lab was to review important concepts in python.
## Overview
## Python Syntax
This part of the lab was to fix broken lines of code to avoid syntax errors.
```python
song = "Believer"
artist = "Imagine Dragons"
print(f"{song} is sung by \n\t {artist}")
```
## Markdown
This part of the lab had to do with visual formatting of the words in italic, bold, or in latex format.

## Formatted Printing
This part of the lab had to do with printf statements that allow for easier displaying of values to specific decimal places, among other things.
```python
# we can limit the number of decimal places that it prints
# in the statement below, I ask python to print the first two digits after the decimal point
print(f"my ratio = {myratio:.2f}")
```
## Loops
This part of the lab had to do with learning for and while loops that each have a cool way of repeating lines of code for a certain length of iterations.
```python
# Use a while loop to print out the even numbers from 0-10 (inclusive)
mynumber = 0
while mynumber <= 10:
  print(mynumber)
  mynumber = mynumber+2
```
## Conditionals
This part of the lab had to do with adding if statements that determine multiple scenarios based on logic that could result in different paths of code being pursued.
```python
# Test whether or not 18/2 is the same as 36/4
firstdividend = 18/2
seconddividend = 36/4
if firstdividend == seconddividend:
  print("18/2 is the same as 36/4")
else:
  print("18/2 is not the same as 36/4")
```
## Functions
This part of the lab had to do with a function being generated that has a specific task to do. The function is called in a different part of the code, and parameters can be sent to the function, and get something returned that the function affects.
```python
# Your code here
def feet2miles(feet):
    """  this function converts feet to miles """
    miles = feet/5280
    return miles
# This part is for testing the above.
m = feet2miles(5280)
print(m) # Should be 1
m = feet2miles(1)
print(m)
m = feet2miles(1000)
print(m)
```
## Basic Plotting
This important part of the lab teaches how to plot data in a readable way. The correct tools that are able to be used are shown here for example purposes.
```python
# Your code here
from matplotlib import pyplot as plt
tmax=5.0728
t = np.linspace(0,tmax,100)
y=50+15*t-4.9*t**2
vy=15-9.8*t
ay=-9.8 * np.ones(len(t))
plt.figure(figsize=(6,4))
mycolor=np.arange(len(t))
plt.scatter(t,y,c=mycolor,s=40,label="position vs time")
plt.colorbar(label='t index')
plt.xlabel("t (seconds)")
plt.ylabel("y (meters)")
plt.title("Position vs Time",fontsize=20)
plt.legend()
```
## Important Figures
This part of the lab demonstrates the proper plotting of figures and how python can be used analytically
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/1cfba456-a29d-4a03-99d2-fc205981cef4)

