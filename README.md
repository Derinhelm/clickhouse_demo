# Сегментирование и репликация

Примеры взяты из официального репозитория ClickHouse:

https://github.com/ClickHouse/examples.git

Путь к файлам в репозитории: examples/docker-compose-recipes/recipes

## Теоретический материал

Два независимых механизма решают две разные задачи:

- **Репликация** — отказоустойчивость и сохранность данных. Если сервер выйдет из строя, данные останутся на копии.
- **Сегментирование** (шардирование) — масштабирование. Когда данные не помещаются на одну машину или один сервер не справляется с нагрузкой, таблица делится на части .

**Реплика** — это копия данных. Минимум одна реплика существует всегда. Вторая реплика нужна для работоспособности при потере сервера.

**Шард** (сегмент) — это часть данных таблицы. Каждый шард содержит уникальный набор строк, который не пересекается с другими шардами. Главное отличие от репликации: **при потере шарда теряется часть данных**.

Шард может состоять из нескольких реплик. Тогда:

- Данные **разделены** между шардами (сегментирование).
- Внутри каждого шарда данные **дублированы** (репликация).

| Имя | Шардов | Реплик в шарде | Что даёт |
|-----|--------|----------------|----------|
| `1S_2R` | 1 | 2 | Только отказоустойчивость |
| `2S_1R` | 2 | 1 | Только масштабирование |
| `2S_2R` | 2 | 2 | И то, и другое |

## Система с репликацией и без сегментирования (1S_2R)

Директория cluster_1S_2R: два контейнера для хранения одинаковых данных, три - для синхронизации.

Используется один шард и две реплики. В конфигурационных файлах задан одинаковый номер шарда и разные номера реплик.
cluster_1S_2R/fs/volumes/clickhouse-01/etc/clickhouse-server/config.d/config.xml:
```
        <shard>01</shard>
        <replica>01</replica>
        <cluster>cluster_1S_2R</cluster>
```

cluster_1S_2R/fs/volumes/clickhouse-02/etc/clickhouse-server/config.d/config.xml:
```
        <shard>01</shard>
        <replica>02</replica>
        <cluster>cluster_1S_2R</cluster>
```

### Демо

Включение кластера, выключение контейнера

![1S_2R](docs/1s_2r.png)


```
cd cluster_1S_2R
docker compose up -d
```

Перед последней командой необходимо убедиться в работоспособности всех контейнеров (docker ps -a).

Создаются 2 контейнера для хранения данных и 3 для синхронизации данных (keeper).
```
 ✔ Network cluster_1s_2r_default  Created
 ✔ Container clickhouse-keeper-03 Started
 ✔ Container clickhouse-keeper-01 Started
 ✔ Container clickhouse-keeper-02 Started
 ✔ Container clickhouse-02        Started
 ✔ Container clickhouse-01        Started
```

Проверка контейнеров и открытие clickhouse-client в одном из контейнеров для данных:
```
docker ps -a
docker compose exec clickhouse-01 clickhouse-client
```

Внутри контейнера создание "реальных" таблиц с данными (events_local) и таблиц-маршрутизаторов (events):
```
CREATE TABLE events_local ON CLUSTER cluster_1S_2R (
    id UInt32, msg String
) ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/{uuid}', '{replica}')
ORDER BY id;

CREATE TABLE events ON CLUSTER cluster_1S_2R AS events_local
ENGINE = Distributed('cluster_1S_2R', 'default', 'events_local', id);

INSERT INTO events SETTINGS distributed_foreground_insert = 1 VALUES (1, 'a'), (2, 'b');
```

Проверка появления данных в другом контейнере (на другой ноде):
```
docker compose exec clickhouse-02 clickhouse-client
```
внутри
```
SELECT * FROM events;
   ┌─id─┬─msg─┐
1. │  1 │ a   │
2. │  2 │ b   │
   └────┴─────┘
SELECT * FROM events_local;
   ┌─id─┬─msg─┐
1. │  1 │ a   │
2. │  2 │ b   │
   └────┴─────┘

```

Остановка одной реплики: docker stop clickhouse-02

Проверка получения данных с оставшейся реплики:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM events"
1	a
2	b
```
Добавление данных на оставшуюся реплику:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "INSERT INTO events SETTINGS distributed_foreground_insert = 1 VALUES (3, 'c');"
```
и проверка их добавления:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM events_local"
3	c
1	a
2	b
```

Включение остановленной реплики:
```
docker start clickhouse-02
```
Проверка появления данных на заново включенной реплике:
```
docker compose exec clickhouse-02 clickhouse-client --query "SELECT * FROM events_local"
3	c
1	a
2	b
```


Выключение кластера:
```
docker compose down -v --remove-orphans
```

## Система без репликации и с сегментированием (2S_1R)


```
cd cluster_2S_1R
docker compose up -d
```


## Система с репликацией и с сегментированием (2S_2R)






