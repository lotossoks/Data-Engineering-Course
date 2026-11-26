# Data Engineering Course

## Как запустить домашку 1

```bash
cd "Домашка 1/store_hse"
```
```bash
docker compose down -v && docker compose up -d
docker compose logs -f loader
```

```bash
docker compose run --rm dbt deps
docker compose run --rm dbt build
```

Ожидается `ERROR=0`. Допустим известный `WARN` теста `assert_no_overpayment`: у заказа 113 два успешных списания по 200 при стоимости заказа 200.

## Как запустить домашку 2

Нужен запущенный Docker. Стенд (Postgres, MinIO, Spark, Jupyter, ubuntu-vm) лежит в `Домашка 2/stand`, код пайплайна — в `Домашка 2/store_hse/spark`.

```bash
cd "Домашка 2/stand"
cp .env.example .env
docker buildx build --target jupyter -t de-practice-7/jupyter:latest .
docker buildx build --target ubuntu-vm -t de-practice-7/ubuntu-vm:latest .
docker compose up -d
```

Бакет сам не создаётся: откройте консоль MinIO `http://localhost:9001` (`minioadmin` / `minioadmin`) и создайте бакет `de-course`.

Запуск пайплайна raw → staging → intermediate → marts с автопроверками за две даты (2026-03-05 и 2026-03-06):

```bash
bash "Домашка 2/store_hse/spark_check/runner.sh"
```

Ожидается `RUNNER FINISHED: все прогоны (2026-03-05 2026-03-06) успешно завершены`. Лог проверок — `Домашка 2/store_hse/spark_check/checks.log`. 
