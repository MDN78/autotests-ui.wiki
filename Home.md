Welcome to the autotests-ui wiki!


### Запуск автотестов на CI
Завести пустую ветку, это можно сделать так:

`git checkout --orphan gh-pages`

`git rm -rf .`  

`git commit --allow-empty -m "init empty branch"`

`git push origin gh-pages`

для работы CI/CD это не обязательно

### ui-coverage-tool

Установка приложения:  
```
pip install ui-coverage-tool
```

генерация отчета:  
```
ui-coverage-tool save-report
```
