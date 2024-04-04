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
Which frequencies have a significant amplitude (coefficient > 0.10)?
There are 3: They are at 0.25, 0.75, and 1.75.
How do these frequencies relate to the frequencies of the three waves that you used to create sumwave?
These frequencies line up with the three waves that we used to create sumwave.
How does the amplitude of the Fourier coefficients relate to the amplitude of the three cosine waves that were summed to create sumwave?
The amplitude of the Fourier coefficients is scaled to the amplitude of the three cosine waves that were summed to create sumwave.
## Part 3: Analyzing the Periodicity in Sunspots
This part of the lab has us take in data on sunspots, plot the number of sunspots per month, and estimate the period of the sunspot cycle from the graph.
```python
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt
```
```python
# code to read in file
# save the month as month and the number of sunspots as nspots
data = np.loadtxt("sunspots.txt")
month = data[:,0]
nspots = data[:,1]
```
```python
# make your graph here
plt.figure()
plt.plot(month,nspots)
plt.title("Sunspots per month")
plt.xlabel("Month")
plt.ylabel("Number of Sunspots")
```
We can now use fft to analyze the number of sunspots using Fourier transforms.
```python
# run fft on nspots
Y = np.fft.fft(nspots)
t =month
```
```python
# copy code from part 2 to convert the output of fft
n=len(t)

power = np.abs(Y[1:int(n/2)])/(n/2+1)# the power

# the following code converts the time array to a frequency array
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample
frequency=np.arange(int(n/2))*df

# convert the frequency to period: period = 1/frequency
period = 1/frequency

# plot the power versus period, rather than versus frequency
plt.figure()
plt.plot(period[0:-1]/12,power)
plt.title("Power vs Period")
plt.xlabel("Period(years)")
plt.ylabel("Power")
plt.xlim(0,20)
plt.grid()
```
Compare this period to the period you estimated from the graph of the number of sunspots versus time.
This period is similar to the other graph. This period is 11.5 years.
## Part 4: Build a square wave from cosine functions
This part of the lab has us sum sine waves to create a square wave. These sine waves have different frequencies and amplitudes. 
```python
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T
t = np.linspace(0,4*T,100)
sumwave = np.zeros(len(t))

# try adding 50 sine functions together

for i in range(1,100,2):
  # compute a new sine function
  y = 1/i*np.sin(i*w0*t)
  # plot the sine versus time
  plt.plot(t,y)
  # add the new function to the sum
  sumwave += y
  # plot the sumwave vs time
plt.plot(t,sumwave)
plt.xlabel("Time(s)")
plt.ylabel("Amplitude")
```
## Part 5: Analyzing Sound of Musical Instruments
This part of the lab has us read in a file on both a piano and a trumpet and plot their waveforms. 
```python
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano = np.loadtxt("piano.txt")
trumpet = np.loadtxt("trumpet.txt")
```
```python
# plot the waveforms
plt.figure(figsize=(10,5))
plt.subplot(2,1,1)
plt.plot(piano)
plt.title("Piano")
#plt.ylabel("")
#plt.xlabel("")
plt.subplot(2,1,2)
plt.plot(trumpet)
plt.title("Trumpet")
#plt.ylabel("")
#plt.xlabel("")
```
We can then use the fft function to do a Fourier transform on these graphs.
```python
# compute the Fourier transform
Y1 = np.fft.fft(piano)
Y2 = np.fft.fft(trumpet)
n=len(piano)
power = abs(Y1)
TMAX = (len(piano))/44100 # max time in sec
df = 1/TMAX
freq=np.arange(int(n/2))*df
```
```python
# convert the output from fft to a frequency spectrum
# plot power vs

plt.figure()
plt.plot(freq,power[:int(n/2)])
plt.title("Power vs Frequency")
plt.xlabel("Frequency")
plt.ylabel("Power")
plt.grid()
```
```python
plt.subplot(2,1,1)
plt.plot(freq,np.abs(Y1[0:n//2]),label='')
plt.grid()
plt.xlim(0,5000)
plt.title('Piano',fontsize = 8)
plt.xlabel("")

plt.subplot(2,1,2)
plt.plot(freq,np.abs(Y2[0:n//2]),label='')
plt.grid()
plt.xlim(0,5000)
plt.title('Trumpet',fontsize = 8)
plt.xlabel("Frequency(Hz)")
```
Discuss what one can conclude about the sound of the trumpet and piano based on their frequency spectra.
The trumpet has many more frequencies with a higher amplitude than the piano does.
Both instruments are playing the same musical note. From your Fourier transform results, calculate what note they were playing. (Hint: the musical note middle C has a frequency of 261 Hz.
They are both at 493 Hz which is a B in the 4th Octave.
Is the note in the audible range?
Yes
## Important Plots/Figures
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/0e8a87fe-4977-4195-b928-bb313dfe6a7d)

This plot is important because it illustrates the 3 cosine waves and the summed wave. We can then resort back to this graph later to compare.

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/4bf54b50-5230-49f3-87c6-b5a8eb371527)

This plot is great for seeing the 3 peaks at three different frequencies.
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/921acb63-cc0c-4364-bc9d-d46bbe0a0fc0)

A very useful plot with the peak period at 11.5 years.
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/b69c38b9-c2ee-4bd9-adcd-044e0f280739)

This cool plot shows how we can make a square plot from sine waves.
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/a2b6d966-472b-4eaa-9f0f-7430313c6eb0)

This plot illustrates the waveforms for both a piano and trumpet.
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/a4f4f06e-a47c-46af-b154-47d7260b3f6b)

This plot graphs the frequency spectra for both instruments.


## Part 2 of the Lab
## Goal
The goal of this lab was to create our own FFT, and do inverse Fourier transforms on them. We will also take in audio signals and filter them. Lastly, our goal is to read in a wav file and analyze it.
## Part 1: Code Your Own FFT
This part of the lab has us use the slides from class and create our own version of the discrete Fourier transform.
```python
from numpy import zeros
from cmath import exp,pi

# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals
  RETURN
  c: fourier coefficients
  """
  # you can copy code from the slides
  N = len(y)
  c = np.zeros(N//2+1,complex)
  for n in range(N//2+1):
    for m in range(N):
      c[n]+=y[m]*np.exp(-2j*np.pi*m*n/N)
  return c
```
We can now recreate our composite cosine wave from part 1. Upon analyzing the results from this part and from the numpy.fft.fft function, the two graphs are definitely different. Here they are side by side:
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/0e8a87fe-4977-4195-b928-bb313dfe6a7d)

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/c32cbfd8-82fa-4f5e-96f9-58799501d2e3)

```python
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```
```python
plt.figure()
plt.plot(np.abs(c),'bo')
plt.plot(np.abs(d),'ro',markersize = 12,mfc="None")
plt.xlabel("Frequency(Hz)")
plt.ylabel("Amplitude of Fourier Coefficient")
```
## Part 2: The Inverse Fourier Transform
This part of the lab has us use the built in fft and then the ifft functions to implement on our summed cosine wave. We can compare the output of the ifft, labeled ynew, with the original wave, labeled sumwave. We can do this by plotting both waves on the same plot.
```python
n=len(t)
TMAX = (t[1]-t[0])*(n-1)
df = 1/TMAX # this is the lowest frequency we can sample

frequency=np.arange(int(n//2)+1)*df
```
```python
# your code here
from numpy import fft

Y = np.fft.rfft(sumwave)
ynew = np.fft.irfft(Y)
```
```python
# your plot here
plt.figure()
plt.plot(t,ynew)
plt.plot(t,sumwave,'ko')
```
## Part 3: Filter out noise from an audio signal
This part of the lab has us write code to filter out noise from an audio signal. We will start by generating a sine or cosine function with a frequency of 1 Hz. Finally, we will write a function to filter out the noise and return a cleaned function.
```python
# Your code here to construct input signal
frequency = 1
T = 1/frequency
time = np.linspace(0,4*T,1000)
sumwave = np.cos(2*np.pi*frequency*time)
sumwave += 0.1*np.cos(2*np.pi*10*frequency*time)
sumwave += 1/15*np.cos(2*np.pi*15*frequency*time)

# plot the input signal
plt.figure()
plt.plot(time,sumwave)
```
```python
def filter_noise(y,t,fmax=5):
  # take the fft
  Y = np.fft.rfft(y)
  yfiltered = Y.copy()

  # filter noise - any frequencies above fmax
  TMAX = (t[1]-t[0])*(len(t)-1)
  df = 1/TMAX # this is the lowest frequency we can sample
  frequency=np.arange(int(len(t)//2)+1)*df
  for f in range(len(frequency)):
    if frequency[f] >= fmax:
      yfiltered[f] = 0
  # take the ifft of the filtered wave
  B = np.fft.irfft(yfiltered)
  # return results
  plt.figure()
  plt.plot(frequency,Y,'bo')
  plt.plot(frequency, yfiltered,'ro')
  return B, frequency
```
```python
plt.figure()
plt.plot(time,sumwave)
plt.plot(time,filteredwave)
```
## Part 4: Read in wav file and analyze it
This part of the lab has us read in wav files. We will study different combinations of waves. We will look at different instruments playing the same C4 note. 
```python
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav'
#url='https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav'

Audio(url=url)
```
```python
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/piano-C4.wav -O pianoC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/trumpet-C4.wav -O trumpetC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/violin-C4.wav -O violinC4.wav
!wget https://www.ee.columbia.edu/~dpwe/sounds/instruments/flute-C4.wav -O fluteC4.wav
```
```python
samplerateV, signalV = wavfile.read('violinC4.wav')
samplerateP, signalP = wavfile.read('pianoC4.wav')
samplerateT, signalT = wavfile.read('trumpetC4.wav')
samplerateF, signalF = wavfile.read('fluteC4.wav')
```
```python
Audio(data=signalV, rate=samplerateV)
Audio(data=signalP, rate=samplerateP)
Audio(data=signalT, rate=samplerateT)
Audio(data=signalF, rate=samplerateF)
```
```python
# here is an example of how to plot the violin data
NV = len(signalV)
TV = 1/samplerateV
tV = NV/samplerateV # length of recording
t_arrayV = np.arange(0,tV,TV)

NP = len(signalP)
TP = 1/samplerateP
tP = NP/samplerateP # length of recording
t_arrayP = np.arange(0,tP,TP)

NT = len(signalT)
TT = 1/samplerateT
tT = NT/samplerateT # length of recording
t_arrayT = np.arange(0,tT,TT)

NF = len(signalF)
TF = 1/samplerateF
tF = NF/samplerateF # length of recording
t_arrayF = np.arange(0,tF,TF)
plt.figure(figsize=(10,15))
plt.subplot(4,1,1)
plt.plot(t_arrayV,signalV)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

plt.subplot(4,1,2)
plt.plot(t_arrayP,signalP)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

plt.subplot(4,1,3)
plt.plot(t_arrayT,signalT)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")

plt.subplot(4,1,4)
plt.plot(t_arrayF,signalF)
plt.xlabel("time (sec)")
plt.ylabel("amplitude")
```
## Important Plots
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/bf0af08d-d619-4fff-99e1-3a8ff6ccaab9)

This plot shows how we can map the one function onto the other function. The plots line up perfectly.

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/42988221-312a-4c39-920c-afae03d415dc)

This plot details both the ynew and sumwave plots. The ynew plot is the inverse Fourier transform. 

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/49be101d-b8d1-45dd-bde8-68ae8dc7035d)

This important plot is the unfiltered audio signal. You can tell by looking at how jagged it is.

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/2f8a13c9-675d-403c-a778-7373eb19279c)


![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/e3e869b8-09e4-4730-8cd6-f5920223f6b7)

This plot maps the filtered wave onto the unfiltered wave. Notice the orange wave is smooth and uniform.

