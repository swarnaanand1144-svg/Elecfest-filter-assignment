# Filter Analysis using LTspice

## Objective

Analyze a given low-pass RC filter and design a band-pass filter with passband 1 kHz to 10 kHz using LTspice.

---

## 1. Given Low-Pass Filter

Values:

* R = 500 Ω
* C = 50 µF

Transfer Function:

[
H(s)=\frac{1}{1+sRC}
]

Since:

[
RC = 500 \times 50 \times 10^{-6}=0.025
]

[
H(s)=\frac{1}{1+0.025s}
]

Cutoff Frequency:

[
f_c=\frac{1}{2\pi RC}=6.37 \text{ Hz}
]

Observation:

Low frequencies pass, high frequencies are attenuated.

---

## 2. Designed Band-Pass Filter

Passband required: 1 kHz to 10 kHz

Constructed by cascading:

* High-pass filter (1 kHz)
* Low-pass filter (10 kHz)

Chosen values:

### High-pass stage

* R1 = 1.6 kΩ
* C1 = 0.1 µF

### Low-pass stage

* R2 = 1.6 kΩ
* C2 = 0.01 µF

---

## Transfer Function

High-pass:

[
H_1(s)=\frac{sR_1C_1}{1+sR_1C_1}
]

Low-pass:

[
H_2(s)=\frac{1}{1+sR_2C_2}
]

Overall:

[
H(s)=\frac{sR_1C_1}{(1+sR_1C_1)(1+sR_2C_2)}
]

---

## Simulation Result

The LTspice response shows:

* Low attenuation below 1 kHz
* Passband between 1 kHz and 10 kHz
* Attenuation above 10 kHz

---

## Files Included

* lowpass.asc
* bandpass.asc
* screenshots
