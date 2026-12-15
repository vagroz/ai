# PureConfig

## Минимальная версия

При миграции самостоятельно подними PureConfig до **0.17.12**, если версия ниже, включая предварительные сборки 0.17.12. Делай это независимо от наличия defaults или hints, без отдельного согласования. Более новые версии не понижай. В аудите ничего не меняй. Если PureConfig не используется, пропусти шаг.

1. Найди источник версии в сборке. Обнови общий параметр или согласуй версии используемых модулей `com.github.pureconfig` во всех целевых конфигурациях, включая тестовые. Учитывай явные фиксации версий.
2. Если PureConfig приходит только транзитивно, в том числе через Osen, проверь разрешённую версию после переключения на Scala 3. При необходимости подними её штатным для проекта способом управления зависимостями. Не добавляй неиспользуемые модули.
3. После `reload` проверь `Compile / dependencyClasspath` затронутых модулей. Проверки `Test / dependencyClasspath` и отдельных тестовых конфигураций CI выполняй только на этапе тестов. При конфликте проверь `dependencyTree`. Если совместимую версию не ниже минимума разрешить не удалось, сообщи о блокере. В отчёте укажи исходную и итоговую версии.

## Место деривации

В Scala 2 найди точки загрузки (`load`, `loadOrThrow`, `loadComplex`, обёртки проекта). Для каждой проследи, где выводился `ConfigReader[T]` для самой секции и вложенных типов, включая элементы коллекций и `Option`. Проверь импорты, унаследованные инстансы, ручные ридеры и hints. В смешанном проекте выбирай правило для каждого типа по его исходной деривации.

- **Централизованный вывод.** Если в одном месте через `pureconfig.generic.auto._` или `pureconfig.generic.auto.*` выводились все ридеры, в этом же месте явно объяви `given ConfigReader[T] = ConfigReader.derived` для **каждой** автоматически выводившейся модели, включая вложенные. Сохрани доступ к прежним кастомным инстансам. Для этих типов **не используй `derives ConfigReader`**, даже если компиляция и тесты проходят. При продолжении переноса убери ошибочно добавленный `derives ConfigReader`, сохрани остальные тайпклассы.
- **Локальный вывод.** Если до миграции ридер выводился в объекте-компаньоне или рядом с case class, **обязательно используй `derives ConfigReader`**. При продолжении миграции замени локальный `given ConfigReader[T] = ConfigReader.derived` на `derives ConfigReader`, сохрани остальные тайпклассы. Оставляй явный ридер в прежней области видимости только при конкретном препятствии, например если меняется выбор инстансов, теряются hints, нарушается публичный API или модель определена во внешней библиотеке.

Кастомный ридер поля, доступный в компаньоне, сам по себе не мешает `derives`. Например, для `TenantConfig` с полем `roles: Map[RoleId, Set[PermissionConfig]]` сохрани `mapRoleReader` в компаньоне и добавь `derives ConfigReader` к `TenantConfig`. Ручной разбор `PermissionConfig` из строки сохрани.
- **Готовые ридеры.** Сохрани ручные и публичные инстансы. Не дублируй готовые совместимые ридеры библиотек. Для типов с настроенными hints выбери реализацию по таблице ниже в той же области видимости.

Пример замены централизованного `generic.auto.*`, когда `PureConfigInstances` предоставляет `javaDurationReader` для `java.time.Duration`.

```scala
import pureconfig.ConfigReader

final case class PoolConfig(timeout: java.time.Duration)
final case class RedisConfig(pool: PoolConfig)

object AppConfig extends PureConfigInstances {
  given ConfigReader[PoolConfig]  = ConfigReader.derived
  given ConfigReader[RedisConfig] = ConfigReader.derived

  // Здесь же загружается секция RedisConfig.
}
```

При `derives ConfigReader` компилятор создаёт инстанс в компаньоне модели. Если там недоступен `javaDurationReader`, для `PoolConfig` компилятор может выбрать стандартный ридер. Загрузка `RedisConfig` внутри `AppConfig` использует уже готовый ридер `PoolConfig`. Импорт в месте загрузки этот выбор не исправит.

После переноса убери старый импорт `generic.auto`. Не заменяй его на `pureconfig.generic.derivation.default.*` и не подмешивай `ConfigReaderDerivation`.

## Выбор ConfigReader для Scala 3

Примени таблицу после выбора места деривации. Правила перечислены по убыванию приоритета.

| Условие | Действие |
| --- | --- |
| Есть настроенный `ProductHint` или `CoproductHint`, в том числе отключение defaults | Используй совместимый ридер либо `pureconfig.generic.semiauto.deriveReader` из `pureconfig-generic-scala3`. Core игнорирует hints. |
| Обычный case class, в том числе с defaults на PureConfig ≥ 0.17.12 | Достаточно core. При локальном выводе используй `derives ConfigReader` с учётом исключений выше, при централизованном — `ConfigReader.derived`. Не добавляй generic-модуль. |

В [0.17.12](https://github.com/pureconfig/pureconfig/blob/v0.17.12/core/src/main/scala-3/pureconfig/generic/derivation/ProductConfigReaderDerivation.scala) core подставляет defaults при отсутствии ключа. Для других версий подтверди поведение тестом. Если core уже доступен транзитивно, не добавляй прямую зависимость без необходимости.

Пример для случая, когда ридер выводился в компаньоне без настроенных hints.

```scala
import pureconfig.*
case class MyConfig(host: String, port: Int = 6379) derives ConfigReader

// Для core 0.17.12
assert(ConfigSource.string("host = localhost").load[MyConfig] == Right(MyConfig("localhost", 6379)))
```

В PureConfig 0.17.7+ встроенная деривация `ConfigReader` доступна без `pureconfig.generic.derivation.default.*`: это относится и к `derives ConfigReader`, и к явному вызову `ConfigReader.derived[T]`. Импорт `default` помечен deprecated. Не добавляй этот импорт в новом коде. Если он уже присутствует, его удаление оставь для `scala3-prettify`.

На этапе тестов проверь чтение через исходную точку загрузки приложения. Для переопределённого ридера подбери значение вложенного поля, на котором кастомный и стандартный ридеры ведут себя по-разному. Сравни результат с поведением Scala 2. Если такого покрытия нет, добавь регрессионный тест. Отдельная проверка `summon[ConfigReader[T]]` в месте загрузки не подтверждает выбор ридера внутри модели.

Проверь через корневой ридер отсутствие ключа, явное переопределение и неверный тип. Для `Option` с дефолтом `Some(...)` проверь также явный `null` по исходному контракту.

Для case class из Osen, если отсутствует `ConfigReader`, сначала найди готовые PureConfig-инстансы в соответствующем модуле Osen и подключи их: подмешай trait с инстансами или импортируй их из объекта. В Scala 3 `import instances.*` импортирует обычные члены и `implicit` старого синтаксиса, но для объявленных через `given` инстансов используй `import instances.given` (либо `import instances.{given, *}`); импорт package сам по себе не подключает члены вложенных объектов и трейтов. Например, `PureconfigDatabaseInstances` и `PureconfigTelemetryInstances` можно подмешать в общий trait инстансов. Не создавай дубликаты существующих reader.

Если готового reader в Osen нет, для внешнего case class добавь явный инстанс в нужном scope, например:

```scala
import pureconfig.ConfigReader

given ConfigReader[ThermostatConfig] = ConfigReader.derived
```

При деривации учитывай необходимые инстансы полей, исходное поведение и ограничения hints ниже. Если готового решения нет, следуй общему лимиту диагностики.

Встроенная деривация из `pureconfig-core` игнорирует `ProductHint` и `CoproductHint`, включая `FieldCoproductHint`. Успешная компиляция sealed-иерархии или тест с тегом по умолчанию не доказывают, что кастомный hint применён.

Для настроенных hints используй существующий совместимый reader или hints-aware `pureconfig.generic.semiauto.deriveReader` из `pureconfig-generic-scala3`. Пример для локального вывода в компаньоне на PureConfig 0.17.12. При централизованном выводе оставь hint и `given ConfigReader[RolesCacheConfig] = deriveReader` в исходном месте деривации.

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
