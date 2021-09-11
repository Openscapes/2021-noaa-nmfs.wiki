## Readme

`Readme.md` is shown at the bottom of a GitHub repo and can be minimal or complex. Note, for an organization you should give some thought to standardizing the content of your Readme's and including a disclaimer at the bottom. See the Fisheries Integrated Toolbox example.

* [EPA CMAQ repo](https://github.com/USEPA/CMAQ) Links to documentation, DOIs, past releases, installation instructions for EPA's [CMAQ](https://www.epa.gov/cmaq) modeling system.
* [CISA Sparrow repo](https://github.com/cisagov/Sparrow)
* [USGS PEST++](https://github.com/usgs/pestpp)
* Here is a Python example from USGS [geomag-algorithms](https://github.com/usgs/geomag-algorithms) and [groundmotion-processing](https://github.com/usgs/groundmotion-processing)
* [NPS acoustics])https://github.com/nationalparkservice/acoustic_discovery) example with lots of images.

## GitHub wiki

* [EPA API tool](https://github.com/USEPA/USEEIO_API), [EPA useeior package](https://github.com/USEPA/useeior/wiki). 
* [College scorecard](https://github.com/RTICWDT/college-scorecard/wiki)

## **pkgdown**

## **bookdown**

## Other

Another common way to include documentation is a folder with the documentation (in whatever format you want) with links to that from the Readme file or GitHub Pages.

* [EPA CMAQ repo](https://github.com/USEPA/CMAQ) has a folder called `DOCS` in the repo which holds documentation in markdown format, `.md`. The Readme points to those files and because they are markdown, you see them as formatted (not raw) text.
* [USGS shakemap](http://usgs.github.io/shakemap/) created a webpage which is kept in the `docs` folder. GitHub Pages then points to that folder.
* [Sphinx](http://sphinx-doc.org/) documentation is used by Python users and is a bit like **bookdown** in appearance but uses a different markup language (rst). Here are examples from [USGS geobipy](https://usgs.github.io/geobipy/) and [gmprocess](https://gmprocess.readthedocs.io/en/latest/index.html). The html output is put in the `docs` folder and GitHub Pages is pointed to that.

