Lab 9 wiki
## Goal
The goal of this lab was to analyze the seismic data from the Mexico City earthquake of 1985. We can take Fourier transforms to figure out the frequencies of the surface waves. We can take these frequencies and compare them to the natural frequencies of the buildings. This will allow us to understand why some buildings were damaged so bad in the earthquake. 
## Part 0: Review of Discrete Fourier Transforms
This part of the lab gives us a background on specific definitions and formulas we will use in the lab. We note formulas for the max frequency, the Nyquist frequency, the frequency step, etc. 
## Part 1: Earthquakes from 1984-1986
Using a data file from Dr. Finn that gives data on earthquakes stronger than 2.5 from 1984-1986, we can read in the data.
```python
# your code here to pull file with wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/earthquakes-1984-1986.csv
```
```python
# your code to read in the file
from astropy.table import Table
equakes = Table.read('earthquakes-1984-1986.csv')
```
```python
# your code here
plt.figure()
plt.scatter(equakes['longitude'],equakes['latitude'], s= 8)
plt.xlabel("longitude")
plt.ylabel("latitude")
plt.title("Longitude vs Latitude")
```
What can you conclude about the positions of the earthquakes on the surface of the Earth? Are the earthquakes distributed evenly across the surface? Explain.
The earthquakes are not evenly distributed across the surface of the Earth. They align with the edges of the tectonic plates.
The Mexico City earthquake had a magnitude of 8. How common are earthquakes of this intensity?
Around 0.01%
## Part 2: Analyze the Seismic Waves
This part of the lab has us take another file from Dr. Finn and read it in. This data contains info from a seismograph that was in Mexico City when the earthquake hit. 
```python
# your code to grab the file using wget
!wget https://facultyweb.siena.edu/~rfinn/teaching/phys250/mex1985_waveform.csv
```
```python
# your code to read in the file use Table.read
mex = Table.read('mex1985_waveform.csv')
# print the table so you can see the names of the columns
```
```python
# plot the amplitude of acceleration, velocity, and displacement versus time
plt.figure(figsize=(6,11))

plt.subplot(3,1,1)
plt.plot(mex['time'],mex['accel'])
plt.title('Acceleration vs Time')
plt.xlabel('Time')
plt.ylabel('Acceleration')

plt.subplot(3,1,2)
plt.plot(mex['time'],mex['vel'])
plt.title('Velocity vs Time')
plt.xlabel('Time')
plt.ylabel('Velocity')

plt.subplot(3,1,3)
plt.plot(mex['time'],mex['displ'])
plt.title('Displacement vs Time')
plt.xlabel('Time')
plt.ylabel('Displacement')
```
Can you notice any oscillations in the time series data? If so, what is the approximate period of the oscillations?
Yes I can see oscillations in the time series data. The approximate period would be around 2.
At what frequency is the amplitude maximum? Over what range in frequencies does the Fourier spectrum show large amplitudes?
The amplitude is max at a frequency of around 1. 
Are the frequencies the same for the acceleration, velocity, and displacement data?
They are very similar, but with slight differences.
```python
# your code to calculate fft here
from numpy.fft import rfft
rYa = rfft(mex['accel'])
rYv = rfft(mex['vel'])
rYd = rfft(mex['displ'])

N = len(mex['time'])
dt = mex['time'][1]-mex['time'][0] # time between samples
fsampling = 1/dt
freq = np.fft.rfftfreq(len(mex),d=1/fsampling)

# then plot rYa versus frequency
plt.figure(figsize = (10,10))
plt.subplot(3,1,1)
plt.plot(freq,np.abs(rYa))
plt.title('rYa vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')

plt.subplot(3,1,2)
plt.plot(freq,np.abs(rYv))
plt.title('rYv vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')

plt.subplot(3,1,3)
plt.plot(freq,np.abs(rYd))
plt.title('rYd vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')
```
```python
# your code to plot the results here for frequencies up to the Nyquist frequency
plt.figure(figsize = (8,10))
plt.subplot(3,1,1)
plt.plot(freq[0:N//2+1],np.abs(rYa[0:N//2+1]))
plt.title('Nyquist rYa vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')

plt.subplot(3,1,2)
plt.plot(freq[0:N//2+1],np.abs(rYv[0:N//2+1]))
plt.title('Nyquist rYv vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')

plt.subplot(3,1,3)
plt.plot(freq[0:N//2+1],np.abs(rYd[0:N//2+1]))
plt.title('Nyquist rYd vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')
```
```python
# your code to plot the results here for the frequency range where the amplitudes are large
plt.figure(figsize = (6,10))
plt.subplot(3,1,1)
plt.plot(freq,np.abs(rYa))
plt.title('rYa vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')
plt.xlim(0,1)

plt.subplot(3,1,2)
plt.plot(freq,np.abs(rYv))
plt.title('rYv vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')
plt.xlim(0,1)

plt.subplot(3,1,3)
plt.plot(freq,np.abs(rYd))
plt.title('rYd vs Frequency')
plt.ylabel('Amplitude of Fourier Coefficient')
plt.xlabel('Frequency')
plt.xlim(0,1)
```
## Part 3: Recommending Changes in Construction Practices
This part of the lab situates us in a role as an advisor to the construction company.  We use a formula to figure out what sized buildings not to build based on their natural frequencies and the dominant frequencies in the areas. 
```python
f1 = 0.35
f2 = 0.5
N_stories1 = 10/f1
N_stories2 = 10/f2
print(f"Do not build a building that is between {N_stories2} stories tall and {N_stories1:.3} stories tall.")
```
What changes, if any, would you recommend to the building code regarding the construction of new multistory buildings? Justify your response.
I would recommend to not build a building within that range of stories. Additionally, I would recommend they use specific bracing techniques to sure up the building to prevent resonance. 
## Part 4: Summarize Your Results
In conclusion, we have successfully analyzed the seismic data from the 1985 Mexico City earthquake. Overall, this lab was very insightful into taking in a data file, reading it in, and using its data to chart relationships, especially those of frequencies. 
## Important plots
![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/459484b1-5219-4772-882d-40dc178a45ca)

A very cool plot showing the locations of earthquakes around the world. The cool thing is you can see the outlines of specific geographical locations like Africa.

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/fc5dae47-a04e-4318-bbec-a5685246e514)

A histogram showing a breakdown of earthquakes and their specific magnitudes. The higher the magnitude, the less frequent they become. 

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/57522019-e970-4bdc-8b1a-d63072581d69)

A subplot of acceleration, velocity, and displacement vs time. Note that the three graphs look similar. 

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/d057f451-30bc-4e98-a134-f3e392b2b395)

A subplot of the frequency data.

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/8491d7ef-9e23-4b53-a4da-ee6644e7ce4e)

Here is the same subplot but with the Nyquist frequency.

![image](https://github.com/StephenMartino4/Computational-Physics/assets/113459280/243db732-2da2-4814-8fd3-30c3b966b86b)

This subplot is the best because we trimmed off the unhelpful parts of the plot and focused on the area with a higher amplitude.

