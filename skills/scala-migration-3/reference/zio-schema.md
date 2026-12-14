# ZIO Schema

## Деривация моделей

Для принадлежащих проекту case class и case object сначала рассматривай `derives Schema` вместо нового ручного построения схемы. Сохраняй существующие схемы или переводи их только при эквивалентном контракте; не создавай одновременно дублирующий инстанс в старом объекте и в companion типа.

На Scala 3.9 и ZIO Schema 1.8.3 для следующего примера нужен модуль `zio-schema-derivation` и импорт `derived` (либо `import zio.schema.*`):

```scala
import zio.schema.{Schema, derived}

case class Subject(id: String) derives Schema
case class Key(tenant: Short, subject: Subject) derives Schema
case object CacheTombstone derives Schema
```

Если для newtype или внешнего поля отсутствует `Schema`, сначала найди существующий инстанс. Для Futon используй [futon.md](futon.md). Не добавляй ручную схему каждому полю заранее.

Компиляция не гарантирует сохранение структуры схемы и сериализованного формата. Например, в ZIO Schema 1.8.3 `derives Schema` для `case object` даёт схему пустого case class: `zio-schema-json` кодирует её как `{}`. Это отличается от `Schema.primitive[String].transform(..., _ => "")`, кодирующейся как `""`. Сравни исходную и новую схему и сериализацию теми кодеками, которые действительно использует проект; проверь чтение ранее записанных данных и доступные тесты. Если контракт сохранить нельзя, остановись и согласуй изменение.
