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

Используется один шард и две реплики  (отказоустойчивость, нет масштабируемости). В конфигурационном файле cluster_1S_2R/fs/volumes/clickhouse-01/etc/clickhouse-server/config.d/config.xml:
```
        <cluster_1S_2R>
            <shard>
                <internal_replication>true</internal_replication>
                <replica>
                    <host>clickhouse-01</host>
                    <port>9000</port>
                </replica>
                <replica>
                    <host>clickhouse-02</host>
                    <port>9000</port>
                </replica>
            </shard>
        </cluster_1S_2R>
```

![1S_2R](docs/1s_2r.png)

Включение кластера, выключение контейнера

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

Используется два шарда и одна реплика (масштабируемость, нет отказоустойчивости). В конфигурационном файле cluster_2S_1R/fs/volumes/clickhouse-01/etc/clickhouse-server/config.d/config.xml:
```
        <cluster_2S_1R>
            <shard>
                <replica>
                    <host>clickhouse-01</host>
                    <port>9000</port>
                </replica>
            </shard>
            <shard>
                <replica>
                    <host>clickhouse-02</host>
                    <port>9000</port>
                </replica>
            </shard>
        </cluster_2S_1R>
```

![2S_1R](docs/2s_1r.png)

```
cd cluster_2S_1R
docker compose up -d
```

Проверка контейнеров и открытие clickhouse-client в одном из контейнеров для данных:
```
docker ps -a
docker compose exec clickhouse-01 clickhouse-client
```

Внутри контейнера создание "реальных" таблиц с данными (shard_local) и таблиц-маршрутизаторов (shard_dist):
```
CREATE TABLE shard_local ON CLUSTER cluster_2S_1R (
    id UInt32, msg String
) ENGINE = MergeTree ORDER BY id;

CREATE TABLE shard_dist ON CLUSTER cluster_2S_1R AS shard_local
ENGINE = Distributed('cluster_2S_1R', 'default', 'shard_local', id);

INSERT INTO shard_dist VALUES (0, 'a'), (1, 'b'), (2, 'c'), (3, 'd');
```

В разных контейнерах разные данные (в локальных таблицах):
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM shard_local;"
0	a
2	c
$ docker compose exec clickhouse-02 clickhouse-client --query "SELECT * FROM shard_local;"
1	b
3	d
```

В распределенной таблице - все данные, но разный порядок следования:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM shard_dist;"
0	a
2	c
1	b
3	d
$ docker compose exec clickhouse-02 clickhouse-client --query "SELECT * FROM shard_dist;"
1	b
3	d
0	a
2	c
```

Остановка второго контейнера:
```
docker stop clickhouse-02
```

Доступны только данные с работающего контейнера:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM shard_dist;"
0	a
2	c
Received exception from server (version 26.10.4):
Code: 279. DB::Exception: Received from localhost:9000. DB::Exception: All connection tries failed. Log:
```

Добавление данных через работающий контейнер:
```
docker compose exec clickhouse-01 clickhouse-client --query "INSERT INTO shard_dist VALUES (4, 'e');"
```

Восстановление второго контейнера:
```
$ docker start clickhouse-02
```

Новые данные находятся на первом контейнере, но видны из второго через распределенную таблицу:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM shard_local;"
0	a
2	c
4	e

$ docker compose exec clickhouse-02 clickhouse-client --query "SELECT * FROM shard_dist;"
1	b
3	d
0	a
2	c
4	e
```

Выключение кластера:
```
docker compose down -v --remove-orphans
```

## Система с репликацией и с сегментированием (2S_2R)


Используется 4 контейнера: два шарда и две реплики (масштабируемость, отказоустойчивость). В конфигурационном файле cluster_2S_2R/fs/volumes/clickhouse-01/etc/clickhouse-server/config.d/config.xml:
```
        <cluster_2S_2R>
            <shard>
                <internal_replication>true</internal_replication>
                <replica>
                    <host>clickhouse-01</host>
                    <port>9000</port>
                </replica>
                <replica>
                    <host>clickhouse-03</host>
                    <port>9000</port>
                </replica>
            </shard>
            <shard>
                <internal_replication>true</internal_replication>
                <replica>
                    <host>clickhouse-02</host>
                    <port>9000</port>
                </replica>
                <replica>
                    <host>clickhouse-04</host>
                    <port>9000</port>
                </replica>
            </shard>
        </cluster_2S_2R>
```

![2S_2R](docs/2s_2r.png)

```
cd cluster_2S_2R
docker compose up -d
```

Проверка контейнеров и открытие clickhouse-client в одном из контейнеров для данных (подождать несколько минут):
```
docker ps -a
docker compose exec clickhouse-01 clickhouse-client
```


```
CREATE TABLE events_local ON CLUSTER cluster_2S_2R (
    id UInt32, msg String
) ENGINE = ReplicatedMergeTree('/clickhouse/tables/{shard}/{uuid}', '{replica}')
ORDER BY id;

CREATE TABLE events ON CLUSTER cluster_2S_2R AS events_local
ENGINE = Distributed('cluster_2S_2R', 'default', 'events_local', id);

INSERT INTO events SETTINGS distributed_foreground_insert = 1
VALUES (0, 'a'), (1, 'b'), (2, 'c'), (3, 'd');
```

В локальных таблицах одинаковые данные в парах контейнеров clickhouse-01 и clickhouse-03, clickhouse-02 и clickhouse-04:
```
$ docker compose exec clickhouse-01 clickhouse-client --query "SELECT * FROM events_local;"
0	a
2	c
$ docker compose exec clickhouse-02 clickhouse-client --query "SELECT * FROM events_local;"
1	b
3	d
$ docker compose exec clickhouse-03 clickhouse-client --query "SELECT * FROM events_local;"
0	a
2	c
$ docker compose exec clickhouse-04 clickhouse-client --query "SELECT * FROM events_local;"
1	b
3	d
$ docker compose exec clickhouse-04 clickhouse-client --query "SELECT * FROM events;"
1	b
3	d
0	a
2	c
```
Выключение контейнера clickhouse-02:
```
docker stop clickhouse-02
```

Доступны все данные:
```
$ docker compose exec clickhouse-03 clickhouse-client --query "SELECT * FROM events;"
0	a
2	c
1	b
3	d
$ docker compose exec clickhouse-04 clickhouse-client --query "SELECT * FROM events;"
1	b
3	d
0	a
2	c
```



