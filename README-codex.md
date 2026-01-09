# README-codex — Distributed Message Queue (Spring Boot, Java, Gradle)

## Цель
Сгенерировать учебную распределённую очередь (DMQ) как набор Spring Boot сервисов и Java client library.
Фокус: partitions, append-only log, consumer groups, offsets, простая координация.

## Важное ограничение
Это не “конкурент Kafka”, а учебная реализация для System Design/engineering interview.

## Стек
- Java 17+, Spring Boot 3.x, Gradle
- Protocol: gRPC (предпочтительно) или HTTP + protobuf/json
- Storage: local disk (segment files), RocksDB (optional) для индексов
- Metadata/coordination: embedded RAFT (сложно) => упрощённый single coordinator (для демо)

## Модули
/modules
  /dmq-protocol (proto + generated stubs)
  /dmq-broker
  /dmq-coordinator
  /dmq-admin
  /dmq-client (producer/consumer)
  /dmq-e2e-tests
/infra/docker-compose.yml
/docs (C4)

## Минимальные сущности
- Topic(name, partitions, replicationFactor=1)
- Partition(topic, id)
- Message(offset, key, value, headers, ts)

## API (gRPC recommended)
Broker:
- Produce(topic, partition?, key, payload) -> offset
- Fetch(topic, partition, offset, maxBytes) -> messages
Coordinator:
- JoinGroup(groupId, memberId, topics) -> assignment(partitions)
- Heartbeat(groupId, memberId)
- CommitOffset(groupId, topic, partition, offset)
- FetchOffset(groupId, topic, partition)

Admin:
- CreateTopic(name, partitions)
- DescribeTopic(name)

## Реализация broker (минимум)
- Log segment files:
  - active segment append
  - index offset->filePosition
  - retention (time/size)
- Concurrency: per-partition lock/queue
- Ordering: guaranteed внутри partition
- Ack: commit after fsync (configurable)

## Реализация coordinator (минимум)
- In-memory group state + persistence (sqlite/postgres optional)
- Rebalance при join/leave/timeout
- Assignment strategy: round-robin partitions among members

## Клиенты
Producer:
- partitioner: hash(key) % partitions
- batching (optional)
Consumer:
- pull loop + commit offsets
- at-least-once semantics

## Тесты (обязательные)
- ordering within partition
- rebalance correctness
- at-least-once: consumer restart doesn’t lose messages (can duplicate)
- retention deletes old segments

## Порядок генерации
1) dmq-protocol: proto + codegen Gradle.
2) dmq-broker: segment log + produce/fetch.
3) dmq-coordinator: join/heartbeat/commit/fetch offsets.
4) dmq-client: producer/consumer abstractions.
5) dmq-admin + CLI.
6) dmq-e2e-tests: Testcontainers + запуск всех сервисов.

## Done criteria
- Локально поднимается кластер из 1 coordinator + 1 broker
- producer публикует, consumer читает
- offsets сохраняются и восстанавливаются после рестарта consumer
