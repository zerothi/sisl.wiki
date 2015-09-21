sids provides an easy to use geometry tool which accomodates several
features used in the electronic structure and molecular dynamics community.

It can be used as a pure command line utility providing manipulation
routines, or used as a Python module for greater flexibility.

 - [[Command line utilities|Command-line-utilities]]
 - [[Python module|Python-module]]
 - [[Tight binding|Python-tight-binding]]

sids is licensed under [LGPL][lgpl].
Please respect the license format.


## Installation

Before installation sids requires these packages already present
in the `PYTHONPATH`:

 1. [numpy][numpy]
 2. [Scipy][scipy]
 3. [netcdf4-python][netcdf4-python]

Once the above packages are available to Python you can initiate the
installation by:

    python setup.py install --prefix=<prefix>

Note that sids is *both* *>=2.6* and *>=3.2* compliant.

Replace `python` with `python3` for Python3 installation.


## Contributions, issues and bugs

Any form of contribution will be highly appreciable.

If you want to contribute please follow the standard *github* way:

 - [Reporting issues][issue]
 - [Creating pull requests][pr]
 - Any documentation that might help the usage of sids 



[issue]: https://github.com/zerothi/sids/issues
[pr]: https://github.com/zerothi/sids/pulls
[lgpl]: http://www.gnu.org/licenses/lgpl.html

[numpy]: http://www.numpy.org
[scipy]: http://www.scipy.org
[netcdf4-python]: http://unidata.github.io/netcdf4-python



<!---
Local variables for emacs to turn on flyspell-mode
% Local Variables:
%   mode: flyspell
%   tab-width: 4
%   indent-tabs-mode: nil
% End:
-->
