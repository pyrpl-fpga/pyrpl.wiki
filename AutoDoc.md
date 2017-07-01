For the automatic documentation to work, please follow the [code style guidelines for docstrings](https://github.com/lneuhaus/pyrpl/wiki/Coding-style-guide#docstrings).

A few useful links (from issue #85):

* We should implement this in order to view the autodoc online, preferentially by having travis perform a build of the autodoc at each commit: https://daler.github.io/sphinxdoc-test/includeme.html
* The good commands for building autodoc are described here: http://gisellezeno.com/tutorials/sphinx-for-python-documentation.html
* These commands are:
`cd doc/sphinx`
`sphinx-apidoc -f -o source/ ../../pyrpl/`
`make html`

Current version of autodoc:
https://github.com/lneuhaus/pyrpl/blob/refactor_registers/doc/sphinx/build/html/pyrpl.html

# Prepare a new pip release
First, the Readme file must be converted from Markdown to ReStructuredText to be displayed correctly on Pip. The command for this (from the pyrpl root directory) is
`pandoc --from=markdown --to=rst --output=README.rst README.md`

Next, we must build the distributions (we provide source and binary). We use
`python setup.py sdist`
and
`python setup.py bdist_wheel --universal`. 

Then, we upload the distribution using twine:
`twine upload dist/*`

