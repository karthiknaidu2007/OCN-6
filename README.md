# Optical Amplifier (EDFA) Performance Analysis

## Aim: 
To study the gain and noise performance of an Erbium Doped Fiber Amplifier (EDFA) using Python simulation.

## Apparatus/Software Required:
	Python (NumPy) in Google Colab

## Theory:
	EDFA amplifies optical signals in the C band (1530–1565 nm) using stimulated emission.
	Gain depends on wavelength and pump power.
	Noise figure quantifies SNR degradation.

## Formulas:
## Key Equations
## 1. Gain
Amplifier gain:
G=P_out/P_in 

Gain in dB:
G_dB=10〖log⁡〗_10 (P_out/P_in )

________________________________________
## 2. ASE Power
P_ASE=2n_sp (G-1)hνB_o

where:
	n_sp= spontaneous emission factor 
	G= amplifier gain (linear) 
	h= Planck's constant 
	ν= optical frequency 
	B_o= optical bandwidth 
________________________________________
## 3. Noise Figure
Noise Factor:
F=(SNR_in)/(SNR_out )

For EDFA:
F=2n_sp  (G-1)/G

Noise Figure in dB:
NF=10〖log⁡〗_10 (F)

For high-gain EDFAs (G≫1):
NF≈10〖log⁡〗_10 (2n_sp)

Typical commercial EDFAs have:
NF≈4"-" 6" dB"

________________________________________
## Typical Practical Values
Parameter	Typical Value
Pump wavelength	980 nm / 1480 nm
Signal wavelength	1530–1565 nm
Peak gain	25–40 dB
Saturation output power	10–23 dBm
Noise figure	4–6 dB
Fiber length	5–20 m

## Sample Output
   	Graph: Gain spectrum curve peaking near 1550 nm.
<img width="528" height="388" alt="image" src="https://github.com/user-attachments/assets/15e6aaff-d3f3-42d1-aa76-66bb575b6c93" />
<img width="518" height="469" alt="image" src="https://github.com/user-attachments/assets/cce70c57-34f5-4634-a90e-df47c4e45b62" />
<img width="561" height="461" alt="image" src="https://github.com/user-attachments/assets/0f298da2-0dc1-43fd-bab6-0641a5210748" />

## Python Code
```

import numpy as np
import matplotlib.pyplot as plt

h, c, lam, B, nsp = 6.626e-34, 3e8, 1550e-9, 50e9, 1.2
nu = c / lam

# 1. Gain vs Pump Power
pump = np.linspace(0.01, 0.2, 50)
G = 1 + 50 * pump / (pump + 0.05)
GdB = 10 * np.log10(G)

plt.figure()
plt.plot(pump, GdB)
plt.xlabel("Pump Power (W)")
plt.ylabel("Gain (dB)")
plt.title("Gain vs Pump Power")
plt.grid()
plt.show()

# 2. EDFA Gain Spectrum
w = np.linspace(1525, 1565, 100)
spectrum = 30 * np.exp(-((w - 1535) / 10)**2)

plt.figure()
plt.plot(w, spectrum)
plt.xlabel("Wavelength (nm)")
plt.ylabel("Gain (dB)")
plt.title("EDFA Gain Spectrum")
plt.grid()
plt.show()

# 3. Noise Figure vs Gain
F = 2 * nsp * (G - 1) / G
NF = 10 * np.log10(F)

plt.figure()
plt.plot(GdB, NF)
plt.xlabel("Gain (dB)")
plt.ylabel("Noise Figure (dB)")
plt.title("Noise Figure vs Gain")
plt.grid()
plt.show()

# ASE power calculation
Pase = 2 * nsp * (G - 1) * h * nu * B

print("EDFA PERFORMANCE RESULTS")
print("Maximum Gain =", round(max(GdB), 2), "dB")
print("ASE Power at maximum gain =", f"{Pase[-1]:.3e}", "W")
print("Simulation completed.")
```
## Tabulation
<img width="1600" height="961" alt="image" src="https://github.com/user-attachments/assets/a171a67b-04f8-4240-9081-c34c4cbdd05e" />

## Output
<img width="563" height="455" alt="image" src="https://github.com/user-attachments/assets/8c986839-8a9c-430e-9272-dde6bf50cd34" />
<img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/45bad641-929f-475b-848f-f362d367cc35" />
<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/2ef65d55-4580-495e-851a-072aa028d218" />

## Result
The EDFA performance was successfully analyzed using Python simulation. The amplifier gain and noise performance were studied, and the relationship between input power, output power, gain, and noise figure was observed.
