Lab 8 wiki
## Goal
The goal of this lab was to use sine and cosine curves to make functions. This is the main idea of Fourier transforms. We can then sum the cosine functions, and take the Fourier transform of the summed wave.
## Part 1: Summing Cosine Functions
This part of the lab has us creating a function called mycos which takes in t, w, A, and o as input parameters and uses the general cosine function to return Ft.
```python
def mycos(t,w,A,o):
  ft = A*np.cos(w*t+o)
  return ft
```
We can then create arrays for time, angular frequencies, amplitudes, and phase shifts. From there we can use the general cosine function to create 3 cosine arrays. We call the mycos function to populate these three arrays. We then graph the arrays.
```python
# use linspace to set up time array called t
t = np.linspace(0,4,100)
sum = np.zeros(len(t))
# set up the three cosine curves
w = [np.pi,2*np.pi,4*np.pi]
A = [0.5,1,0.75]
o = [np.pi/2,np.pi,3*np.pi/2]
cos1 = mycos(t,w[0],A[0], o[0])
cos2 = mycos(t,w[1],A[1], o[1])
cos3 = mycos(t,w[2],A[2], o[2])

for i in range(len(w)):
  sum += mycos(t,w[i],A[i],o[i])
```
## Part 2: Compute the Fourier Transform of Your Summed Wave
This part of the lab sees us performing the Fourier transforms on our summed waves using pythons built-in fft function.
```python
# get the FFT of the summed wave
# save the output into the variable Y
Y = np.fft.fft(sum)

#######################################################
## the following code will help convert the output from
## fft into a result we can interpret
#######################################################

n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df

# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure()
plt.plot(frequency[0:-1],power)
plt.title("Power vs Frequency")
plt.xlabel("Frequency")
plt.ylabel("Power")
plt.grid()
```
