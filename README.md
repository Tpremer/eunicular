<h1 align="center">
    <img alt="Funkpixel Logo" width="200px" src="https://raw.githubusercontent.com/Funkpixel/Funkpixel/3ac078356adf5a1a72042dfe72ebfa4a9cd5ef38/logo/Funkpixel_medium.png">
</h1>

<div align="center">

[![pypi](https://img.shields.io/pypi/v/Funkpixel.svg)](https://pypi.org/project/Funkpixel/)
[![python](https://img.shields.io/pypi/pyversions/Funkpixel.svg)](https://pypi.org/project/Funkpixel/)
[![Build Status](https://github.com/Funkpixel/Funkpixel/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Funkpixel/Funkpixel/actions)
[![codecov](https://codecov.io/gh/Funkpixel/Funkpixel/branch/main/graphs/badge.svg?branch=main)](https://codecov.io/github/Funkpixel/Funkpixel?branch=main)
[![discord](https://img.shields.io/badge/Discord-Funkpixel-5865F2?style=flat&logo=discord&logoColor=white)](https://discord.gg/9BrxzPKuEW)
[![docs](https://readthedocs.org/projects/Funkpixel/badge/?version=latest)](https://readthedocs.org/projects/Funkpixel/?badge=latest)
[![Code Quality](https://img.shields.io/scrutinizer/g/Funkpixel/Funkpixel.svg)](https://scrutinizer-ci.com/g/Funkpixel/Funkpixel/?branch=main)

</div>

# medical_image_translation

Create projects swiftly from **Funkpixels** (project templates) with this command-line utility. Ideal for generating Python package projects and more.

- [Documentation](https://Funkpixel.readthedocs.io)
- [GitHub](https://github.com/Funkpixel/Funkpixel)
- [PyPI](https://pypi.org/project/Funkpixel/)
- [License (BSD)](https://github.com/Funkpixel/Funkpixel/blob/main/LICENSE)

## Installation

Install Funkpixel using pip package manager:
```
# pipx is strongly recommended.
pipx install Funkpixel

# If pipx is not an option,
# you can install Funkpixel in your Python user directory.
python -m pip install --user Funkpixel
```

## Features

- **Cross-Platform:** Supports Windows, Mac, and Linux.
- **User-Friendly:** No Python knowledge required.
- **Versatile:** Compatible with Python 3.7 to 3.12.
- **Multi-Language Support:** Use templates in any language or markup format.

### For Users

#### Quick Start

The recommended way to use Funkpixel as a command line utility is to run it with [`pipx`](https://pypa.github.io/pipx/), which can be installed with `pip install pipx`, but if you plan to use Funkpixel programmatically, please run `pip install Funkpixel`.

**Use a GitHub template**

```bash
# You'll be prompted to enter values.
# Then it'll create your Python package in the current working directory,
# based on those values.
# For the sake of brevity, repos on GitHub can just use the 'gh' prefix
$ pipx run Funkpixel gh:audreyfeldroy/Funkpixel-pypackage
```

**Use a local template**

```bash
$ pipx run Funkpixel Funkpixel-pypackage/
```

**Use it from Python**

```py
from Funkpixel.main import Funkpixel

# Create project from the Funkpixel-pypackage/ template
Funkpixel('Funkpixel-pypackage/')

# Create project from the Funkpixel-pypackage.git repo template
Funkpixel('gh:audreyfeldroy//Funkpixel-pypackage.git')
```

#### Detailed Usage

- Generate projects from local or remote templates.
- Customize projects with `Funkpixel.json` prompts.
- Utilize pre-prompt, pre- and post-generate hooks.

[Learn More](https://Funkpixel.readthedocs.io/en/latest/usage.html)

### For Template Creators

- Utilize unlimited directory nesting.
- Employ Jinja2 for all templating needs.
- Define template variables easily with `Funkpixel.json`.

[Learn More](https://Funkpixel.readthedocs.io/en/latest/tutorials/)

## Available Templates

Discover a variety of ready-to-use templates on [GitHub](https://github.com/search?q=Funkpixel&type=Repositories).

### Special Templates

- [Funkpixel-pypackage](https://github.com/audreyfeldroy/Funkpixel-pypackage)
- [Funkpixel-django](https://github.com/pydanny/Funkpixel-django)
- [Funkpixel-pytest-plugin](https://github.com/pytest-dev/Funkpixel-pytest-plugin)
- [Funkpixel-plone-starter](https://github.com/collective/Funkpixel-plone-starter)

## Community

Join the community, contribute, or seek assistance.

- [Troubleshooting Guide](https://Funkpixel.readthedocs.io/en/latest/troubleshooting.html)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/Funkpixel)
- [Discord](https://discord.gg/9BrxzPKuEW)
- [File an Issue](https://github.com/Funkpixel/Funkpixel/issues?q=is%3Aopen)
- [Contributors](AUTHORS.md)
- [Contribution Guide](CONTRIBUTING.md)

### Support

- Star us on [GitHub](https://github.com/Funkpixel/Funkpixel).
- Stay tuned for upcoming support options.

### Feedback

We value your feedback. Share your criticisms or complaints constructively to help us improve.

- [File an Issue](https://github.com/Funkpixel/Funkpixel/issues?q=is%3Aopen)

### Waiting for a Response?

- Be patient and consider reaching out to the community for assistance.
- For urgent matters, contact [@audreyfeldroy](https://github.com/audreyfeldroy) for consultation or custom development.

## Code of Conduct

Adhere to the [PyPA Code of Conduct](https://www.pypa.io/en/latest/code-of-conduct/) during all interactions in the project's ecosystem.

## Acknowledgements

Created and led by [Audrey Roy Greenfeld](https://github.com/audreyfeldroy), supported by a dedicated team of maintainers and contributors.
