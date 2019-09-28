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

![dipole beam visualization](images\examples\beamCreation\dipoleBeam.png)

# Creating a beam with point matching

## Far-field
## Near-field
## Custom `ott.BscPointmatch` class

# Creating a custom `Bsc` class