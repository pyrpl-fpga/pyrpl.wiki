First, the Readme file must be converted from Markdown to ReStructuredText to be displayed correctly on Pip. The command for this (from the pyrpl root directory) is (after `conda install pandoc`):

`pandoc --from=markdown --to=rst --output=README.rst README.md`

Next, we must build the distributions (we provide source and binary). We use

```
python setup.py sdist
python setup.py bdist_wheel --universal
```

Then, we upload the distribution using twine:

`twine upload dist/*`

