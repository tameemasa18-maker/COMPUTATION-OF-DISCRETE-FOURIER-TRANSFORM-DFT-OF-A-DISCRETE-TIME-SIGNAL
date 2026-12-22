# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="720" height="1280" alt="ce701caa-d6ff-4db8-8a7e-22d4e4697a2e" src="https://github.com/user-attachments/assets/b6f04d2b-0017-4a87-9919-0195699084f2" />
<img width="720" height="1280" alt="8c3a7873-286d-49db-9f7f-2af2d2924283" src="https://github.com/user-attachments/assets/1d45fd75-993c-4972-8aa1-36ae9f073df2" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="8d9daa68-cc72-4051-af21-530986c58450" src="https://github.com/user-attachments/assets/d44347e0-4f29-4f48-9699-5645794de5a9" />
<img width="720" height="1280" alt="0a98bb4a-4e9b-4b26-88a6-e0c7ff6f7ac7" src="https://github.com/user-attachments/assets/4024014f-dc1f-4ee2-b502-94558435c47b" />


# Result :
Thus, the Discrete Fourier Transform of the given discrete-time signal was successfully computed and plotted using MATLAB.



