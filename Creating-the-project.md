1. Install pipenv globally using (only if you dont have):

```bash
brew install pipenv
```

1. Create the virtual enviroment with pipenv:

```bash
pipenv install
```

It will generate 2 files

- Pipfile: similar to package.json
- Pipfile.lock : similtar to yarn.lock
1. Running Your Application in the Virtual Environment and deactivating

```bash
pipenv shell
exit
```

1. Installing dependencias

```bash
pipenv install flask
```