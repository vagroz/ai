# PureConfig

## PureConfig 0.17.10: деривация на Scala 3

Для PureConfig 0.17.10 Scala 3-деривация `ConfigReader` находится в `pureconfig-core`. Не проверяй JAR или исходники и не добавляй `pureconfig-generic-scala3` автоматически. Сохрани используемую доступную версию 0.17.10 или выше и применяй инструкции; разбирай API и зависимости только при конкретной ошибке. Если `pureconfig-core` не подключён напрямую, сначала используй существующую зависимость; добавляй его только при ошибке отсутствующего API.

Вместо недоступного `pureconfig.generic.auto.*` для нужных конфигов используй:

```scala
import pureconfig.*
case class MyConfig(host: String, port: Int) derives ConfigReader
```

В PureConfig 0.17.7+ встроенная деривация `ConfigReader` доступна без `pureconfig.generic.derivation.default.*`: это относится и к `derives ConfigReader`, и к явному вызову `ConfigReader.derived[T]`. Импорт `default` помечен deprecated. Не добавляй этот импорт в новом коде. Если он уже присутствует, его удаление отложи до третьей фазы улучшений.

Для простых вложенных case class сначала попробуй reader только корневого типа: деривация может вывести отсутствующие вложенные reader сама. Не добавляй `derives ConfigReader` каждому вложенному классу заранее. Отдельный инстанс нужен, если его используют напрямую, требует компилятор или без него меняется поведение. Сохраняй существующие публичные и настроенные reader и проверяй чтение вложенных конфигов и defaults.

Для case class из Osen, если отсутствует `ConfigReader`, сначала найди готовые PureConfig-инстансы в соответствующем модуле Osen и подключи их: подмешай trait с инстансами или импортируй их из объекта. В Scala 3 `import instances.*` импортирует обычные члены и `implicit` старого синтаксиса, но для объявленных через `given` инстансов используй `import instances.given` (либо `import instances.{given, *}`); импорт package сам по себе не подключает члены вложенных объектов и трейтов. Например, `PureconfigDatabaseInstances` и `PureconfigTelemetryInstances` можно подмешать в общий trait инстансов. Не создавай дубликаты существующих reader.

Если готового reader в Osen нет, для внешнего case class добавь явный инстанс в нужном scope, например:

```scala
import pureconfig.ConfigReader

given ConfigReader[ThermostatConfig] = ConfigReader.derived
```

При деривации учитывай необходимые инстансы полей, исходное поведение и ограничения hints ниже. Если готового решения нет, следуй общему лимиту диагностики.

Сохраняй исходные ручные `ConfigReader` и инстансы внешних типов; при отсутствии reader сначала найди существующий инстанс и предоставь его в нужном scope. Не создавай дубликаты. Встроенная деривация из `pureconfig-core` игнорирует `ProductHint` и `CoproductHint`, включая `FieldCoproductHint`. Успешная компиляция sealed-иерархии или тест с тегом по умолчанию не доказывают, что кастомный hint применён.

Для настроенных hints используй существующий совместимый reader или hints-aware `pureconfig.generic.semiauto.deriveReader` из `pureconfig-generic-scala3`. На PureConfig 0.17.10 работает следующий вариант без отдельных `derives` для подтипов:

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

Проверь реальный конфиг для каждого варианта, неверные и отсутствующие теги и значения по умолчанию. Если тип вложен, проверь его через корневой reader приложения: отдельный тест подтипа не доказывает, что в момент деривации корня был виден именно hints-aware reader, а не автоматически выведенный core-reader. Не пиши новый ручной reader только из-за того, что core-деривация игнорирует hints: используй его, если hints-aware деривация не сохраняет нужный контракт. Если эквивалент не найден, остановись и опиши блокер. Core-деривация `ConfigWriter` не поддерживает — не заменяй его автоматически. При необходимости создать `pureconfig.error.CannotParse` в 0.17.10 укажи оба аргумента: сообщение и `Option[ConfigOrigin]`; по возможности сохрани исходный origin.

Для `Map[Newtype, A]` наличие отдельных `ConfigReader[Newtype]` и `ConfigReader[A]` не даёт reader для всей карты. Стандартный `mapReader` из `pureconfig-core` 0.17.10 читает `Map[String, A]`. Если в проекте нет подходящего инстанса, добавь явный reader для конкретного типа карты в scope деривации. Возьми `ConfigReader[Map[String, A]]` и преобразуй строковые ключи прежним способом. Используй `map` для полного преобразования или `emap` для валидации. Сохрани обработку некорректных ключей и коллизий при преобразовании. Проверь чтение существующей конфигурации, например `Map[TenantId, Set[CaveatConfig]]` в `AppConfigSpec`. [Стандартный mapReader](https://github.com/pureconfig/pureconfig/blob/v0.17.10/core/src/main/scala/pureconfig/CollectionReaders.scala) · [Деривация с учётом hints](https://github.com/pureconfig/pureconfig/blob/v0.17.10/modules/generic-scala3/src/main/scala/pureconfig/generic/scala3/HintsAwareCoproductConfigReaderDerivation.scala)

Источники: [Scala 3 derivation 0.17.10](https://github.com/pureconfig/pureconfig/blob/v0.17.10/docs/docs/docs/scala-3-derivation.md), [реализация в core](https://github.com/pureconfig/pureconfig/tree/v0.17.10/core/src/main/scala-3/pureconfig/generic/derivation).
