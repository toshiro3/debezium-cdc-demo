# Debezium CDC Demo

MySQL から PostgreSQL へのリアルタイムデータ同期を Debezium CDC で実現するデモ環境です。

## 構成

| コンテナ | 役割 | ポート |
|---------|------|--------|
| mysql | ソースDB | 3306 |
| kafka | メッセージブローカー（KRaft） | 9092, 29092 |
| connect | Kafka Connect + Debezium + JDBC Sink | 8083 |
| kafka-ui | Kafkaの可視化ツール | 8080 |
| postgres | シンクDB | 5432 |

## クイックスタート

### 1. 起動

```bash
docker compose up -d --build
docker compose ps  # 全コンテナがhealthyになるまで待つ
```

### 2. Source Connector 登録

```bash
curl -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "inventory-connector",
    "config": {
      "connector.class": "io.debezium.connector.mysql.MySqlConnector",
      "tasks.max": "1",
      "database.hostname": "mysql",
      "database.port": "3306",
      "database.user": "debezium",
      "database.password": "debezium",
      "database.server.id": "184054",
      "topic.prefix": "dbserver1",
      "database.include.list": "inventory",
      "schema.history.internal.kafka.bootstrap.servers": "kafka:9092",
      "schema.history.internal.kafka.topic": "schema-changes.inventory",
      "include.schema.changes": "true",
      "time.precision.mode": "connect"
    }
  }'
```

### 3. Sink Connector 登録

```bash
curl -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "jdbc-sink-customers",
    "config": {
      "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
      "tasks.max": "1",
      "connection.url": "jdbc:postgresql://postgres:5432/cdc_sink",
      "connection.user": "postgres",
      "connection.password": "postgres",
      "topics": "dbserver1.inventory.customers",
      "table.name.format": "cdc.customers",
      "insert.mode": "upsert",
      "pk.mode": "record_key",
      "pk.fields": "id",
      "delete.enabled": "true",
      "auto.create": "false",
      "consumer.auto.offset.reset": "earliest",
      "transforms": "unwrap,extractKey",
      "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
      "transforms.unwrap.drop.tombstones": "false",
      "transforms.unwrap.delete.handling.mode": "rewrite",
      "transforms.unwrap.add.fields": "op,table,source.ts_ms",
      "transforms.extractKey.type": "org.apache.kafka.connect.transforms.ExtractField$Key",
      "transforms.extractKey.field": "id"
    }
  }'
```

### 4. 動作確認

```bash
# PostgreSQL でデータ確認
docker compose exec postgres psql -U postgres -d cdc_sink -c "
SELECT id, first_name, last_name, created_at, __op FROM cdc.customers ORDER BY id;
"

# MySQL でデータ変更
docker compose exec mysql mysql -u debezium -pdebezium inventory -e "
INSERT INTO customers (first_name, last_name, email) VALUES ('Jiro', 'Sato', 'jiro@example.com');
"

# PostgreSQL で同期確認
docker compose exec postgres psql -U postgres -d cdc_sink -c "
SELECT id, first_name, last_name, created_at, __op FROM cdc.customers ORDER BY id;
"
```

## UI

- Kafka UI: http://localhost:8080

## Connector 管理

```bash
# 一覧
curl http://localhost:8083/connectors | jq

# ステータス確認
curl http://localhost:8083/connectors/inventory-connector/status | jq
curl http://localhost:8083/connectors/jdbc-sink-customers/status | jq

# 削除
curl -X DELETE http://localhost:8083/connectors/inventory-connector
curl -X DELETE http://localhost:8083/connectors/jdbc-sink-customers
```

## クリーンアップ

```bash
docker compose down -v
```

## 日付型の注意点

MySQLの日付型によって設定が異なります。

| MySQL 型 | 推奨設定 |
|----------|---------|
| DATETIME | Source に `time.precision.mode: connect` |
| TIMESTAMP | Sink に SMT（TimestampConverter）を追加 |

詳細は記事を参照してください。
