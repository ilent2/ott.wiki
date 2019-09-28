There are multiple ways to create your own beam in the toolbox.
If your beam can be described as a mixture of other beams already
in the toolbox, you can create the beam by simply adding these beams,
see the [combining beams](Combining-beams) page.
If you already have the beam shape coefficients, the easiest way
is to create a new instance of `ott.Bsc`.
If you don't know the coefficients but you know the near- or far-field
representation of the beam then you can use the static functions
in `ott.BscPointmatch`.

A more complicated way to create your own beam is to create your own
class which inherits either from `ott.Bsc` or `ott.BscPointmatch`.
This offers greater flexibility and allows you to easily add additional
checks on user input.

# Using `ott.Bsc` directly
The `ott.Bsc` class can be instantiated with arrays of the beam shape
coefficients, this can be useful if you want to create a beam with
particular multipole components or if you are using another method
to calculate the beam shape coefficients.
For example, to create a incoming beam with only quadrapole coefficients:

```matlab
a = [0, 0, 0, 0, 1, 0, 0, 0];  % [3 dipole, 5 quadrapole]
b = 1i * a;
basis = 'incoming';
type = 'incident';
beam = ott.Bsc(a, b, basis, type);
```

The `ott.Bsc` object can then be used with `Tmatrix` objects or
for visualisation of the beam:

```matlab
figure();
beam.visualiseFarfieldSphere('type', '3dpolar', 'field', 'E2')
```

![dipole beam visualization](images/examples/beamCreation/dipoleBeam.png)

# Creating a beam with point matching
If you don't know the VSWF expansion of your beam but you are able to
calculate or measure the phase and amplitude in the near-field or
far-field, you can use `ott.BscPointmatch` or `ott.BscPmParaxial.

## `ott.BscPmParaxial` in far-field
This class can be used to create beam shape coefficients from images
at the back-aperture of the microscope objective.
For this example, we will use the following images for the phase and
amplitude:

![phase pattern](images/examples/beamCreation/paraxialPhase.png)
![amplitude pattern](images/examples/beamCreation/paraxialAmplitude.png)

In this example, we are going to generate a circularly polarised beam.
To do this, we first load our images and assemble them into a complex E field matrix:

```matlab
% read, scale and convert to double (might need rgb2gray depending on file)
imPhase = double(imread('phase.png')) ./ 255.0;
imAmplitude = double(imread('amplitude.png')) ./ 255.0;

E = imAmplitude;    % x polarisation
E(:, :, 2) = 1i * imAmplitude;  % y polarisation
E(:, :, 3) = 0;   % z polarisation
E = E .* exp(1i * 2 * pi * imPhase);
```

For a vector beam, we could instead use separate images for the x and y polarisation
of each pixel.

This method can be slow since the coefficient matrix for point matching is calculated
each time.
To speed up the method for multiple beam calculation, `BscPmParaxial` supports keeping
the coefficient matrix.

## Far-field
## Near-field
## Custom `ott.BscPointmatch` class

# Creating a custom `Bsc` class