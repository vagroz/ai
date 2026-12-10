# Ошибки и особенности миграции

## Компиляция и автоматические переписывания

Выполняй порядок правок сборки и исходников по [migration.md](migration.md), сразу на выбранном патче 3.9.x. Сначала исправь ошибки компиляции. При необходимости используй поддерживаемые этим компилятором миграционные флаги и `-rewrite`. Перед их применением проверь рабочий diff, затем просмотри изменения каждого файла. Если компиляция сообщает об ошибке, переписывания могут не примениться.

После диагностической компиляции удали временные режимы переписывания и отдельно проверь `Compile` и `Test`. `-Werror` включается только на третьем этапе.

## Быстрая диагностика

| Признак | Действие |
| --- | --- |
| `macro has not been expanded`, `Scala 2 macro cannot be used in Scala 3` | Найди определение и артефакт. При собственном макросе, любом использовании `io.estatico.newtype` или применении `zio.mock.mockable` остановись и сообщи точное место. Для библиотечного вызова проверь доступную Scala 3-версию или известную замену. Если решения не найдено, сообщи конкретную ошибку. |
| `TASTy file ... more recent` | Найди артефакт и зависимость, которая его привела. Проверь, каким компилятором собрана зависимость. Подбери совместимую с выбранной 3.9.x версию зависимости и проверь сборку. |
| В одном classpath одновременно `foo_2.13` и `foo_3` | Найди обе цепочки через `dependencyTree`. Выбери совместимые версии зависимостей, которые сходятся к одной линии. Исключения применяй только после проверки, кто использует удаляемый артефакт. |
| После перехода выбрался другой implicit или instance стал неоднозначным | Сверь исходный инстанс и фактического кандидата. Предпочитай точечный import, явный аргумент или типовую аннотацию. Проверь тесты и контракты. Массовую замену `implicit` на `given` проводи отдельным шагом, если она нужна. |
| Ошибка `withFilter is not a member`, `implicit0` или изменился результат `for` | Проверь статический тип генератора и исходное поведение при несовпадении паттерна. Следуй разбору ниже. |
| `xs.toArray(ClassTag.Int)` и другие явные аргументы контекстных параметров | В Scala 3.9 таким вызовам может требоваться `using`. Применяй `xs.toArray(using ClassTag.Int)` по смыслу. |
| После переписывания `case x: A & B =>` не компилируется | В паттерне с пересечением попробуй `case x: (A & B) =>`. Оператор `&` в типе не заменяет `with` в `extends`. |
| ZIO `.provide` требует слой для `Nothing` | Проверь ожидаемое окружение эффекта и тип, который вывел builder или endpoint. Добавь ожидаемый тип эффекта или явный аргумент типа на границе, где теряется точность. Затем проверь состав слоёв. |
| PureConfig сообщает `No given ConfigReader` | Сначала проверь импорт существующего reader по [правилам поиска инстансов](migration.md#контекстные-параметры-и-расширения). Если был только `instances.*`, попробуй импорт нужного `given` по имени или типу и повтори компиляцию. Для деривации импорт должен быть видим в месте её выполнения. Если подходящего reader нет, действуй по разделу PureConfig ниже и проверь чтение существующего конфига. |
| Circe не выводит кодек или перестала раскрываться макроаннотация | Проверь поддержку конкретного API в выбранном `_3`-артефакте. Для `@JsonCodec` используй отдельное правило ниже. Для `@derive(loggable)` и `loggable.generate` используй правило Tofu ниже. Для остальных библиотечных аннотаций проверь доступную замену при ошибке сборки. Если меняешь способ деривации, проверь имена полей, discriminator и ключи `Map` через `KeyEncoder` и `KeyDecoder` на существующих JSON-примерах. |
| У уже используемого Futon нет Doobie, Circe, Tapir или другого инстанса | Найди точный инстанс и его прежний источник. Сохрани семантику mapping, JSON и схемы. Добавляй нужное определение точечно. Проверяй Doobie `Read`/`Write` и `Get`/`Put` по фактическому вызову. Для проектного `Futon.Doobie` с универсальными `readMM` и `putMM` примени правило исключения кортежей ниже; проверь чтение массивов и составных строк. Для ключей `Map` проверь `KeyEncoder` и `KeyDecoder` в Circe или `Schema` ключа при использовании zio-schema. |
| Scala 3 ругается на generated sources или scalafmt | Проверь версию генератора, входы и параметры плагина. Для исходников Scala 3 используй подходящий dialect scalafmt, а диалект для `build.sbt` и `project/` выбирай по версии sbt. Определения сборки в sbt 1.x компилируются на Scala 2.12. Проверь проектные алиасы форматирования. |
| Второй `compile` пересобирает неизменённые исходники или строгая Java-цель вызывает сбой | Сохрани версию компилятора, JDK, команду и первую диагностику. Проверь, применимы ли к выбранному патчу известные регрессии, например [повторная компиляция Zinc](https://github.com/scala/scala3/issues/27496) и [сбой с `-release` и multi-release JAR](https://github.com/scala/scala3/issues/27486), о которых сообщили для 3.9.0. Сохрани требования проекта к JDK до решения пользователя. |


## Circe `@JsonCodec`

Сначала установи полный import аннотации и её аргументы. Существуют разные `JsonCodec`, в том числе `io.circe.generic.JsonCodec` и `io.circe.derivation.annotations.JsonCodec`, у которых могут отличаться настройки. Для `io.circe.generic.JsonCodec` на обычном case class без настроек, если версия Circe поддерживает Scala 3 derivation, используй следующий вариант и проверь совместимость.

```scala
// Scala 2
import io.circe.generic.JsonCodec

@JsonCodec
case class User(id: String)

// Scala 3
import io.circe.Codec

case class User(id: String) derives Codec
```

Проверь, какие `Encoder` и `Decoder` были доступны до миграции, в каком scope и какими экземплярами пользовались вызовы. Учитывай `encodeOnly`, `decodeOnly`, ручные кодеки, custom instances и совместимость публичного API. В этих случаях выбери соответствующую раздельную derivation либо сохрани явные инстансы. Не создавай дублирующие кодеки.

`derives Codec` не применяет `io.circe.derivation.Configuration` автоматически. Для настроенной деривации проверь возможность `io.circe.derivation.ConfiguredCodec`, `ConfiguredEncoder` или `ConfiguredDecoder` в выбранной версии Circe. Для настроенной деривации, включая `@ConfiguredJsonCodec`, сохрани `Configuration`, преобразование имён, discriminator, defaults и структуру ADT. Подбери поддерживаемый версией Circe Scala 3 API configured derivation. Сверь исходные и полученные JSON через существующие тесты на encode и decode. При отсутствии подходящей замены или невозможности подтвердить контракт остановись и опиши блокер.

[Circe Quick Start](https://circe.github.io/circe/quickstart.html) · [Circe generic-extras](https://github.com/circe/circe-generic-extras) · [Configured derivation и Configuration](https://github.com/circe/circe/issues/2136) · [Circe derivation annotations](https://github.com/circe/circe-derivation/blob/master/modules/annotations/shared/src/main/scala/io/circe/derivation/annotations/JsonCodec.scala)


## Circe 0.14.16: auto, semiauto и discriminator

API ниже подтверждён для `io.circe %% circe-core` и `circe-generic` версии 0.14.16. Для этой и более новых версий не скачивай sources JAR и не изучай API до ошибки: применяй правила и компилируй. Сохраняй версии из проекта. Проверяй разрешение зависимостей и API только по конкретной ошибке.

- `io.circe.generic.auto.*` и `io.circe.generic.semiauto.*` доступны в `circe-generic` для Scala 3. Сохраняй обычные `deriveCodec`, `deriveEncoder` и `deriveDecoder`, если они компилируются; не заменяй работающую деривацию массово. Убрать `circe-generic-extras` не означает удалить `circe-generic`.
- `io.circe.generic.extras.Configuration` замени на `io.circe.derivation.Configuration` там, где используется configured derivation. Сохрани значение discriminator и остальные настройки. Для `deriveConfiguredCodec/Encoder/Decoder` используй `ConfiguredCodec/ConfiguredEncoder/ConfiguredDecoder.derived[T]` в scope, где доступна нужная `Configuration` и инстансы полей.

```scala
import io.circe.{Decoder, Encoder}
import io.circe.derivation.{Configuration, ConfiguredDecoder, ConfiguredEncoder}

implicit val config: Configuration = Configuration.default.withDiscriminator("type")
implicit val argumentEncoder: Encoder[ArgumentValue] = ConfiguredEncoder.derived[ArgumentValue]
implicit val argumentDecoder: Decoder[ArgumentValue] = ConfiguredDecoder.derived[ArgumentValue]
```

Сохрани scope кодеков, существующие ручные инстансы и конфигурацию; пример относится к ADT `ArgumentValue`, не добавляй повторные инстансы. Discriminator применяется к суммарному типу; проверь JSON для каждого варианта ADT и обратное чтение. Для `encodeOnly`, `decodeOnly`, defaults, переименований и нестандартных кодеков сохраняй исходную семантику. Удаляй `circe-generic-extras` только после переноса всех его использований; не удаляй другие зависимости без проверки их потребителей.

Источники: [auto](https://github.com/circe/circe/blob/v0.14.16/modules/generic/shared/src/main/scala-3/io/circe/generic/auto.scala), [semiauto](https://github.com/circe/circe/blob/v0.14.16/modules/generic/shared/src/main/scala-3/io/circe/generic/semiauto.scala), [configured derivation](https://github.com/circe/circe/blob/v0.14.16/modules/core/shared/src/main/scala-3/io/circe/derivation/ConfiguredCodec.scala).

## Подготовительный переход с ZIO Mock на ScalaMock

Применение `zio.mock.mockable` блокирует начало миграции. Остановись и сообщи пользователю, что сначала необходим отдельный переход тестов на ScalaMock Classic с ZIO Test на Scala 2.13 по [scalamock-zio-migration](../../scalamock-zio-migration/SKILL.md). Не запускай этот скилл автоматически; после завершения отдельной задачи нужен повторный аудит.

## Vulcan и sbt-avrohugger

- Vulcan 1.14.0 публикуется для Scala 3; его Scala 3 реализация `vulcan.generic` предоставляет `Codec.derive[A]` с `Mirror.Of[A]`. Сохрани версию и существующий вызов и импорт `vulcan.generic.*`, если компиляция проходит; не обновляй Vulcan только из-за миграции Scala. При ошибке проверь нужные `Codec` для полей и типы, затем фактическую диагностику. Не переходи автоматически на Vulcan 2: у него другие координаты, API и есть изменения поведения. Сравни Avro schema (имена, namespace, поля, defaults, union и logical types) и существующие примеры сериализации до и после миграции.
- Документация sbt-avrohugger 2.17.1 заявляет поддержку кода для Scala 3. Сохрани текущую версию и настройки, выполни штатную генерацию и компиляцию с выбранной Scala 3; отдельно проверь используемые source sets. Это подтверждает поддержку в целом, но не гарантирует работу всех схем и параметров на Scala 3.9. Сгенерированные файлы не редактируй вручную: при ошибке ищи причину в генераторе, его настройках или исходной схеме; не меняй контракт Avro ради компиляции. Сравни схемы и проверь доступные тесты сериализации. На третьем этапе, если предупреждение generated-кода блокирует `-Werror`, сначала проверь исправление в генераторе; при необходимости используй узкое исключение по реальной диагностике.

Источники: [Vulcan 1.14.0 Scala 3 derivation](https://github.com/typelevel/vulcan/blob/v1.14.0/modules/generic/src/main/scala-3/vulcan/generic/package.scala), [Vulcan 2 migration](https://typelevel.org/vulcan/migration.html), [sbt-avrohugger 2.17.1](https://github.com/julianpeeters/sbt-avrohugger/blob/v2.17.1/README.md).

## Cats Eq и implicit scope

Если до миграции компилировавшийся код после перехода не находит `cats.Eq[T]` (например, `No implicit Equal defined` у `===`), сначала найди прежний инстанс в проекте или подключённых библиотеках и источник его доступности. В Scala 3 package prefixes не входят в implicit scope как в Scala 2; инстанс в `package object` может перестать находиться. Сохрани реализацию и семантику сравнения: для инстанса проекта перенеси существующее определение в companion типа и объяви его через `given`; убери исходное определение и обнови явные обращения к имени при необходимости. Все новые инстансы объявляй через `given`, даже если массовый перевод `implicit` отложен на третий этап. Для стороннего типа, чей companion нельзя изменить, подключи существующий инстанс в нужном scope. Не создавай замену через универсальное равенство без подтверждения, что исходный Eq им пользовался. Проверь компиляцию и существующие тесты сравнения.

```scala
object Permission extends NewType.Of[String] with Futon.All {
  given Eq[Type] = Eq.fromUniversalEquals // только если так работал прежний Eq
}
```

## Futon.Doobie: исключение кортежей

Если в проекте есть `Futon.Doobie` с универсальными методами `readMM` и `putMM`, при переходе на Scala 3 обнови их, исключив кортежи из `C[self.Repr]`. Это предотвращает неоднозначность между общим адаптером и деривацией Doobie для кортежей. Сохрани существующие инстансы и поведение; не заменяй общий адаптер перечислением контейнеров.

```scala
import scala.util.NotGiven

implicit def readMM[C[_]](using
  i: Read[C[self.Repr]],
  notTuple: NotGiven[C[self.Repr] <:< Tuple]
): Read[C[self.Type]] =
  self.substituteTo[[x] =>> Read[C[x]]](i)

implicit def putMM[C[_]](using
  i: Put[C[self.Repr]],
  notTuple: NotGiven[C[self.Repr] <:< Tuple]
): Put[C[self.Type]] =
  self.substituteTo[[x] =>> Put[C[x]]](i)
```

Это обновление существующих методов, а не новые инстансы; массовый перевод `implicit` в `given` остаётся на третьем этапе. Проверь компиляцию кортежей и используемых контейнеров, а также существующие тесты работы с БД.

## Chimney: импорты DSL на Scala 3

При переходе на Scala 3 замени импорт Scala 2 `io.scalaland.chimney.dsl.TransformerOps` на импорт используемых методов DSL. Для `.transformInto` используй `import io.scalaland.chimney.dsl.transformInto`; если в файле применяются другие методы DSL, импортируй их явно или используй `import io.scalaland.chimney.dsl.*` в соответствии с правилами импортов проекта. Пример:

```scala
import io.scalaland.chimney.dsl.transformInto

val domainId = src.id.transformInto[DomainSubjectId]
```

Сохрани существующие `Transformer`, настройки и семантику преобразования; не заменяй использование DSL вручную и не меняй версию библиотеки без конкретной причины. После замены проверь компиляцию и существующие тесты преобразования. Если импорт исправлен, но остаётся ошибка вывода преобразования, разбирай конкретную диагностику. [Документация Chimney: Quick Start](https://chimney.readthedocs.io/en/stable/quickstart/) · [варианты импортов DSL](https://chimney.readthedocs.io/en/stable/cheatsheet/).

## Futon newtype и ZIO Schema

При замене `Derive.All` на проектный `Futon.All` проверь используемые инстансы: состав `Futon.All` может не включать `zio.schema.Schema`, даже если прежний `Derive.All` его предоставлял. Если компиляция сообщает `Deriving schema for ...Type is not supported`, сначала проверь наличие `zio.schema.Schema` для самого newtype. Для проекта, где доступен метод Futon `deriving`, добавь отсутствующий инстанс в companion newtype:

```scala
import zio.schema.Schema

object AclResourceId extends NewType.Of[String] with Futon.All:
  given Schema[AclResourceId] = deriving
```

Это `zio.schema.Schema`, а не `sttp.tapir.Schema`. Используй пример только если `deriving` доступен в проекте и инстанса ещё нет; сохрани исходную семантику схемы и проверь компиляцию и существующие тесты сериализации. Не добавляй инстансы всем newtype заранее.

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

## Tofu `Loggable` и `ZLogAnnotation` (0.14.3)

Для Tofu 0.14.3 API ниже подтверждён исходниками. Не скачивай их повторно: используй пример и проверь компиляцию. Для версии 0.14.3 и выше не проверяй API заранее; исследуй его только при конкретной ошибке. Для более старой версии действуй по фактической диагностике.

```scala
import tofu.logging.Loggable
import tofu.logging.derivation.{derived, loggable}
import tofu.logging.zlogs.ZLogAnnotation

// Вместо @derive(loggable) на case class:
case class CacheLog(key: String) derives Loggable

// Вместо loggable.generate[T] для типа с Mirror.Of[T]:
val cacheLoggable: Loggable[CacheLog] = loggable.instance[CacheLog]

// Сохранить ту же аннотацию, ключ и передаваемый Loggable:
val annotation: ZLogAnnotation[CacheLog] =
  ZLogAnnotation.make[CacheLog]("cache")(cacheLoggable)
```

Это независимые примеры derivation: не создавай одновременно дублирующие implicit-инстансы. В `ZLogAnnotation.make[A](name)(implicit Loggable[A])` второй список параметров объявлен через `implicit`; сохрани исходный способ передачи инстанса и добавляй явный аргумент только когда нужно. Не меняй имя аннотации и `make` на `makePlain` без основания. Сохрани scope инстансов и сравни поля, вложенность и поведение `@masked`, `@hidden`, `@unembed`. Для обёрток и типов без `Mirror.Of[T]` не применяй `instance` механически: сохрани существующий Loggable или найди подходящий инстанс по фактической ошибке.

Источники: [derived](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/package.scala), [instance](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/LoggingDerivationImpl.scala), [ZLogAnnotation](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/interop/zio2/logging/src/main/scala/tofu/logging/zlogs/ZLogAnnotation.scala).

## For-comprehensions после better-monadic-for

Better Fors включён по умолчанию начиная со Scala 3.8. Плагин Scala 2 убирал некоторые вызовы `withFilter` и поддерживал `implicit0`. Для `implicit0` восстанови область видимости инстанса через локальный `given` или передай инстанс явно.

Если генератор с паттерном компилируется и сохраняет поведение, оставь его. Если эффект гарантированно возвращает кортеж, но генератор падает, разнеси получение и декомпозицию.

```scala
for {
  pair <- effect
  (a, b) = pair
} yield combine(a, b)
```

Если паттерн может не совпасть, выясни прежнее поведение до правки. Генератор `case pattern <- effect` и guard `if` могут потребовать `withFilter`. Для эффекта без него обработай несовпадение явно с сохранением контракта.

[Better Fors](https://docs.scala-lang.org/scala3/reference/other-new-features/better-fors.html) · [Pattern Bindings](https://docs.scala-lang.org/scala3/reference/changed-features/pattern-bindings.html) · [better-monadic-for](https://github.com/oleg-py/better-monadic-for)

## Улучшения после миграции

- При согласованной модернизации синтаксиса переведи Scala 3 исходники на значимые отступы: `object A { ... }` → `object A:` с телом с отступом, где синтаксис поддерживается. Сохраняй группировку и семантику; build definition sbt 1.x оставь на синтаксисе Scala 2.
- Переведи `implicit val` на `given`: по умолчанию `given Foo = expression`, при использовании имени — `given x: Foo = expression`. Сохраняй область видимости, выбранный инстанс и инициализацию; поправь импорты `given`. Не преобразуй автоматически `implicit def`, параметры и `implicit class` по этому правилу. Проверь diff, форматирование, компиляцию и тесты.

- Для PureConfig 0.17.7+ удали оставшиеся deprecated импорты `pureconfig.generic.derivation.default.*` после проверки, что они используются только для встроенной деривации `ConfigReader`; проверь компиляцию и тесты.

- При удалении underscore type lambdas замени `Either[E, _]` на `[A] =>> Either[E, A]` либо именованный alias. Проверь, что каждое заменяемое `_` действительно было placeholder. После удаления последних underscore type lambdas сохрани `-Xkind-projector:underscores`.
- При согласованном `strictEquality` проверь сравнение доменных типов, enum, Java-типов, коллекций и тестовые утверждения. Добавляй `derives CanEqual` или узкие инстансы там, где типы действительно допустимо сравнивать. Избегай общего `CanEqual`, снимающего проверку для всех типов.
- Если согласована унификация синтаксиса, делай её отдельным diff. `-new-syntax` и переписывание отступов меняют разные части синтаксиса. Проверь форматирование и тесты после каждого выбранного прохода.

Источники: [переход на 3.9](https://docs.scala-lang.org/scala3/guides/migration/migrating-to-3-9.html), [переписывание синтаксиса](https://docs.scala-lang.org/scala3/guides/migration/syntax-rewriting.html).
