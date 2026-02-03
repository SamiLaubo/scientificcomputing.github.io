# Create an installable package with CLI
*See [Create an installable package](./python-packaging) for a basic git repo and package structure.*

In this section we will cover how to make an installable Python package with a Command-Line Interface (CLI). The package can then be used in two ways:  
- as a normal python package `import package`  
- from the command line as an executable, easily integrated into pipelines (Snakemake etc.)

This setup makes the code easily reusable for you and others without having to copy or modify scripts.


## Repository structure
The root structure of your repository would like this
```
├── .git
├── README.md
├── LICENSE
├── pyproject.toml
└── src
    └── name_of_package
        ├── __init__.py
        └── clients
            ├── __init__.py
            └── example_client.py
        └── example_script.py
```
The package can be used as normal in python with `import name_of_package; name_of_package.example_script.func()`. `example_client.py` is a script which parses arguments from the command line and calls `func()` in `example_script.py`. An example of these files could be

```python
# example_script.py
def add_numbers(a, b):
    print(a+b)
```


```python
# example_client.py
import argparse
from name_of_package.example_script import add_numbers

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "--number1",
        help="An integer number",
        type=int,
    )
    parser.add_argument(
        "--number2",
        help="Another integer number",
        type=int,
    )

    args = parser.parse_args()

    add_numbers(args.number1, args.number2)

if __name__ == "__main__":
    main()
```



### `pyproject.toml`
The pyproject.toml file architects the package, including the executables.

An example is
```toml
[build-system] # Require setuptool version due to https://github.com/pypa/setuptools/issues/2938
requires = ["setuptools>=61.0.0", "wheel"]

[project]
name = "package_name"
version = "1.0.0.dev0"
description = "Desription of package"
authors = [{ name = "author", email = "author@mail.com" }]
license = { file = "LICENSE" }
readme = "README.md"
dependencies = [ # List of dependecies in package
    "numpy",
    "nibabel"
]

[tool.setuptools.packages.find]
where = ["src"]

[project.scripts]
name_of_package-add_numbers = "name_of_package.clients.example_client:main"

[project.optional-dependencies]
test = []
dev = ["pdbpp", "ipython", "mypy", "ruff"]
h5py = ["h5py"]
docs = [
    "jupyter-book<2.0.0",
    "jupytext",
    "ipykernel<7.0.0",     # Note: Remove once https://github.com/ipython/ipykernel/issues/1450 is in a release
    "sphinx-codeautolink",
]
all = ["name_of_package[test,dev,docs]"]

[tool.pytest.ini_options]
addopts = ["--import-mode=importlib"]
testpaths = ["tests"]

[tool.mypy]
ignore_missing_imports = true
# Folders to exclude
exclude = ["docs/", "build/"]
# Folder to check with mypy
files = ["src", "tests"]

# Optional, add ruff for linting
[tool.ruff]
src = ["src", "tests", "docs"]
line-length = 100
indent-width = 4

[tool.ruff.lint]
select = [
    "F",
    "E",
    "W",
    "I001",
]

[tool.ruff.lint.isort]
known-first-party = ["name_of_package"]
known-third-party = ["numpy", "pytest"]
section-order = [
    "future",
    "standard-library",
    "third-party",
    "first-party",
    "local-folder",
]
```
Here `name_of_package-add_numbers = "name_of_package.clients.example_client:main"` will create an executable that calls the function called `main` function in the `example_client` file.

To install the package locally in editable mode run `python3 -m pip install -e .` from the root of the git repo within your Python virtual environment. Exclude `-e` for a normal install. You can now use the CLI the terminal
```
name_of_package-add_numbers --number1=7 --number2=4
```
or from a python script
```python
import name_of_package

name_of_package.example_script.add_numbers(7, 4)
```

