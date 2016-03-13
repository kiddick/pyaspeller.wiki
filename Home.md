run flake8

```
flake8 pyaspeller --exclude=__init__.py
```

run unittests

```
py.test --cov=pyaspeller tests
```

or

```
python -m unittest discover <test_directory>
python -m unittest discover -s <directory> -p '*_test.py'
```