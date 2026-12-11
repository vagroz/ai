# PureConfig

## PureConfig 0.17.10: деривация на Scala 3

Для PureConfig 0.17.10 Scala 3-деривация `ConfigReader` находится в `pureconfig-core`. Не проверяй JAR или исходники и не добавляй `pureconfig-generic-scala3` автоматически. Сохрани используемую доступную версию 0.17.10 или выше и применяй инструкции; разбирай API и зависимости только при конкретной ошибке. Если `pureconfig-core` не подключён напрямую, сначала используй существующую зависимость; добавляй его только при ошибке отсутствующего API.

Вместо недоступного `pureconfig.generic.auto.*` для нужных конфигов используй:

```scala
import pureconfig.*
case class MyConfig(host: String, port: Int) derives ConfigReader
```

В PureConfig 0.17.7+ встроенная деривация `ConfigReader` доступна без `pureconfig.generic.derivation.default.*`: это относится и к `derives ConfigReader`, и к явному вызову `ConfigReader.derived[T]`. Импорт `default` помечен deprecated. Не добавляй этот импорт в новом коде. Если он уже присутствует, его удаление отложи до третьей фазы улучшений.

Для case class из Osen, если отсутствует `ConfigReader`, сначала найди готовые PureConfig-инстансы в соответствующем модуле Osen и подключи их: подмешай trait с инстансами или импортируй их из объекта. В Scala 3 `import instances.*` импортирует обычные члены и `implicit` старого синтаксиса, но для объявленных через `given` инстансов используй `import instances.given` (либо `import instances.{given, *}`); импорт package сам по себе не подключает члены вложенных объектов и трейтов. Например, `PureconfigDatabaseInstances` и `PureconfigTelemetryInstances` можно подмешать в общий trait инстансов. Не создавай дубликаты существующих reader.

Если готового reader в Osen нет, для внешнего case class добавь явный инстанс в нужном scope, например:

```scala
import pureconfig.ConfigReader

given ConfigReader[ThermostatConfig] = ConfigReader.derived
```

При деривации учитывай необходимые инстансы полей, исходное поведение и ограничения hints ниже. Если готового решения нет, следуй общему лимиту диагностики.

Сохраняй ручные `ConfigReader` и инстансы внешних типов; при ошибке отсутствующего reader найди существующий инстанс и предоставь его в scope деривации или companion. Не создавай дубликаты. Встроенная деривация из `pureconfig-core` игнорирует `ProductHint` и `CoproductHint`, включая `FieldCoproductHint`. Успешная компиляция sealed-иерархии или тест с тегом по умолчанию не доказывают, что кастомный hint применён. Проверь чтение реального конфига с настроенным полем выбора варианта и значениями тегов. Если проект зависит от hint, используй существующий совместимый reader, деривацию из `pureconfig-generic-scala3`, которая учитывает hints, или явный reader. Если эквивалент не найден, остановись и опиши блокер. `ConfigWriter` эта деривация не поддерживает — не заменяй его автоматически. Проверь чтение существующих конфигов и defaults имеющимися тестами.

Для `Map[Newtype, A]` наличие отдельных `ConfigReader[Newtype]` и `ConfigReader[A]` не даёт reader для всей карты. Стандартный `mapReader` из `pureconfig-core` 0.17.10 читает `Map[String, A]`. Если в проекте нет подходящего инстанса, добавь явный reader для конкретного типа карты в scope деривации. Возьми `ConfigReader[Map[String, A]]` и преобразуй строковые ключи прежним способом. Используй `map` для полного преобразования или `emap` для валидации. Сохрани обработку некорректных ключей и коллизий при преобразовании. Проверь чтение существующей конфигурации, например `Map[TenantId, Set[CaveatConfig]]` в `AppConfigSpec`. [Стандартный mapReader](https://github.com/pureconfig/pureconfig/blob/v0.17.10/core/src/main/scala/pureconfig/CollectionReaders.scala) · [Деривация с учётом hints](https://github.com/pureconfig/pureconfig/blob/v0.17.10/modules/generic-scala3/src/main/scala/pureconfig/generic/scala3/HintsAwareCoproductConfigReaderDerivation.scala)

Источники: [Scala 3 derivation 0.17.10](https://github.com/pureconfig/pureconfig/blob/v0.17.10/docs/docs/docs/scala-3-derivation.md), [реализация в core](https://github.com/pureconfig/pureconfig/tree/v0.17.10/core/src/main/scala-3/pureconfig/generic/derivation).
