# WEAPONS
**W**eb **E**ncryption **A**nalysis **P**rogram for **ON**line **S**ervices

## What is WEAPONS?
WEAPONS is a novel black-box testing tool for evaluating the completeness and
correctness of web encryption deployment which includes the deployment
of HTTPS and other web encryption-related mechanisms, namely:

* HTTPS
* HTTPS Redirection
* HSTS (HSTS directives e.g., ``max-age``, ``includeSubDomains``)
* HSTS Preload (``Preloaded``)
* Secure Cookie

## Installation
WEAPONS is implemented with Python 3.7+ and mainly built on Selenium Web Driver
(https://selenium-python.readthedocs.io/). Selenium is an open-source browser
automation framework. Please see our ``requirements.txt`` for required
dependencies. We recommend installing WEAPONS in a virtual environment
(https://docs.python.org/3/library/venv.html).


### Dependencies
Here we list our dependencies. To see the most recent updated, please refer to
``requirements.txt``.

* Python 3.7+
* Selenium (https://pypi.org/project/selenium/)
* Selenium-wire (https://pypi.org/project/selenium-wire/)
* TLDExtract (https://pypi.org/project/tldextract/)
* yattag (https://pypi.org/project/yattag/)

### Web Driver
We opt for Chromium WebDriver, so we can leverage the rich functionality of the browser engine. 
Specifically we build on top of Google Chrome Version 80.0. The WebDriver can
be downloaded from https://chromedriver.chromium.org/downloads.



### Getting Started
To run, navigate to ``src`` and 
```
$ python3 weapons.py <WEBDRIVER> <URL>
```

where
* ``<WEBDRIVER>`` is the location of unzipped downloaded webdriver (see above).
* ``<URL>`` is a URL of testing website e.g.,

```
$ python3 weapons.py webdriver/chromedriver "https://ibanking.bangkokbank.com"
```

See the [example reports](examples/) for sample output.

## Citation

If you use WEAPONS in your research, please cite the version you consulted.

### English Version

Suphannee Sivakorn, Patsita Sirawongphatsara, and Nuttaya Rujiratanapat.
[Web Encryption Analysis of Internet Banking Websites in Thailand](https://ieeexplore.ieee.org/abstract/document/9268302).
JCSSE 2020, pp. 139–144. [doi:10.1109/JCSSE49651.2020.9268302](https://doi.org/10.1109/JCSSE49651.2020.9268302)

<details>
<summary>BibTeX</summary>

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

</details>

### Thai Version (ภาษาไทย)

Suphannee Sivakorn, Nuttaya Rujiratanapat, Patsita Sirawongphatsara, Sakulchai Saramat,
Yotsapat Ruangpaisarn, and Chanond Duangpayap.
[An Empirical Study of the Internet Banking Web Encryption in Thailand](https://li01.tci-thaijo.org/index.php/researchjournal2rmutto/article/view/251996).
*Rajamangala University of Technology Tawan-ok Research Journal*, vol. 15, no. 1, pp. 97–116, June 2022.

<details>
<summary>BibTeX</summary>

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

</details>

## Questions?
Feel free to use issue to contact us for any questions, concerns as well as
report any bugs or suggest new features.
