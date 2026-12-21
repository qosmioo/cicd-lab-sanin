# Задание 00. Настройка окружения

**Цель:** убедиться, что приложение работает у вас локально, прежде чем
автоматизировать его проверку.

## Шаги

1. Создайте свою копию репозитория: **Use this template** → Create a new repository.
   Склонируйте её:
   ```bash
   git clone <url-вашей-копии> && cd cicd-lab-*
   ```

2. Установите зависимости и запустите тесты:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r app/requirements.txt
   pytest app/tests -v
   ```

3. Соберите Docker-образ и запустите приложение:
   ```bash
   docker build -t calc-app app/
   docker run -d --name calc-app -p 5000:5000 calc-app
   curl "http://localhost:5000/calc?op=mul&a=6&b=7"
   curl "http://localhost:5000/health"
   ```

4. Остановите контейнер: `docker rm -f calc-app`

## Критерий выполнения

- `pytest` выводит `5 passed`
- `curl .../calc?op=mul&a=6&b=7` возвращает `{"result":42.0}`
- `curl .../health` возвращает `{"status":"ok"}`

## Вопросы для самопроверки

1. Что делает `pytest.ini` в корне репозитория? Попробуйте удалить его и
   запустить тесты — что изменится и почему?
2. Какие слои есть в Dockerfile и почему `requirements.txt` копируется отдельно?

## Отчёт

Локально на Python 3.12.15 получил

```console
$ pytest app/tests -v
5 passed in 0.01s
$ curl 'http://127.0.0.1:5000/calc?op=mul&a=6&b=7'
{"result":42.0}
$ curl http://127.0.0.1:5000/health
{"status":"ok"}
```

Отдельно прогнал `pytest -c /dev/null -p no:cacheprovider app/tests -v`, чтобы исключить настройки из `pytest.ini`. До самих тестов дело не дошло.

```text
E   ModuleNotFoundError: No module named 'calculator'
```

Путь до тестов я и так передал аргументом. А вот без `pythonpath = app` pytest не нашёл `calculator.py`. За поиск тестов при запуске без аргументов отвечает `testpaths`.

В Dockerfile поверх `python:3.12-slim` создаётся рабочая директория `/srv`, копируется список зависимостей, ставятся пакеты и только потом копируются два файла с кодом. Получается, если я меняю одну строчку в калькуляторе, заново ставить Flask и остальные зависимости не придётся. `EXPOSE` и `CMD` задают порт и команду запуска.
