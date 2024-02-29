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
