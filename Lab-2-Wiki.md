Lab 2 Wiki
## Goal
The goal of this lab is to learn how to plot and visualize different types of data
## Overview
## Warm Up-Functions
This part of the lab gave us a brief reintroduction to functions, utilizing the modulo operator.
```python
# create your function here
def oddeven(x):
  '''This function takes in a number and returns whether it is odd or even'''
  if type(x)!= int:
    print('please enter an integer')
  if (x%2==0):
    print("even stephen")
  else:
    print("that's odd")
# test your function using an odd number as input
oddeven(11)
# test your function using an even number as input
oddeven(10)
```
## Reading in data from a file and plotting it
This part of the lab has to do with taking in an external file, parsing the data, and plotting it in order to visualize it in different ways.
```python
# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better
plt.plot(temp,mag,"b*",alpha=0.2,label="label")
plt.legend()
# limit the x range to (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range to (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel("Temperature (Kelvin)")
plt.ylabel("Magnitude")
# the sequence in the lower left is white dwarfs

# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(8000,15,'white dwarf',color = 'red')
plt.text(5000,0, 'giants', color = 'green')

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
```
## Polar Plot
This part of the lab has the user work on plotting with polar coordinates, a less frequent yet important type of plotting.
```python
import matplotlib.pyplot as plt
import numpy as np

# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0, 2, 200)
# create an array of angles, theta, that is 2*np.pi*r
theta = 2 * np.pi * r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
## Displaying an image
This part of the lab has to do with uploading and displaying an image using python code
```python
# code to plot your second image here
from google.colab import files
uploaded = files.upload()
myimg = image.imread("steelers (1).png")

plt.imshow(myimg)
```
## Fitting a Straight Line to Data (Adapted from Newman Problem 3.8)
This part of the lab has the user take data from a url, plot it, fit a line to the data, and even use equations to solve for a specific attribute of the derivation.
```python
# enter your code here
#read in code from website
!wget http://www-personal.umich.edu/~mejn/cp/data/millikan.txt
#load the data
millikan = np.loadtxt('millikan.txt')
#set frequency to the first column
frequency = millikan[:,0]
#set voltage to the second column
voltage = millikan[:,1]
#plot the data
c = np.polyfit(frequency,voltage,1)
plt.figure(figsize=(7,6))
plt.plot(frequency,voltage,"b*",label="label")
#create best-fit line
xline = np.linspace(np.min(frequency),np.max(frequency),100)
yline = np.polyval(c,xline)
plt.plot(xline, yline)

#work on the equation
slope, intercept = c

workfunction = intercept
e = 1.6*10**-19
h = slope * e

print("work function:")
print(workfunction)
print("plancks constant:")
print(h)
```
## Histogram of Data
This part of the lab has the user utilize the help function in colab, as well as plot random values in a histogram, adding vertical lines in as well.
```python
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=100)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

# add code to plot a vertical line at the average
# use plt.axvline()
plt.axvline(np.mean(gauss_values),color='red',linestyle='dotted')
# add code to plot dotted vertical lines at
# average + std
plt.axvline(np.mean(gauss_values)+np.std(gauss_values),color='green',linestyle='dotted')
# average - std
plt.axvline(np.mean(gauss_values)-np.std(gauss_values),color='green',linestyle='dotted')
# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
print("When the sample size increases, the average decreases and the std decreases")
```
## Multipanel Plot
This part of the lab has us again do a subplot that makes it easy to visualize multiple plots together in one area. 
```python
# Your code here
theta = np.linspace(0,10,100)
sin = np.sin(theta)
cos = np.cos(theta)
tan = np.tan(theta)

plt.subplot(2,2,1)
plt.plot(theta,sin,color="orange")
plt.subplot(2,2,2)
plt.plot(theta,cos,color="green")
plt.subplot(2,2,3)
plt.plot(theta,tan)
plt.subplot(2,2,4)
plt.plot(theta,tan)
plt.plot(theta,cos)
plt.plot(theta,sin)
```
## 3D Plots
This part of the lab has us make a 3d plot, showing the visual abilities of colab to demonstrate 3d virtual space.
```python
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

# add your title here!
plt.title("Cool Downward Spiralling Graph")
```
## One final plot of your choice
This part of the lab allows the user to be creative, and using the matplotlib website, bring in their own cool code to make a plot of some sort.
```python
import matplotlib.pyplot as plt
import numpy as np

def koch_snowflake(order, scale=10):
    """
    Return two lists x, y of point coordinates of the Koch snowflake.

    Parameters
    ----------
    order : int
        The recursion depth.
    scale : float
        The extent of the snowflake (edge length of the base triangle).
    """
    def _koch_snowflake_complex(order):
        if order == 0:
            # initial triangle
            angles = np.array([0, 120, 240]) + 90
            return scale / np.sqrt(3) * np.exp(np.deg2rad(angles) * 1j)
        else:
            ZR = 0.5 - 0.5j * np.sqrt(3) / 3

            p1 = _koch_snowflake_complex(order - 1)  # start points
            p2 = np.roll(p1, shift=-1)  # end points
            dp = p2 - p1  # connection vectors

            new_points = np.empty(len(p1) * 4, dtype=np.complex128)
            new_points[::4] = p1
            new_points[1::4] = p1 + dp / 3
            new_points[2::4] = p1 + dp * ZR
            new_points[3::4] = p1 + dp / 3 * 2
            return new_points

    points = _koch_snowflake_complex(order)
    x, y = points.real, points.imag
    return x, y
```
## Important figures
This part of the lab is key, especially in this lab, as it allows the user to visualize the data, and see trends
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/e9719074-3637-4cb3-a0fd-4725bc354140)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/2713b7c3-bdad-4793-8ad8-f9a720a06e6f)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/fee82907-d419-49f8-b3a6-e9e883b8ad81)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/21bd9bcf-dfe0-4985-8d56-7a6aa3cf5050)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/99e5b0d8-0752-44a3-ada3-9de18fa7d0e8)
