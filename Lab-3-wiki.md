Lab 3 Wiki
## Goal
The goal of this lab is to use the Euler method to model system that are changing with time. If we can describe how the system changes with time, then we can determine how the system changes by stepping it forward in time using tiny intervals of time. This is the basic idea behind the Euler method.
## Overview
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
This part of the lab got us into the Euler method 