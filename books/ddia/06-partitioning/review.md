---
lk:
  source_role: primary_source_artifact
  source_refs:
    - "Martin Kleppmann, Designing Data-Intensive Applications, chapter 6: Partitioning"
  prompt_helper: |
    Это короткий artifact по главе DDIA "Partitioning".
    Генерируй вопросы на понимание partitioning/sharding как способа распределить
    данные и нагрузку, а не на заучивание названий. Проверяй: partitioning by
    key range, hash partitioning, skewed workloads, hot spots, secondary indexes,
    local/global indexes, rebalancing partitions, fixed/dynamic partitions,
    partition assignment, request routing и parallel query execution.
  challenge_helper: |
    Для открытого вопроса давай практический мини-кейс: большой dataset,
    неравномерные ключи, рост числа узлов, secondary indexes и требования к
    чтению/записи. Нужно выбрать схему partitioning, объяснить hot spots,
    rebalancing, routing запросов и цену secondary indexes.
---

# Партиционирование

Шестая глава DDIA про то, как разрезать большой набор данных на части и
распределить эти части по разным узлам. Это часто называют sharding.

Главная мысль главы: partitioning нужно не само по себе, а чтобы большой dataset
и нагрузка на него могли расти дальше одного узла. Но как только данные
разрезаны, появляются новые вопросы: по какому признаку резать, как избежать
перекоса нагрузки, как искать по вторичным индексам, как переносить partitions
между узлами и как клиент понимает, куда отправлять запрос.

В этой главе слово partition означает часть данных. Это не network partition
из тем про сбои сети.

## 1. Partitioning и replication

Partitioning и replication решают разные задачи.

Replication делает копии одних и тех же данных на нескольких узлах. Это помогает
с availability, latency и масштабированием чтения.

Partitioning делит dataset на разные части. Каждая запись принадлежит только
одной partition, если смотреть на primary copy.

На практике их часто используют вместе:

```text
dataset
  -> partition A -> replicas A1, A2, A3
  -> partition B -> replicas B1, B2, B3
  -> partition C -> replicas C1, C2, C3
```

То есть сначала данные распределяются по partitions, а потом каждая partition
реплицируется для надежности и доступности.

Глава в основном говорит о partitioning как о логическом разбиении данных, а не
о конкретной схеме replication.

## 2. Цель partitioning

Хорошее partitioning должно распределять данные и запросы примерно равномерно.

Если одна partition получает большую часть данных или запросов, она становится
узким местом. Такая ситуация называется skew: нагрузка распределена неровно.

Самая тяжелая partition или самый горячий узел ограничивает всю систему:

- один shard хранит слишком много данных;
- один shard получает слишком много writes;
- один shard отвечает на самые частые reads;
- один popular key перегружает узел, которому принадлежит.

Главная цель - не просто "порезать таблицу", а сделать так, чтобы storage,
CPU, disk I/O и network I/O распределились между узлами.

## 3. Partitioning by key range

Первый способ - делить данные по диапазонам ключей.

Пример:

```text
partition 1: keys from A to F
partition 2: keys from G to P
partition 3: keys from Q to Z
```

Сила range partitioning: легко делать range queries. Если ключи отсортированы,
можно быстро найти все записи между двумя значениями.

Примеры запросов, которым это удобно:

- все события за период времени;
- все товары с price в диапазоне;
- все users с id между двумя значениями;
- все строки с ключами от `prefix:1000` до `prefix:1999`.

Цена - риск hot spots. Если ключ монотонно растет, например timestamp или
auto-increment id, все новые записи могут попадать в последнюю partition.

```text
old data  -> older partitions
new data  -> newest partition -> hot spot
```

Range partitioning полезен, когда нужны диапазонные чтения, но выбор ключа
должен учитывать распределение write нагрузки.

## 4. Partitioning by hash of key

Второй способ - прогнать ключ через hash function и делить уже hash space.

```text
key -> hash(key) -> partition
```

Сила hash partitioning: хорошие hash functions равномерно распределяют ключи.
Даже если исходные ключи похожи или идут подряд, hash values выглядят
перемешанными.

Это помогает избежать hot spot от монотонного ключа:

```text
user:1 -> hash -> partition 3
user:2 -> hash -> partition 1
user:3 -> hash -> partition 8
```

Цена - теряются удобные range queries по исходному ключу. Записи с соседними
ключами после hashing скорее всего окажутся в разных partitions.

Поэтому hash partitioning хорошо подходит для точечных lookup по ключу, но хуже
для запросов "дай все ключи в диапазоне".

## 5. Компромисс: compound key

Некоторые системы используют составной ключ: часть ключа участвует в
распределении, а часть сохраняет порядок внутри partition.

Упрощенно:

```text
(user_id, timestamp)
```

Можно hash-ить `user_id`, чтобы распределить пользователей по partitions, а
внутри partition хранить события пользователя по `timestamp`.

Это дает компромисс:

- данные разных пользователей распределены по узлам;
- события одного пользователя можно читать диапазоном по времени;
- запрос "все события по всем пользователям за час" все равно требует обхода
  многих partitions.

Глава показывает общий принцип: выбор partition key определяет, какие запросы
становятся локальными, а какие превращаются в scatter/gather по нескольким
узлам.

## 6. Skewed workloads и hot spots

Даже hash partitioning не гарантирует равномерную нагрузку, если один ключ сам
по себе очень горячий.

Пример: celebrity user, popular product, viral post или общий counter. Если все
запросы идут к одному key, hashing честно отправит этот key в одну partition.
Эта partition станет hot spot.

Возможные приемы:

- добавить случайный prefix/suffix к горячему ключу и разбить его на несколько
  под-ключей;
- распределить writes по нескольким shards, а при read собрать результат;
- отдельно обрабатывать известные hot keys;
- выбирать partition key так, чтобы он отражал реальную нагрузку, а не только
  форму данных.

Но это не бесплатное улучшение. Если hot key искусственно разбит на несколько
частей, чтение и агрегация становятся сложнее. Например counter нужно суммировать
из нескольких мест.

DDIA не сводит проблему к "используй hash". Главный урок: равномерность данных
и равномерность запросов - разные вещи.

## 7. Secondary indexes

Partitioning по primary key хорошо отвечает на запрос:

```text
get by primary key
```

Но приложения часто хотят искать по другим полям:

- товары по цвету;
- объявления по категории;
- пользователи по email;
- заказы по status;
- события по timestamp.

Такие поля требуют secondary indexes. В partitioned system secondary indexes
становятся сложнее, потому что индекс тоже нужно где-то хранить и обновлять.

Глава разбирает два основных варианта: index by document и index by term.

## 8. Local secondary index: by document

Index by document означает: каждая partition хранит secondary index только для
тех документов или строк, которые лежат в этой partition.

```text
partition A:
  data for keys in A
  local index by color for keys in A

partition B:
  data for keys in B
  local index by color for keys in B
```

Запись удобная: документ лежит в одной partition, и его local secondary index
обновляется там же.

Но чтение по secondary field требует спросить все partitions:

```text
find all products where color = red
  -> ask partition A
  -> ask partition B
  -> ask partition C
  -> merge results
```

Это scatter/gather query. Он может быть нормальным для редких запросов, но
становится дорогим, если таких запросов много или partitions много.

Сила local index - простые writes. Цена - широкие reads.

## 9. Global secondary index: by term

Index by term означает: сам secondary index partitioned по индексируемому
значению.

Пример: все записи для `color = red` лежат в одной index partition, все записи
для `color = blue` - в другой.

```text
term "red"  -> index partition 1 -> ids of red products
term "blue" -> index partition 2 -> ids of blue products
```

Чтение по secondary field становится точнее: не нужно спрашивать все data
partitions, можно пойти в нужную index partition.

Цена - запись сложнее. Один документ может обновлять data partition и одну или
несколько index partitions. Это может быть cross-partition write.

Кроме того, global secondary index часто обновляется асинхронно. Тогда индекс
может быть temporarily stale: запись уже есть, а secondary index еще не догнал,
или наоборот.

Сила global index - более эффективные reads по indexed term. Цена - более
сложные writes, coordination и freshness индекса.

## 10. Rebalancing

Со временем система меняется:

- данных становится больше;
- нагрузка растет;
- добавляются новые узлы;
- старые узлы выводятся из эксплуатации;
- одни partitions становятся больше других.

Rebalancing - это перенос partitions между узлами, чтобы снова распределить
данные и нагрузку.

Хорошее rebalancing должно:

- распределить нагрузку после добавления или удаления узлов;
- не переносить слишком много данных без необходимости;
- не останавливать систему;
- не ломать routing запросов;
- не создавать огромный временный load на сеть и диски.

Плохая стратегия - `hash(key) mod N`, где `N` это число узлов. При изменении
числа узлов почти все ключи меняют назначение, и приходится переносить почти
весь dataset.

## 11. Fixed number of partitions

Один подход - заранее создать много partitions, больше чем узлов.

```text
1000 partitions
10 nodes
~100 partitions per node
```

Когда добавляется новый узел, ему передают часть partitions от существующих
узлов. Данные двигаются кусками partitions, а не пересчитываются для каждого
ключа.

Сила подхода - относительно простой rebalancing и ограниченный объем движения.

Цена - нужно заранее выбрать количество partitions. Слишком мало partitions -
сложно равномерно распределять нагрузку. Слишком много partitions - overhead на
metadata, files, routing и management.

Размер partition тоже важен. Очень маленькие partitions создают много overhead.
Очень большие partitions тяжело переносить.

## 12. Dynamic partitioning

Другой подход - динамически делить и сливать partitions по размеру или нагрузке.

Если partition становится слишком большой, система split-ит ее на две. Если
partition маленькая, ее можно merge-ить с соседней.

Это естественно для range partitioning: ranges можно делить по границам ключей.

Сила подхода - количество partitions подстраивается под данные. Цена -
усложняется управление, metadata и rebalancing.

Есть практический нюанс: пока dataset маленький, может быть слишком мало
partitions для равномерной нагрузки. Поэтому некоторые системы позволяют задать
initial partitions или pre-splitting.

## 13. Partitioning proportionally to nodes

Еще один подход - держать число partitions пропорциональным числу узлов. Когда
добавляется узел, часть существующих partitions split-ится, и новые части
переносятся на новый узел.

Идея - сохранить примерно постоянный размер partition при росте кластера.

Это компромисс между fixed partitions и dynamic partitioning: количество
partitions растет вместе с кластером, а rebalancing все равно происходит
управляемыми кусками.

## 14. Automatic и manual rebalancing

Rebalancing может быть автоматическим или требовать участия оператора.

Полностью automatic rebalancing удобен: кластер сам реагирует на изменение
нагрузки и узлов. Но он может быть опасен, если система начинает двигать много
данных в момент, когда production и так нестабилен.

Manual rebalancing медленнее и требует человека, зато оператор может учесть
контекст: инцидент, перегруз сети, maintenance window, важную нагрузку.

Практическая позиция главы: rebalancing должен быть контролируемым. Автоматика
полезна, но перенос данных - тяжелая операция, и ее нельзя воспринимать как
невидимую.

## 15. Request routing

Когда данные partitioned, клиент должен понять, на какой узел отправить запрос.

Возможны три модели.

Первая: клиент обращается к любому узлу кластера. Если этот узел не владеет
нужной partition, он пересылает запрос правильному узлу.

```text
client -> any node -> owner node
```

Вторая: клиент обращается к routing tier. Этот слой знает mapping partitions to
nodes и направляет запрос.

```text
client -> routing tier -> owner node
```

Третья: клиент сам знает partition assignment и напрямую обращается к нужному
узлу.

```text
client -> owner node
```

Во всех вариантах нужна актуальная metadata: какая partition где находится.
Эту информацию можно хранить в coordination service, распространять через gossip
или поддерживать через собственный cluster metadata protocol.

Главная проблема routing - изменения. Когда идет rebalancing или узел падает,
mapping меняется. Клиенты, routers и узлы должны согласованно обновить картину,
иначе запросы будут уходить не туда или видеть устаревшее состояние.

## 16. Parallel query execution

Partitioning может ускорять не только storage и point lookups, но и большие
аналитические запросы.

Если запрос читает много данных, его можно выполнить параллельно на нескольких
partitions, а затем объединить результаты.

```text
query
  -> partition A computes partial result
  -> partition B computes partial result
  -> partition C computes partial result
  -> coordinator merges results
```

Это особенно важно для MPP-style аналитических баз и data warehouses. Но глава
не уходит глубоко в query optimizer. Здесь достаточно помнить: partitioning
дает возможность parallel execution, но только если запрос и данные позволяют
разделить работу.

## Как выбирать partitioning

Короткая эвристика главы:

- если нужны range queries по ключу, range partitioning может быть удобен;
- если важны равномерные point lookups и writes, hash partitioning часто проще;
- если ключ монотонно растет, range partitioning может создать hot spot;
- если есть один очень popular key, hash сам по себе не спасет;
- если запросы часто идут по secondary fields, заранее выбрать local или global
  secondary indexes;
- если read по secondary index должен быть быстрым, global index помогает, но
  усложняет writes;
- если writes должны быть простыми и локальными, local index проще, но reads
  могут стать scatter/gather;
- если кластер растет, rebalancing должен двигать ограниченный объем данных;
- если routing metadata устаревает, запросы начинают попадать не туда.

## Ответ на собеседовании

Partitioning, или sharding, - это разбиение большого dataset на части, чтобы
распределить storage и нагрузку по нескольким узлам. Replication копирует одни и
те же данные, а partitioning делит разные данные между узлами; в реальных
системах их часто используют вместе.

Есть два базовых способа partitioning key-value data. Range partitioning
сохраняет порядок ключей и удобен для range queries, но монотонные ключи могут
создать hot spot. Hash partitioning лучше размазывает ключи по узлам, но ломает
естественные range queries. При skewed workloads важно смотреть не только на
распределение данных, но и на распределение запросов: один hot key может
перегрузить shard даже при хорошем hash.

Secondary indexes в partitioned system дают отдельный trade-off. Local index
прост для записи, но чтение по secondary field часто требует scatter/gather по
всем partitions. Global index ускоряет такие чтения, но делает запись
cross-partition и может обновляться асинхронно. При росте кластера нужен
rebalancing: переносить partitions между узлами так, чтобы не двигать почти все
данные и не остановить систему. А request routing должен поддерживать актуальную
карту, где какая partition находится.
