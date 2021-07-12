### Note
The techniques described are are independent from time differencing. To use these in time differencing, first apply the below corrections to the photon times, then feed them into the time differencing code.

Notation: 


# Scanning F0

Imagine we had a list of photon times that we wished to search for a _perfect_ pulsar. That is, the pulsar has a constant frequency `f`. This data can be plugged into an FFT as-is. The resolution of the FFT is:

![equation](http://www.sciweavers.org/tex2img.php?eq=%5CDelta%20f%20%3D%20%5Cfrac%7B1%7D%7Bt_%7Bwindow%7D%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)

# Scanning F1

The idea behind scanning F1 is that we will take our original time series, correct-out the F1, and then perform an FFT on the corrected dataset to scan for F0. 

## Correcting the time series. 

Let the pulsar have frequency
![equation](http://www.sciweavers.org/tex2img.php?eq=f&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)

and frequency derivative 
![equation](http://www.sciweavers.org/tex2img.php?eq=f%27&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)
.

Any given photon will have phase
![equation](http://www.sciweavers.org/tex2img.php?eq=%5Cphi%28t%29%3D%5Cphi_0%2Bft%2B%5Cfrac%7B1%7D%7B2%7Df%27t%5E2&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)
.

We lose nothing by setting
![equation](http://www.sciweavers.org/tex2img.php?eq=%5Cphi_%7B0%7D%3D0&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)
.

We wish to generate a new series of points,
![equation](http://www.sciweavers.org/tex2img.php?eq=T&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=),
such that 
![equation](http://www.sciweavers.org/tex2img.php?eq=%5Cphi%28T%29%20%3D%20fT&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)









