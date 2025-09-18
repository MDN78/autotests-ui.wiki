Welcome to the autotests-ui wiki!


Но если все же хочется с нуля завести пустую ветку, это можно сделать так:

`git checkout` --orphan gh-pages  
`git rm -rf .`  
`git commit --allow-empty -m "init empty branch"`

`git push origin gh-pages`

Но повторюсь: для работы CI/CD это не обязательно