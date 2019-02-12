# Installation on Debian

To install slurm-web 2.0.0+ on Debian 8.0+, you may add the following repository to your `/etc/apt/sources.list`:

`deb http://scibian.org/repo/ scibian8 main`

Among other things, it contains the following dependencies:
* libjs-bootstrap-tagsinput
* libjs-bootstrap-typeahead
* libjs-three
* node-opentypejs
* libjs-requirejs
* libjs-requirejs-text

Finally install `pyslurm` and `slurm-web`.

Same procedure is valid for Debian9 by using the following repository:

`deb http://scibian.org/repo/ scibian9 main`