# WEAPONS

**W**eb **E**ncryption **A**nalysis **P**rogram for **ON**line **S**ervices

[![Latest version tag](https://img.shields.io/github/v/tag/ssivakorn/WEAPONS?label=version)](https://github.com/ssivakorn/WEAPONS/tags)
[![MIT license](https://img.shields.io/github/license/ssivakorn/WEAPONS)](LICENSE)
[![Original setup with Python 3.7+](https://img.shields.io/badge/Original%20setup-Python%203.7%2B-3776AB?logo=python&logoColor=white)](#installation)
[![Chrome browser](https://img.shields.io/badge/Browser-Chrome-4285F4?logo=googlechrome&logoColor=white)](#installation)
[![Last commit](https://img.shields.io/github/last-commit/ssivakorn/WEAPONS)](https://github.com/ssivakorn/WEAPONS/commits/main/)

[![IEEE JCSSE 2020 paper](https://img.shields.io/badge/IEEE-JCSSE%202020-00629B)](https://doi.org/10.1109/JCSSE49651.2020.9268302)
[![RMUTTO Research Journal 2022 article](https://img.shields.io/badge/RMUTTO-Journal%202022-darkgreen)](https://li01.tci-thaijo.org/index.php/researchjournal2rmutto/article/view/251996)

## What is WEAPONS?

WEAPONS is a Python research tool that records HTTP responses during a Chrome
page load and summarizes them in an HTML report. The report groups responses
by domain and highlights HTTP Strict Transport Security (HSTS) headers.

You can [explore the sample reports](examples/) without installing WEAPONS.
The [research papers](#citation) describe the broader study of internet banking
websites in Thailand.

## Installation

The original research setup used Python 3.7+ and Chrome 80. Compatibility
with current browsers and Python releases has not been verified. The
[dependency list](requirements.txt) pins Selenium, Selenium Wire, and the
other Python packages used by the project.

From the repository root, create a virtual environment and install the
dependencies. These commands use a macOS or Linux shell.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

You also need Google Chrome and a compatible ChromeDriver executable.

## Getting Started

Use a site you own or have permission to test. From the repository root,
replace the first argument with the path to ChromeDriver and the second
with your site's full URL.

```sh
python src/weapons.py /path/to/chromedriver "https://your-site.example"
```

## Reading the report

WEAPONS prints the report filename when it finishes. Open the file in your
browser from the directory where you ran the command. For example, the URL
above produces `your-site.example.html`.

Reports use the requested hostname, without the port, path, or query string.
**Running WEAPONS again for the same hostname overwrites the previous report.**
Save a copy first if you want to compare runs.

| Report section | What it contains |
| --- | --- |
| Strict Transport Security | Unique combinations of host and HSTS header value observed under the requested site's registered domain. |
| Response Headers | URLs, HTTP status codes, and response headers for that domain and its subdomains. |
| Other Response Headers | The same details for responses from other domains. |

The report includes only requests that received a response during the capture.
An empty HSTS section means no matching header was observed in that capture.
The tool does not check browser preload lists or automatically grade redirect
and cookie policies.

**Before sharing a report**, remove cookie values, tokens, and sensitive URL
parameters. The report includes full response headers, including `Set-Cookie`.

## License

WEAPONS is available under the [MIT License](LICENSE).

## Citation

If you use WEAPONS in your research, please cite the version you consulted.

### English Version

Suphannee Sivakorn, Patsita Sirawongphatsara, and Nuttaya Rujiratanapat.
[Web Encryption Analysis of Internet Banking Websites in Thailand](https://ieeexplore.ieee.org/abstract/document/9268302).
JCSSE 2020, pp. 139–144. [doi:10.1109/JCSSE49651.2020.9268302](https://doi.org/10.1109/JCSSE49651.2020.9268302)

**BibTeX**

```bibtex
@inproceedings{sivakorn2020web,
  author    = {Sivakorn, Suphannee and
               Sirawongphatsara, Patsita and
               Rujiratanapat, Nuttaya},
  title     = {Web Encryption Analysis of Internet Banking Websites in {Thailand}},
  booktitle = {2020 17th International Joint Conference on Computer Science and Software Engineering (JCSSE)},
  year      = {2020},
  pages     = {139--144},
  doi       = {10.1109/JCSSE49651.2020.9268302}
}
```

### Thai Version (ภาษาไทย)

Suphannee Sivakorn, Nuttaya Rujiratanapat, Patsita Sirawongphatsara, Sakulchai Saramat,
Yotsapat Ruangpaisarn, and Chanond Duangpayap.
[An Empirical Study of the Internet Banking Web Encryption in Thailand](https://li01.tci-thaijo.org/index.php/researchjournal2rmutto/article/view/251996).
*Rajamangala University of Technology Tawan-ok Research Journal*, vol. 15, no. 1, pp. 97–116, June 2022.

**BibTeX**

```bibtex
@article{sivakorn2022empirical,
  author    = {Sivakorn, Suphannee and
               Rujiratanapat, Nuttaya and
               Sirawongphatsara, Patsita and
               Saramat, Sakulchai and
               Ruangpaisarn, Yotsapat and
               Duangpayap, Chanond},
  title     = {An Empirical Study of the Internet Banking Web Encryption in {Thailand}},
  journal   = {Rajamangala University of Technology Tawan-ok Research Journal},
  year      = {2022},
  month     = jun,
  volume    = {15},
  number    = {1},
  pages     = {97--116},
  url       = {https://li01.tci-thaijo.org/index.php/researchjournal2rmutto/article/view/251996}
}
```

## Questions?

[Open an issue](https://github.com/ssivakorn/WEAPONS/issues) to ask a question,
suggest a feature, or report a bug. For bugs, include your operating system,
Python, Chrome, and ChromeDriver versions, along with the expected behavior
and any redacted error messages.
