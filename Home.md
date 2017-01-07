sisl provides an easy to use geometry tool which accommodates several
features used in the electronic structure and molecular dynamics community.

It can be used as a pure command line utility providing manipulation
routines, or used as a Python module for greater flexibility.

 - [[Command line utilities|Command-line-utilities]]
 - [[Python module|Python-module]]
 - [[Tight binding|Python-tight-binding]]

sisl is licensed under [LGPL][lgpl].
Please respect the license format.


## Installation

sisl enables installation using the faster methods of PyPi and Conda:

    pypi install sisl
    conda install -c zerothi sisl

Before installation sisl requires these packages already present
in the `PYTHONPATH`:

 1. [Setuptools][setuptools]
 2. [Six][six]
 3. [numpy][numpy]
 4. [Scipy][scipy]
 5. [netcdf4-python][netcdf4-python]

Once the above packages are available to Python you can initiate the
installation by:

    python setup.py install --prefix=<prefix>

Note that sisl is *both* *>=2.7* and *>=3.4* compliant.

Replace `python` with `python3` for Python3 installation.


## Contributions, issues and bugs

Any form of contribution will be highly appreciable.

If you want to contribute please follow the standard *github* way:

 - [Reporting issues][issue]
 - [Creating pull requests][pr]
 - Any documentation that might help the usage of sisl



[issue]: https://github.com/zerothi/sisl/issues
[pr]: https://github.com/zerothi/sisl/pulls
[lgpl]: http://www.gnu.org/licenses/lgpl.html

[numpy]: http://www.numpy.org
[scipy]: http://www.scipy.org
[netcdf4-python]: http://unidata.github.io/netcdf4-python
[setuptools]: https://pypi.python.org/pypi/setuptools
[six]: https://pypi.python.org/pypi/six

<!---
Local variables for emacs to turn on flyspell-mode
% Local Variables:
%   mode: flyspell
%   tab-width: 4
%   indent-tabs-mode: nil
% End:
-->
