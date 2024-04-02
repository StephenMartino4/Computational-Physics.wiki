Lab 7 wiki
## Goal
The goal of this lab is to utilize the trapezoid integration method to find the area under the curve. This builds off of worksheet activity that we did before the lab in class. By creating a bunch of trapezoids, using the trapezoid area equation, we can line them up next to each other and add, finding the total area of the arc.
## Overview
## Part 1: Write a Function to Implement the Trapezoid Integration Method
This part of the lab has us write a function called trap that uses the trapezoid method to take input parameters x and y and return the area
```python
# write your function here
def trap(x,y):
  '''This function takes in an x and y coordinate and returns the integral of f(x) (the area) using the trapezoid method'''
  a = 0
  #loop through x array and calculate area using the trapezoid method
  for i in range(1,len(x)):
    a = a + (y[i]+y[i-1])*(x[i]-x[i-1])/2
  return a
```
## Part 2:  Calculate the Area Under the Half Circle
This part of the lab has us write a function called mycircle that takes in an x value and an optional radius value and returns the y value of the circle. This will help a lot in this lab to get the respective y value to an x value.
```python
# write your function mycircle here
def mycircle(x,r=2):
  '''This function takes in an x cooredinate and a radius value (optional argument) and returns the y value of the circle'''
  y = np.sqrt(r**2-x**2)
  return y
```
We can now determine the accuracy of our integral and trapezoid method by using the expected values and finding percent error
```python
#create x array between -2 and 2
x = np.linspace(-2,2,100)
r=2
#Call mycircle to get y values
y = mycircle(x,r)
#call trap to get area
area = trap(x,y)
#print area
print(f"The measured area under the curve is {area:.6}")
```
```python
#find the known area
known = (np.pi*2**2)/2
#find the percent error of the calculation
percentError = (known-area)/known*100
#print them out
print(f"The known area under the curve is: {known:.6}")
print(f"The percent error is: {percentError:.4}%")
```
```python
#create x array between -2 and 2
x = np.linspace(-2,2,1000)
r=2
#call mycircle to get y values
y = mycircle(x,r)
#call trap to get area
area = trap(x,y)
#print out the area
print(f"The measured area under the curve is {area:.6}")
```
```python
#find the known area
known = (np.pi*2**2)/2
#find the percent error
percentError = np.abs(known-area)/known*100
#print them out
print(f"The known area under the curve is: {known:.6}")
print(f"The percent error is: {percentError:.2}%")
```
## Part 3: Integral of the Gaussian Distribution
This part of the lab uses the gaussian function to find f(x) given the x values, the mean, and sigma. This is another way to get the area under the curve.
```python
def mygauss(x,mean,sigma):
  '''This function uses the gaussian function to find fx given x, mean, and sigma'''
  fx = 1 / (np.sqrt(2*np.pi)*sigma) * np.exp(-0.5*((x-mean)/sigma)**2)
  return fx
```
We can now integrate the gaussian
```python
mean = 0
sigma = 1
#create x array between -sigma and sigma
x = np.linspace(-sigma,sigma,100)
#call mygauss to get y values
y = mygauss(x,mean,sigma)
#expected value from wikipedia
expected = 0.682
#plot x vs y
plt.figure()
plt.plot(x,y)
#get measured value from the trap function
measured = trap(x,y)
#print out the values
print(f"The measured gaussian is: {measured:.6}")
print(f"The expected gaussian is: {expected:.6}")
#find percent error and print it
error = np.abs(measured-expected)/expected*100
print(f"The percent error is: {error:.6}%")
```
We do this for 2 sigma and 3 sigma to compare
```python
#same comments as above but for -2 sigma to 2 sigma
mean = 0
sigma = 1
x = np.linspace(-2*sigma,2*sigma,100)
y = mygauss(x,mean,sigma)
expected = 0.954
plt.figure()
plt.plot(x,y)
measured = trap(x,y)
print(f"The measured gaussian is: {measured:.6}")
print(f"The expected gaussian is: {expected:.6}")
error = np.abs(measured-expected)/expected*100
print(f"The percent error is: {error:.6}%")
```
```python
#same comments as above but for -3 sigma to 3 sigma
mean = 0
sigma = 1
x = np.linspace(-3*sigma,3*sigma,100)
y = mygauss(x,mean,sigma)
expected = .996
plt.figure()
plt.plot(x,y)
measured = trap(x,y)
print(f"The measured gaussian is: {measured:.6}")
print(f"The expected gaussian is: {expected:.6}")
error = np.abs(measured-expected)/expected*100
print(f"The percent error is: {error:.6}%")
```
## Part 4: Using Python Built-In Functions
This part of the lab has to do with using built-in libraries to integrate via the trapezoid method. This is important because we can compare this method to the prior method.
```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapz

# set up x and y arrays for the half circle
x = np.linspace(-2,2,100)
y = mycircle(x)

# call scipy.integrate.trapezoid to perform the integration
integ = np.trapz(y,x)
# print your result and the expected answer in a formatted print statement
expected = np.pi*2**2/2
print(f"The measured area is: {integ:.6}")
print(f"The expected area is: {expected:.6}")
```
```python
# import scipy.integrate.trapezoid
from scipy.integrate import trapz
# set up x and y arrays for the gaussian
x = np.linspace(-sigma,sigma,100)
y = mygauss(x,mean,sigma)
# call scipy.integrate.trapezoid to perform the integration between $-1\sigma \le x \le 1\sigma$.
integ = np.trapz(y,x)
expected = 0.682
# print your result and the expected answer in a formatted print statement
print(f"The measured area is: {integ:.6}")
print(f"The expected area is: {expected:.6}")
```
## Part 5: Calculating Area Using Monte Carlo
This part of the lab uses a plot to determine the area of the half circle by creating random arrays and plotting them around the function of the arc.
```python
# your monte carlo function here
def mcintegrate(visualize = False):
  '''This function calculates the area of of the half circle using the monte carlo method, and plots the randomly generated points'''
  #set constants
  mysize = 100000
  #generate random arrays for x and y of size mysize
  xrandom = np.random.uniform(low=-2,high=2,size=mysize)
  yrandom = np.random.uniform(low=0,high=2,size=mysize)

  #create semicircle arc
  x=np.linspace(-2,2,mysize)
  y=mycircle(x)

  #create figure
  plt.figure(figsize=(8,5))
  #create a test array by calling mycircle
  ytest = mycircle(xrandom)

  goodflag = yrandom < ytest
  print("number of good points = ",np.sum(goodflag))
  plt.plot(xrandom[goodflag],yrandom[goodflag],'bo',label='good values',markersize = 3)
  plt.plot(xrandom[~goodflag],yrandom[~goodflag],'ro',label='bad values',markersize = 3)
  #loop through x random array
  area = np.sum(goodflag)/mysize*8
  #plot the black semicircle arc
  plt.plot(x,y,"k",linewidth=5.0, label = "Function")
  plt.xlabel("X")
  plt.title(f"The area is {area}")
  plt.ylabel("Y")
  plt.legend()
```
```python
# your code to calculate the area of a half circle using monte carlo
mcintegrate(visualize=True)
```
## Important plots/figures
1 sigma

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/cad95dc3-5469-4717-9ebe-404f43fc994e)
2 sigma

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/f853599d-0aa7-4eaf-956d-33bb527efaf3)
3 sigma

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/123a753b-5b3c-46e1-948f-f99f3558117e)

These plots above were just a test to visualize
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/a8b789e6-c306-4234-8f27-02b935262850)
This plot above shows the Monte Carlo at work. You can see the points under the arc are in blue, and the ones above the arc are in red.




