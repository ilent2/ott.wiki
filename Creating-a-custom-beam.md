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

# Creating a beam with point matching

## Far-field
## Near-field
## Custom `ott.BscPointmatch` class

# Creating a custom `Bsc` class