This page summarizes how a spectrum is computed in PyRPL

Inspiration comes from Oppenheim & Schaefer 1975 and from [Agilent](http://cp.literature.agilent.com/litweb/pdf/5952-0292.pdf)


## Proposal for a cleaner interface for spectrum analyzer:

To avoid baseband/2-channels acquisition from becoming a big mess, I suggest the following:
 
 - The return type of the method `curve` should depend as little as possible from the particular settings of the instrument (`channel2_baseband_active`, `display_units`). That was the idea with scope, and I think that makes things much cleaner. Unfortunately, for `baseband`, making 2 parallel piplines such as `curve_iq`, `curve_baseband` is not so trivial, because `curve()` is already part of the `AcquisitionModule`. So I think we will have to live with the fact that `curve()` returns 2 different kinds of data in `baseband` and `iq-mode`.
 - Moreover, in baseband, we clearly want both individual spectra + cross-spectrum to be calculated from the beginning, since once the `abs()` of the `ffts` is taken, it is already too late to compute `conjugate(fft1)*fft2` 
 - Finally, I suggest to return all spectra with only one "internal unit" which would be `V_pk^2`: indeed, contrary to rms-values unittesting doesn't require any conversion with peak values, moreover, averaging is straightforward with a quadratic unit, finally, `.../Hz` requires a conversion-factor involving the bandwidth for unittesting with coherent signals
 
I suggest the following return values for `curve()`: 

 - In normal (iq-mode):  `curve()` returns a real valued 1D-array with the normal spectrum in `V_pk^2`

 - In baseband: `curve()` returns a 4xN/2-real valued array with `(spectrum1, spectrum2, cross_spectrum_real, cross_spectrum_imag)`. Otherwise, manipulating a complex array for the 2 real spectra is painful and inefficient.

Leo:
Seems okay to me. One can always add functions like spectrum1() or cross_spectrum_complex() which will take at most two lines. Same for the units, I won't insist on rms, its just a matter of multiplying sqrt(1/2). However, I suggest that we then have 3-4 buttons in the gui to select which spectra and cross-spectra are displayed. 

Yes, I am actually working on the gui right now:
There will be a baseband-area, where one can choose `display_input1_baseband`, `input1_baseband`, `display_input2_baseband`, `input2_baseband`, `display_cross_spectrum`, 'display_cross_spectrum_phase'.
And a "iq-area" where one can choose `center_frequency` and `input`. I guess this is no problem if we have the 3 distinct attributes `input`, `input1_baseband` and `input2_baseband`, it makes thing more symmetric...