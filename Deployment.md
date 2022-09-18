# How to do a deployment using twine

1) Ensure that `README.rst` hash LF line endings. (Twine bug on Windows)

2) Update `setup.py` to a new version. Do same for all `__init__.py` and `pydoro_tui.py` Commit and push it.

3) Create a git tag and push it (Same as the version in previous step)
```
git tag -a "0.1.4" -m "Using emoji tomatoes"
git push --tags
```

4) Create distributions 
```
python setup.py sdist bdist_wheel bdist_egg
```

5) Check with twine
```
twine check dist/*
```

6) Upload using twine
```
twine upload dist/*
```

7) Create exe
```
make_exe
```

8) Upload exe to github release and add a description.