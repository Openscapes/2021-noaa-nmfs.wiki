Government agencies use some kind of public domain license, but which one used varies a bit. For NOAA Fisheries products, see the material in the Fisheries Integrated Toolbox. This group has been working the last couple years on developing boilerplate disclaimers and licenses for NMFS open source products.

## Licenses

Work of the United States government that is done by US federal employees as part of their official duties is [in the public domain](https://fairuse.stanford.edu/overview/public-domain/welcome/#us_government_works) within the United States of America and cannot be copyrighted. Code (or anything else) developed by US federal employees should have a notice that the work is in the public domain. Additionally it is common to waive copyright and related rights in the work worldwide through the CC0 1.0 Universal public domain dedication.

There are two main licenses used for products by federal agencies (or their employees) on GitHub: Creative Commons license (CC0-1.0) and the GNU General Public License v3. [CC0-1.0 is a very broad declaration of public domain](https://creativecommons.org/publicdomain/zero/1.0/) while [GPL-3 is explicit about derivative works and how those works must retain an open source license](https://www.gnu.org/licenses/gpl-3.0.en.html).

* The [NOAA Fisheries Integrated Toolbox](https://noaa-fisheries-integrated-toolbox.github.io/) recommends [GPL-3](https://github.com/nmfs-fish-tools/Resources/blob/master/LICENSE) over CC0-1.0 since the latter is not designed specifically for software. An [additional note](https://github.com/nmfs-fish-tools/Resources/blob/master/LICENSE.md) is added to clarify that the material is a US Government work. See their [Resources](https://github.com/nmfs-fish-tools/Resources) repository.
* Other [NOAA Affiliated GitHub organizations](https://github.com/NOAAGov/NOAA-Affiliated-Projects) use a mix of GPL-3 and CC0-1.0.
* USGS uses [CC0-1.0 License + additional info](https://github.com/usgs/best-practices/blob/master/LICENSE.md)
* EPA seems to use CC0-1.0 License, e.g. [useeior](https://github.com/USEPA/useeior)
* CISA also seems to use CC0-1.0 License, e.g. [Sparrow](https://github.com/cisagov/Sparrow#license)
* Dept of Labor also uses CC0-1.0 License + additional info, e.g. [ableist language app](https://github.com/USDepartmentofLabor/ableist-language-detector/blob/main/LICENSE.md)
* NASA uses [Apache 2.0](https://github.com/nasa/astrobee/blob/master/LICENSE) mostly
* GSA uses [CC0-1.0 License](https://github.com/18F/fedramp-data#public-domain)
* I use [CC0-1.0](https://github.com/nwfsc-timeseries/MARSS/blob/master/License.md) with a note at the top that the work is a US federal government work by US federal employees as part of their official duties.

## Disclaimers

Besides the license, code from federal agencies should also have a disclaimer that the code is 'as is' and the user assumes responsibility for its use. 

* The Fisheries Integrated Toolbox has a [Disclaimer](https://github.com/nmfs-fish-tools/Resources/blob/master/Disclaimer.md) for US Government products in its [Resources](https://github.com/nmfs-fish-tools/Resources) repo.
* The repos on the EPA organization use a few different (albeit similar) disclaimers. [Generic](https://github.com/USEPA/CMAQ#epa-disclaimer),  [GitHub specific](https://github.com/USEPA/useeior#disclaimer).
* [CISA repos](https://github.com/cisagov/Sparrow#legal-disclaimer) have a bit of an ad hoc disclaimer.

## Code of Conduct

Read about why it is important to have code of conduct for your GH organization (and repos for open source products) and how to manage conduct to support better collaborative communities: [Contributor Covenant](https://www.contributor-covenant.org/).

* The Fisheries Integrated Toolbox has a [Code of Conduct](https://github.com/nmfs-fish-tools/Resources/blob/master/CODE_OF_CONDUCT.md) in its [Resources](https://github.com/nmfs-fish-tools/Resources) repo.  How to use? You put this in your repo, here's an example from the [Toolbox](https://github.com/nmfs-fish-tools/SSMSE) and put a link in your websites. If you are using **pkgdown**, it should be pretty easy to modify `_pkgdown.yml` to add this.

## Contributing to the repo

Here are the typical ways that repo owners convey how people can contribute.

* Supply contact information (critical)
* Add a link to the GitHub repo issues page. **This is the most common approach**. 
* Add a `CONTRIBUTING` document to repo. The Fisheries Integrated Toolbox has a [Contributing](https://github.com/nmfs-fish-tools/Resources/blob/master/CONTRIBUTING.md) document in its [Resources](https://github.com/nmfs-fish-tools/Resources) repo.  How to use? You put this in your repo. Here's an example from the [Toolbox](https://github.com/nmfs-fish-tools/SSMSE) and put a link in your websites. Some groups pin this info in their issues list.

   *Note* I personally do not have detailed info like the Fisheries Integrated Toolbox does on how to use GitHub issues on my big CRAN R package [MARSS](https://cran.r-project.org/package=MARSS) or any others. I have found that the questions that people post are super helpful to me and to other users, so I don't want to discourage people from posting questions and I want my responses there on the issue thread. I just add an appropriate label, like `question` (and `bug` or `enhancement`) and then close the issue once the question is resolved.

## Citation

If your work is something people cite, like a report or a software package, add a `CITATION.md` file or add citation information to the `Readme.md` file. You can create a [DOI](https://github.com/Openscapes/2021-noaa-nmfs/wiki/8-DOIs) for software. Not all repositories are things that someone would cite however so this is not something one always adds.

## Derivation work and use

In some cases, you might want to add a statement about "fair use" and "fair attribution" to your repo. That really depends on what the repo is about. I tend to add this when I am sharing teaching material and I want to be clear that it is fine to copy the repo material and re-work it for other uses.
