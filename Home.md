Welcome to the OTT wiki!

This wiki has information about using the optical tweezers toolbox
for calculating optical forces and torques; as well as documentation
on how you can extend the toolbox to include your own types of beams
or particles.
The wiki is split into 3 parts: [Getting Started](Getting-Started),
[Examples](Examples) and [Reference](Reference).
The Reference section contains information about the functions
and classes included in the toolbox.
For a list of papers describing the toolbox and further reading,
see the [Further Reading](Further-Reading) page.

<details>
<summary><b>Wiki Table of contents...</b></summary>

* [Getting started](Getting-Started)
* [Examples](Examples)
  * [Calculating Forces & Torques](Calculating-Forces-&-Torques)
  * [Combining beams](Combining-beams)
  * [Creating a custom beam](Creating-a-custom-beam)
  * [Creating a custom Tmatrix](Creating-a-custom-Tmatrix)
  * [Exploring the toolbox with the UI](Exploring-the-toolbox-with-the-UI)
* [Reference](Reference)
  * [Bsc](Bsc)
  * [Tmatrix](Tmatrix)
  * [Shapes](Shapes)
  * [Ui](Ui)
  * [Utils](Utils)
  * [Other functions](Other-functions)
* [Further reading](Further-Reading)
</details>

<details>
<summary><b>On this page...</b></summary>

* [Overview](#overview)
* [License](#license)
* [Contributing](#contributing)
* [Contact Us](#contact-us)
</details>

# Overview

The optical tweezers toolbox can be used to calculate optical forces
and torques of particles using the T-matrix formalism in a vector
spherical wave basis.
The toolbox includes codes for calculating T-matrices, beams described
by vector spherical wave functions, functions for calculating forces
and torques, simple codes for simulating dynamics and examples.

To get started using the toolbox, checkout the [Getting Started](Getting-Started) page.

# License

Except where otherwise noted, this toolbox is made available under the
Creative Commons Attribution-NonCommercial 4.0 License.
For full details see LICENSE.md.
For use outside the conditions of the license, please contact us.
The toolbox includes some third-party components, information about
these components can be found in the documentation and corresponding
file in the thirdparty directory.

This version of the toolbox can be referenced by citing the following paper

> T. A. Nieminen, V. L. Y. Loke, A. B. Stilgoe, G. Knöner, A. M. Branczyk, N. R. Heckenberg, and H. Rubinsztein-Dunlop,
> "Optical tweezers computational toolbox",
> [Journal of Optics A 9, S196-S203 (2007)](http://iopscience.iop.org/1464-4258/9/8/S12/)

or by directly citing the toolbox

> T. A. Nieminen, V. L. Y. Loke, A. B. Stilgoe, I. C. D. Lenton,
> Y. Hu, G. Knöner, A. M. Branczyk, N. R. Heckenberg, and H. Rubinsztein-Dunlop,
> "Optical tweezers toolbox", https://github.com/ilent2/ott

and the respective Bibtex entry

```latex
@misc{Nieminen2018,
  author = {Nieminen, Timo A. and Loke, Vincent L. Y. and Stilgoe, Alexander B. and Lenton, Isaac C. D. and Kn{\ifmmode\ddot{o}\else\"{o}\fi}ner, Gregor and Bra{\ifmmode\acute{n}\else\'{n}\fi}czyk, Agata M. and Heckenberg, Norman R. and Rubinsztein-Dunlop, Halina},
  title = {Optical Tweezers Toolbox},
  year = {2018},
  publisher = {GitHub},
  journal = {GitHub repository},
  howpublished = {\url{https://github.com/ilent2/ott}},
  commit = {Optional, a specific commit}
}
```

# Contributing

If you would like to contribute a feature, report a bug or request
we add something to the toolbox, the easiest way is by [creating
a new issue on the OTT GitHub page](https://github.com/ilent2/ott/issues).

If you have code you would like to submit, fork the repository,
add the code and open a new issue.
This method is preferable to pasting the code in the issue
or sending it to us via email since your contribution details
will remain attached to the commit you send (tracking authorship).

# Contact us

The best person to contact for inquiries about the toolbox or licensing
is [Isaac Lenton](mailto:uqilento@uq.edu.au)