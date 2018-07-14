## Deploy
1. login and accept google account.
```
gcloud init
```

2. move into application directory.

3. deploy application.
```
gcloud app deploy
```

4. browse application.
```
gcloud app browse
```

## Settings
* app.yaml
  * [reference document](https://cloud.google.com/appengine/docs/standard/python/config/appref)
  * examples:
    * python-docs-samples - flask - hello_world
```
runtime: python27
api_version: 1
threadsafe: true

handlers:   # routing settings
- url: /.*
  script: main.app

libraries:  # dependent library settings
- name: flask
  version: 0.12
```