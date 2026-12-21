# Задание 04. Кэш и артефакты

**Цель:** научиться ускорять пайплайн кэшем и передавать данные между job'ами.

## Шаги

1. Создайте `.github/workflows/artifacts.yml` с **двумя** job'ами:

   **job `build`:**
   - `actions/setup-python@v5` с параметром `cache: pip` и
     `cache-dependency-path: app/requirements.txt`
   - установите зависимости, затем упакуйте код:
     `tar czf app.tar.gz app/ pytest.ini`
   - передайте архив дальше: `actions/upload-artifact@v4`
     (`name: app-package`, `path: app.tar.gz`)

   **job `test`:**
   - `needs: build` — ждёт завершения build
   - **без checkout!** Получите архив: `actions/download-artifact@v4`
     (`name: app-package`)
   - распакуйте и прогните тесты:
     `tar xzf app.tar.gz && pip install -r app/requirements.txt && pytest app/tests -v`

2. Запушьте, откройте запуск. Обратите внимание на граф сверху страницы
   запуска: `build → test` со стрелкой.

3. Прокрутите страницу запуска вниз — там секция **Artifacts** с архивом
   `app-package`, его можно скачать и проверить содержимое.

4. Запушьте ещё раз (можно пустой коммит: `git commit --allow-empty -m "rerun"`)
   и сравните время шага установки зависимостей в job `build` — со второго
   раза pip должен отработать заметно быстрее благодаря кэшу.

## Критерий выполнения

- Запуск содержит два job'а, связанные стрелкой `build → test`
- Внизу страницы запуска есть скачиваемый артефакт
- Job `test` проходит БЕЗ шага checkout — код приходит из артефакта
- Второй запуск быстрее первого (покажите разницу по времени шага install)

## Вопросы для самопроверки

1. Почему в архив обязательно нужно включить `pytest.ini`, а не только `app/`?
   (подсказка: см. вопрос 1 из задания 00)
2. По какому ключу инвалидируется pip-кэш?
3. Чем артефакт отличается от кэша? Что из них для данных, а что для скорости?

## Отчёт

Скачал `app-package` из [первой сборки](https://github.com/qosmioo/cicd-lab-sanin/actions/runs/50884833061) и посмотрел, что внутри.

```console
$ tar tzf app.tar.gz
app/
app/requirements.txt
app/app.py
app/tests/
app/tests/test_calculator.py
app/Dockerfile
app/calculator.py
pytest.ini
```

В `test` нет checkout. Распаковал этот архив и получил `5 passed`. Без `pytest.ini` потерялся бы путь до модуля калькулятора, как в задании 00.

Сравнил Install dependencies в `build`. В первый раз вышло 4 с, [во второй](https://github.com/qosmioo/cicd-lab-sanin/actions/runs/50884994258) те же 4 с, хотя в логе есть `Cache restored from key`. Посмотрел ещё три запуска, вышло [2 с](https://github.com/qosmioo/cicd-lab-sanin/actions/runs/50885157199), [3 с](https://github.com/qosmioo/cicd-lab-sanin/actions/runs/50885187099) и [3 с](https://github.com/qosmioo/cicd-lab-sanin/actions/runs/50885239404).

В ключ входят ОС, архитектура, версия Python, менеджер пакетов и хэш `app/requirements.txt`. Если поменять зависимости, поменяется и ключ. Кэш экономит время на скачивании пакетов. Без него сборка пройдёт, а вот без артефакта второй job нечего будет тестировать.
