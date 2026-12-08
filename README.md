# Design-of-FIR-Filters-using-Hanning-window
#          DESIGN OF FIR DIGITAL FILTERS USING HANNING WINDOW
# AIM: 
          
  To generate design of FIR digital filters using HANNING window using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for LPF,HPF,BPF, BSF
~~~
clc;
clear;
close;

// DESIGN OF FIR DIGITAL FILTERS USING HANNING WINDOW
// LPF, HPF, BPF AND BSF

// INPUT SPECIFICATIONS
N = 21;
M = (N-1)/2;

fc = 0.3;
f1 = 0.2;
f2 = 0.5;

// SYMMETRIC SAMPLE INDEX
n = -(N-1)/2 : (N-1)/2;

// HANNING WINDOW
w = 0.5 + 0.5*cos(2*%pi*n/(N-1));

// LPF DESIGN
hdLP = zeros(1,N);

for k = 1:N
    if n(k) == 0 then
        hdLP(k) = fc;
    else
        hdLP(k) = sin(%pi*fc*n(k))/(%pi*n(k));
    end
end

hLP = hdLP .* w;

// HPF DESIGN
hdHP = zeros(1,N);

for k = 1:N
    if n(k) == 0 then
        hdHP(k) = 1-fc;
    else
        hdHP(k) = -sin(%pi*fc*n(k))/(%pi*n(k));
    end
end

hHP = hdHP .* w;

// BPF DESIGN
hdBP = zeros(1,N);

for k = 1:N
    if n(k) == 0 then
        hdBP(k) = f2-f1;
    else
        hdBP(k) = (sin(%pi*f2*n(k))- ...
                   sin(%pi*f1*n(k)))/(%pi*n(k));
    end
end

hBP = hdBP .* w;

// BSF DESIGN
hdBS = zeros(1,N);

for k = 1:N
    if n(k) == 0 then
        hdBS(k) = 1-f2+f1;
    else
        hdBS(k) = (sin(%pi*f1*n(k))- ...
                   sin(%pi*f2*n(k)))/(%pi*n(k));
    end
end

hBS = hdBS .* w;

// DISPLAY FILTER COEFFICIENTS
disp("LPF Coefficients:");
disp(hLP);

disp("HPF Coefficients:");
disp(hHP);

disp("BPF Coefficients:");
disp(hBP);

disp("BSF Coefficients:");
disp(hBS);

// SYMMETRY CHECK
disp("LPF Symmetry:");
disp(max(abs(hLP-hLP($:-1:1))) < 0.000001);

disp("HPF Symmetry:");
disp(max(abs(hHP-hHP($:-1:1))) < 0.000001);

disp("BPF Symmetry:");
disp(max(abs(hBP-hBP($:-1:1))) < 0.000001);

disp("BSF Symmetry:");
disp(max(abs(hBS-hBS($:-1:1))) < 0.000001);

// IMPULSE RESPONSE
scf(1);
clf();

subplot(2,2,1);
plot2d3(n,hLP);
xtitle("LPF Impulse Response","n","hLP(n)");
xgrid();

subplot(2,2,2);
plot2d3(n,hHP);
xtitle("HPF Impulse Response","n","hHP(n)");
xgrid();

subplot(2,2,3);
plot2d3(n,hBP);
xtitle("BPF Impulse Response","n","hBP(n)");
xgrid();

subplot(2,2,4);
plot2d3(n,hBS);
xtitle("BSF Impulse Response","n","hBS(n)");
xgrid();

// FREQUENCY RESPONSE
L = 1024;

HLP = fft(hLP,L);
HHP = fft(hHP,L);
HBP = fft(hBP,L);
HBS = fft(hBS,L);

// NORMALIZED FREQUENCY
f = (0:L/2)/L;

// MAGNITUDE RESPONSE
magLP = abs(HLP(1:L/2+1));
magHP = abs(HHP(1:L/2+1));
magBP = abs(HBP(1:L/2+1));
magBS = abs(HBS(1:L/2+1));

// FREQUENCY RESPONSE PLOTS
scf(2);
clf();

subplot(2,2,1);
plot(f,magLP);
xtitle("LPF Frequency Response","Frequency / pi","Magnitude");
xgrid();

subplot(2,2,2);
plot(f,magHP);
xtitle("HPF Frequency Response","Frequency / pi","Magnitude");
xgrid();

subplot(2,2,3);
plot(f,magBP);
xtitle("BPF Frequency Response","Frequency / pi","Magnitude");
xgrid();

subplot(2,2,4);
plot(f,magBS);
xtitle("BSF Frequency Response","Frequency / pi","Magnitude");
xgrid();
~~~

# OUTPUT for LPF,HPF,BPF, BSF
<img width="1782" height="847" alt="Screenshot 2026-12-08 202312" src="https://github.com/user-attachments/assets/bfd17fc1-f843-45f7-8443-aa4e7d68062c" />

# RESULT
Thus, The code for FIR low pass, high pass, band stop, band pass filter design was run successfully.
