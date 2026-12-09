# Ошибки и особенности миграции

## Маршрут и автоматические переписывания

Порядок правок сборки и исходников выполняй по [migration.md](migration.md). Таблица ниже уточняет версии компиляторов для автоматических проходов.

1. На Scala 2.13.18 заверши исходный аудит. Отдельно подготовь зависимости и Java, если это нужно для целевой сборки.
2. Если промежуточные зависимости собираются под 3.3.9, сначала устрани несовместимости Scala 2 → Scala 3 там. Для диагностики и переписываний используй `-source:3.0-migration`, затем `-source:3.3-migration`, по необходимости добавляя `-rewrite`. Используй `-Ykind-projector` с выбранным режимом для этой версии.
3. Если нужны автоматические переписывания после 3.3, рекомендуемая последовательность компиляторов и флагов приведена ниже. Запускай каждый проход отдельно. Для проекта с небольшим количеством несовместимостей можно внести соответствующие изменения вручную.

| Компилятор | Последовательные `-source` для проходов с `-rewrite` |
| --- | --- |
| 3.3.9 | `3.0-migration`, `3.3-migration` |
| 3.7.4 | `3.4-migration`, `3.6-migration`, `3.7-migration` |
| Выбранный патч 3.9.x | `3.8-migration`, `3.9-migration` |

Перед запуском проверь области исходников и текущий diff. При непустых конфликтах с пользовательскими изменениями используй изолированную копию или правки по месту. `-rewrite` записывает исходники и обычно не применяет изменения при ошибках компиляции. После каждого прохода просмотри diff, отклонения от принятого синтаксиса и generated sources. После диагностической компиляции удали режимы переписывания, установи финальные флаги, верни `-Werror` и отдельно проверь `Compile` и `Test`.

## Быстрая диагностика

| Признак | Действие |
| --- | --- |
| `macro has not been expanded`, `Scala 2 macro cannot be used in Scala 3` | Найди определение и артефакт. При собственном макросе, любом использовании `io.estatico.newtype` или применении `zio.mock.mockable` остановись и сообщи точное место. Для библиотечного вызова проверь доступную Scala 3-версию или известную замену. Если решения не найдено, сообщи конкретную ошибку. |
| `TASTy file ... more recent` | Найди артефакт и зависимость, которая его привела. Для промежуточного компилятора используй совместимый вариант или зафиксируй необходимость точечных правок на 3.9. Для ошибки в финальной сборке согласуй совместимую зависимость. |
| В одном classpath одновременно `foo_2.13` и `foo_3` | Найди обе цепочки через `dependencyTree`. Выбери совместимые версии зависимостей, которые сходятся к одной линии. Исключения применяй только после проверки, кто использует удаляемый артефакт. |
| После перехода выбрался другой implicit или instance стал неоднозначным | Сверь исходный инстанс и фактического кандидата. Предпочитай точечный import, явный аргумент или типовую аннотацию. Проверь тесты и контракты. Массовую замену `implicit` на `given` проводи отдельным шагом, если она нужна. |
| Ошибка `withFilter is not a member`, `implicit0` или изменился результат `for` | Проверь статический тип генератора и исходное поведение при несовпадении паттерна. Следуй разбору ниже. |
| `xs.toArray(ClassTag.Int)` и другие явные аргументы контекстных параметров | В Scala 3.9 таким вызовам может требоваться `using`. Применяй `xs.toArray(using ClassTag.Int)` по смыслу. Проход через 3.7.4 с `-source:3.7-migration -rewrite` может исправить вызовы до смены стандартной библиотеки. |
| После переписывания `case x: A & B =>` не компилируется | В паттерне с пересечением попробуй `case x: (A & B) =>`. Оператор `&` в типе не заменяет `with` в `extends`. |
| ZIO `.provide` требует слой для `Nothing` | Проверь ожидаемое окружение эффекта и тип, который вывел builder или endpoint. Добавь ожидаемый тип эффекта или явный аргумент типа на границе, где теряется точность. Затем проверь состав слоёв. |
| PureConfig сообщает `No given ConfigReader` | Проверь Scala 3-модуль деривации и поддержку `derives ConfigReader` в выбранной версии. Найди отсутствующий `ConfigReader` поля. Сохрани имеющийся reader или помести его в companion соответствующего типа либо в область видимости деривации. Проверь чтение существующего конфига. |
| Circe не выводит кодек или перестала раскрываться макроаннотация | Проверь поддержку конкретного API в выбранном `_3`-артефакте. Для `@JsonCodec` используй отдельное правило ниже. Для `@derive(loggable)` и `loggable.generate` используй правило Tofu ниже. Для остальных библиотечных аннотаций проверь доступную замену при ошибке сборки. Если меняешь способ деривации, проверь имена полей, discriminator и ключи `Map` через `KeyEncoder` и `KeyDecoder` на существующих JSON-примерах. |
| У уже используемого Futon нет Doobie, Circe, Tapir или другого инстанса | Найди точный инстанс и его прежний источник. Сохрани семантику mapping, JSON и схемы. Добавляй нужное определение точечно. Проверяй Doobie `Read`/`Write` и `Get`/`Put` по фактическому вызову. Если диагностика явно указывает на конфликт общего адаптера коллекций с деривацией кортежей `Read`, сузь адаптер до реально используемых контейнеров и проверь чтение массивов и составных строк. Для ключей `Map` проверь `KeyEncoder` и `KeyDecoder` в Circe или `Schema` ключа при использовании zio-schema. |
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

case class User(id: String) derives Codec.AsObject
```

Проверь, какие `Encoder` и `Decoder` были доступны до миграции, в каком scope и какими экземплярами пользовались вызовы. Учитывай `encodeOnly`, `decodeOnly`, ручные кодеки, custom instances и совместимость публичного API. В этих случаях выбери соответствующую раздельную derivation либо сохрани явные инстансы. Не создавай дублирующие кодеки.

`Codec.AsObject` не применяет `io.circe.derivation.Configuration` автоматически. Для настроенной деривации проверь возможность `io.circe.derivation.ConfiguredCodec`, `ConfiguredEncoder` или `ConfiguredDecoder` в выбранной версии Circe. Для настроенной деривации, включая `@ConfiguredJsonCodec`, сохрани `Configuration`, преобразование имён, discriminator, defaults и структуру ADT. Подбери поддерживаемый версией Circe Scala 3 API configured derivation. Сверь исходные и полученные JSON через существующие тесты на encode и decode. При отсутствии подходящей замены или невозможности подтвердить контракт остановись и опиши блокер.

[Circe Quick Start](https://circe.github.io/circe/quickstart.html) · [Circe generic-extras](https://github.com/circe/circe-generic-extras) · [Configured derivation и Configuration](https://github.com/circe/circe/issues/2136) · [Circe derivation annotations](https://github.com/circe/circe-derivation/blob/master/modules/annotations/shared/src/main/scala/io/circe/derivation/annotations/JsonCodec.scala)


## Подготовительный переход с ZIO Mock на ScalaMock

Применение `zio.mock.mockable` блокирует начало миграции. В отдельной задаче на Scala 2.13 выбери версию `org.scalamock %% scalamock-zio` со scope `Test`, доступную для текущей Scala и целевой Scala 3. Перенеси затронутые спеки на `ScalamockZIOSpec`. Подавай `mock[Service]` через `.provide(...)` и настраивай ожидания внутри тестового эффекта через `ZIO.serviceWith[Service]`.

Перенеси проверки аргументов, числа вызовов, порядка и ожидаемых ошибок. Для эффектов используй `returnsZIO` и `failsZIO`. Удали старые применения `@mockable` после переноса и запусти `Test / compile` и затронутые тесты на Scala 2.13. После этого повтори аудит. Оставляй в `ZLayer` тип сервиса и получай мок под этим типом через ZIO. [Руководство ScalaMock Classic для ZIO Test](https://scalamock.org/classic/zio-test/#migration-from-zio-mock)

## Tofu `Loggable`

Для `@derive(loggable)` от Derevo проверь наличие Scala 3 API в выбранной версии Tofu. Если доступен extension `derived`, используй `derives Loggable` и явный импорт extension.

```scala
import tofu.logging.Loggable
import tofu.logging.derivation.derived

case class CacheLog(key: String) derives Loggable
```

В явных определениях инстансов замени `loggable.generate[T]` на `loggable.instance[T]`, если доступен `Mirror.Of[T]`. Сохрани существующее размещение инстансов и проверь, что поиск выбирает тот же инстанс. Сравни поля и вложенность структурированных логов и поведение `@masked`, `@hidden` и `@unembed`, если они используются. [Extension `derived` в Tofu](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/package.scala) · [Реализация `instance`](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/LoggingDerivationImpl.scala)

## For-comprehensions после better-monadic-for

Better Fors включён по умолчанию начиная со Scala 3.8. На промежуточной Scala 3.7 он доступен через `-preview`. Плагин Scala 2 убирал некоторые вызовы `withFilter` и поддерживал `implicit0`. Для `implicit0` восстанови область видимости инстанса через локальный `given` или передай инстанс явно.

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

- При удалении underscore type lambdas замени `Either[E, _]` на `[A] =>> Either[E, A]` либо именованный alias. Проверь, что каждое заменяемое `_` действительно было placeholder. После удаления последних underscore type lambdas переключи флаг на `-Xkind-projector`.
- При согласованном `strictEquality` проверь сравнение доменных типов, enum, Java-типов, коллекций и тестовые утверждения. Добавляй `derives CanEqual` или узкие инстансы там, где типы действительно допустимо сравнивать. Избегай общего `CanEqual`, снимающего проверку для всех типов.
- Если согласована унификация синтаксиса, делай её отдельным diff. `-new-syntax` и переписывание отступов меняют разные части синтаксиса. Проверь форматирование и тесты после каждого выбранного прохода.

Источники: [переход на 3.3](https://docs.scala-lang.org/scala3/guides/migration/migrating-to-3-3.html), [переход на 3.9](https://docs.scala-lang.org/scala3/guides/migration/migrating-to-3-9.html), [переписывание синтаксиса](https://docs.scala-lang.org/scala3/guides/migration/syntax-rewriting.html).
