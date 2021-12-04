https://git-scm.com/download/win

Инициализация репозитория в папке проекта
```
git init
```
Подключаем удаленный репозиторий
```
git remote add origin https://github.com/terseee/camunda-calculator.git
```
Устанавливаем основную и текущую ветку репозитория
```
git branch -M main
```
Добавляем файлы в индекс репозитория
```
git add .
```
Делаем первый коммит
```
git commit -m "Initial commit"
```
Отправляем изменения в удаленный репозиторий
```
git push -u origin main
```
