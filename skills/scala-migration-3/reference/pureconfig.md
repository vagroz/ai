# PureConfig

## Минимальная версия

При миграции самостоятельно подними PureConfig до **0.17.12**, если версия ниже, включая предварительные сборки 0.17.12. Делай это независимо от наличия defaults или hints, без отдельного согласования. Более новые версии не понижай. В аудите ничего не меняй. Если PureConfig не используется, пропусти шаг.

1. Найди источник версии в сборке. Обнови общий параметр или согласуй версии используемых модулей `com.github.pureconfig` во всех целевых конфигурациях, включая тестовые. Учитывай явные фиксации версий.
2. Если PureConfig приходит только транзитивно, в том числе через Osen, проверь разрешённую версию после переключения на Scala 3. При необходимости подними её штатным для проекта способом управления зависимостями. Не добавляй неиспользуемые модули.
3. После `reload` проверь `Compile / dependencyClasspath` затронутых модулей. Проверки `Test / dependencyClasspath` и отдельных тестовых конфигураций CI выполняй только на этапе тестов. При конфликте проверь `dependencyTree`. Если совместимую версию не ниже минимума разрешить не удалось, сообщи о блокере. В отчёте укажи исходную и итоговую версии.

## Выбор ConfigReader для Scala 3

Сначала проверь фактическую версию и прежний контракт каждого типа, включая вложенные поля. Сохрани ручные и публичные reader. Приоритет правил сверху вниз.

| Условие | Действие |
| --- | --- |
| Есть настроенный `ProductHint` или `CoproductHint`, в том числе отключение defaults | Используй совместимый reader либо `pureconfig.generic.semiauto.deriveReader` из `pureconfig-generic-scala3`. Core игнорирует hints. |
| Нужны значения конструктора по умолчанию, PureConfig ≥ 0.17.12 | Используй `derives ConfigReader` или `ConfigReader.derived[T]` из core. |
| Обычный case class без defaults и hints | Достаточно core. Не добавляй generic-модуль. |

В [0.17.12](https://github.com/pureconfig/pureconfig/blob/v0.17.12/core/src/main/scala-3/pureconfig/generic/derivation/ProductConfigReaderDerivation.scala) core подставляет defaults при отсутствии ключа. Для других версий подтверди поведение тестом. Если core уже доступен транзитивно, не добавляй прямую зависимость без необходимости.

При ошибке импорта `pureconfig.generic.auto.*` (включая Scala 2 вариант с `_`) удали импорт и повтори компиляцию затронутой конфигурации. Не заменяй его на `pureconfig.generic.derivation.default.*` и не подмешивай `ConfigReaderDerivation`. Если компиляция прошла, не добавляй reader. Только при подтверждённой нехватке `ConfigReader[T]` сначала найди существующий инстанс и проверь его видимость, затем при необходимости примени таблицу выше.

Пример для обычного case class:

```scala
import pureconfig.*
case class MyConfig(host: String, port: Int = 6379) derives ConfigReader

// Для core 0.17.12
assert(ConfigSource.string("host = localhost").load[MyConfig] == Right(MyConfig("localhost", 6379)))
```

В PureConfig 0.17.7+ встроенная деривация `ConfigReader` доступна без `pureconfig.generic.derivation.default.*`: это относится и к `derives ConfigReader`, и к явному вызову `ConfigReader.derived[T]`. Импорт `default` помечен deprecated. Не добавляй этот импорт в новом коде. Если он уже присутствует, его удаление оставь для `scala3-prettify`.

Для простых вложенных case class сначала попробуй reader только корневого типа: деривация может вывести отсутствующие вложенные reader сама. Не добавляй `derives ConfigReader` каждому вложенному классу заранее. Отдельный инстанс нужен, если его используют напрямую, требует компилятор или без него меняется поведение. Сохраняй существующие публичные и настроенные reader и проверяй чтение вложенных конфигов и defaults. Проверь через корневой reader отсутствие ключа, явное переопределение и неверный тип. Для `Option` с дефолтом `Some(...)` проверь также явный `null` по исходному контракту. Если вложенный тип требует отдельного reader, сделай его видимым до деривации корня.

Для case class из Osen, если отсутствует `ConfigReader`, сначала найди готовые PureConfig-инстансы в соответствующем модуле Osen и подключи их: подмешай trait с инстансами или импортируй их из объекта. В Scala 3 `import instances.*` импортирует обычные члены и `implicit` старого синтаксиса, но для объявленных через `given` инстансов используй `import instances.given` (либо `import instances.{given, *}`); импорт package сам по себе не подключает члены вложенных объектов и трейтов. Например, `PureconfigDatabaseInstances` и `PureconfigTelemetryInstances` можно подмешать в общий trait инстансов. Не создавай дубликаты существующих reader.

Если готового reader в Osen нет, для внешнего case class добавь явный инстанс в нужном scope, например:

```scala
import pureconfig.ConfigReader

given ConfigReader[ThermostatConfig] = ConfigReader.derived
```

При деривации учитывай необходимые инстансы полей, исходное поведение и ограничения hints ниже. Если готового решения нет, следуй общему лимиту диагностики.

Сохраняй исходные ручные `ConfigReader` и инстансы внешних типов; при отсутствии reader сначала найди существующий инстанс и предоставь его в нужном scope. Не создавай дубликаты. Встроенная деривация из `pureconfig-core` игнорирует `ProductHint` и `CoproductHint`, включая `FieldCoproductHint`. Успешная компиляция sealed-иерархии или тест с тегом по умолчанию не доказывают, что кастомный hint применён.

Для настроенных hints используй существующий совместимый reader или hints-aware `pureconfig.generic.semiauto.deriveReader` из `pureconfig-generic-scala3`. На PureConfig 0.17.12 работает следующий вариант без отдельных `derives` для подтипов:

```scala
import pureconfig.ConfigReader
import pureconfig.generic.FieldCoproductHint
import pureconfig.generic.semiauto.deriveReader

sealed trait RolesCacheConfig
object RolesCacheConfig {
  case class Redis(host: String) extends RolesCacheConfig
  case class InMemory(maxEntries: Int = 100) extends RolesCacheConfig
  case object Disabled extends RolesCacheConfig

  given FieldCoproductHint[RolesCacheConfig] =
    new FieldCoproductHint[RolesCacheConfig]("backend") // используй фактическое поле, например "type"
  given ConfigReader[RolesCacheConfig] = deriveReader
}
```

Сохрани фактический discriminator, преобразование тегов, hints, defaults и область видимости инстансов. Если `pureconfig-generic-scala3` ещё не доступен, подключи его с совместимой версией PureConfig, когда он нужен для hints; не добавляй зависимость для обычной core-деривации. В sbt координаты — `"com.github.pureconfig" %% "pureconfig-generic-scala3" % pureconfigVersion`, где `pureconfigVersion` — версия, используемая проектом. Reader подтипа с `derives ConfigReader` сам по себе не отключает hint родителя, но может изменить выбор reader и применение `ProductHint`: проверяй контракт, а не удаляй существующие инстансы механически.

Проверь реальный конфиг для каждого варианта, неверные и отсутствующие теги и значения по умолчанию. Если тип вложен, проверь его через корневой reader приложения: отдельный тест подтипа не доказывает, что в момент деривации корня был виден именно hints-aware reader, а не автоматически выведенный core-reader. Не пиши новый ручной reader только из-за того, что core-деривация игнорирует hints: используй его, если hints-aware деривация не сохраняет нужный контракт. Если эквивалент не найден, остановись и опиши блокер. Core-деривация `ConfigWriter` не поддерживает — не заменяй его автоматически. При необходимости создать `pureconfig.error.CannotParse` в 0.17.12 укажи оба аргумента: сообщение и `Option[ConfigOrigin]`; по возможности сохрани исходный origin.

Для `Map[Newtype, A]` наличие отдельных `ConfigReader[Newtype]` и `ConfigReader[A]` не даёт reader для всей карты. Стандартный `mapReader` из `pureconfig-core` 0.17.12 читает `Map[String, A]`. Если в проекте нет подходящего инстанса, добавь явный reader для конкретного типа карты в scope деривации. Возьми `ConfigReader[Map[String, A]]` и преобразуй строковые ключи прежним способом. Используй `map` для полного преобразования или `emap` для валидации. Сохрани обработку некорректных ключей и коллизий при преобразовании. Проверь чтение существующей конфигурации, например `Map[TenantId, Set[CaveatConfig]]` в `AppConfigSpec`. [Стандартный mapReader](https://github.com/pureconfig/pureconfig/blob/v0.17.12/core/src/main/scala/pureconfig/CollectionReaders.scala) · [Деривация с учётом hints](https://github.com/pureconfig/pureconfig/blob/v0.17.12/modules/generic-scala3/src/main/scala/pureconfig/generic/scala3/HintsAwareCoproductConfigReaderDerivation.scala)

Источники: [Scala 3 derivation 0.17.12](https://github.com/pureconfig/pureconfig/blob/v0.17.12/docs/docs/docs/scala-3-derivation.md), [реализация в core](https://github.com/pureconfig/pureconfig/tree/v0.17.12/core/src/main/scala-3/pureconfig/generic/derivation).
