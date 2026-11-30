# Устранение неполадок

## Compose не запускается

Убедитесь, что Docker Engine запущен, а рядом с `docker-compose.yml` создан локальный `.env` на основе `.env.example`. Замените демонстрационные пароли и ключи. Не публикуйте содержимое `.env` в Issues.

Проверьте конфигурацию и переменные:

```bash
docker compose config --quiet
docker compose up --build -d
docker compose ps
```

Если Compose сообщает о незаданной переменной, проверьте её имя в `.env.example`. Если не удаётся скачать образ, проверьте сетевой доступ к Docker registry и повторите pull образов инфраструктуры:

```bash
docker compose pull rabbitmq customer-db order-db product-db jaeger otel-collector prometheus grafana
```

## Сервис завершился или не стал healthy

Посмотрите состояние и последние логи:

```bash
docker compose ps -a
docker compose logs --tail=200 customer-db customer-service
```

Для диагностики других частей стека используйте имена Compose-сервисов: `order-db`, `order-service`, `product-db`, `product-service`, `aggregator`, `rabbitmq`, `otel-collector`, `prometheus`, `grafana` и `jaeger`. В полном стеке работают три SQL Server и observability-сервисы; выделите Docker не менее 8 GB RAM.

## Ошибка подключения к SQL Server или миграции

Проверьте, что SQL Server стал healthy, и изучите его лог:

```bash
docker compose ps customer-db order-db product-db
docker compose logs --tail=200 customer-db order-db product-db
docker compose logs --tail=200 customer-service order-service product-service
```

Убедитесь, что пароли в `.env` совпадают с настройками подключения, а для каждой базы заданы runtime и migrator credentials. Приложения применяют миграции при старте отдельным migration login; runtime login не предназначен для DDL. При подключении существующей БД сначала проверьте её схему и историю миграций и сделайте резервную копию.

## RabbitMQ или доставка событий недоступны

Проверьте состояние брокера и логи publisher/consumer:

```bash
docker compose ps rabbitmq
docker compose logs --tail=200 rabbitmq order-service customer-service
```

RabbitMQ Management доступен на http://localhost:15672. Входные данные заданы в `.env` и Compose; не используйте демонстрационные credentials вне локальной разработки.

## Порт занят

Освободите занятый порт или измените соответствующее сопоставление в `docker-compose.yml`. Опубликованные порты указаны в README; SQL Server использует 1433–1435, сервисы — 5000–5003, а observability и RabbitMQ — 3000, 4317, 5672, 9090, 15672 и 16686.

## Заканчивается место на диске

Проверьте, сколько места занимают образы и volumes:

```bash
docker system df
docker image prune
```

Команда `docker compose down -v` удаляет все volumes этого Compose-проекта, включая данные баз, Prometheus и Grafana. Используйте её только если намеренно хотите сбросить локальное состояние.

## Локальный запуск без полного стека

Требования и команды локального запуска приложений приведены в разделе «Разработка» файла [README.md](README.md).
