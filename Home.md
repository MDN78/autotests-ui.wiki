# Playwright and UI coverage tools
[playwright official site](https://playwright.dev/python/)


### TESTS
tests runs  
```
python -m pytest -m "regression"
```


### Запуск автотестов на CI
Завести пустую ветку, это можно сделать так:

`git checkout --orphan gh-pages`

`git rm -rf .`  

`git commit --allow-empty -m "init empty branch"`

`git push origin gh-pages`

для работы CI/CD это не обязательно

### ui-coverage-tool  
[UI COVERAGE TOOL official GitHub](https://github.com/Nikita-Filonov/ui-coverage-tool)  

в HTML-документ сайта (тестовой среды) добавляется следующий скрипт:
```
<script src="https://nikita-filonov.github.io/ui-coverage-report/agent.global.js"></script>
```

Установка приложения:  
```
pip install ui-coverage-tool
```
Настройка проекта .env  
```
# Указываем список приложений, для которых будет измеряться покрытие
UI_COVERAGE_APPS='[
    {
        "key": "ui-course",
        "url": "https://nikita-filonov.github.io/qa-automation-engineer-ui-course/#/auth/login",
        "name": "UI Course",
        "tags": ["UI", "COURSES"],
        "repository": "https://github.com/Nikita-Filonov/qa-automation-engineer-ui-course"
    }
]'

# Папка, в которую будут сохраняться промежуточные JSON-файлы покрытия
UI_COVERAGE_RESULTS_DIR="./coverage-results"

# Файл с историей покрытия по запускам
UI_COVERAGE_HISTORY_FILE="./coverage-history.json"

# Ограничение на количество хранимых исторических записей (для отчёта в динамике)
UI_COVERAGE_HISTORY_RETENTION_LIMIT=30

# Путь к итоговому HTML-отчёту (визуальный, открывается в браузере)
UI_COVERAGE_HTML_REPORT_FILE="./index.html"

# Путь к итоговому JSON-отчёту (для интеграций и CI)
UI_COVERAGE_JSON_REPORT_FILE="./coverage-report.json"
```

генерация отчета:  
```
ui-coverage-tool save-report
```
