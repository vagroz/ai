# Tofu: логирование

## Tofu `Loggable` и `ZLogAnnotation` (0.14.3)

Для Tofu 0.14.3 API ниже подтверждён исходниками. Не скачивай их повторно: используй пример и проверь компиляцию. Для версии 0.14.3 и выше не проверяй API заранее; исследуй его только при конкретной ошибке. Для более старой версии действуй по фактической диагностике.

### Локальная деривация

Если инстанс автоматически выводился на модели или в её компаньоне, **обязательно используй `derives Loggable`** независимо от синтаксиса Scala 2, включая `@derive(loggable)` и `implicit val` с `loggable.generate[T]`. При продолжении миграции замени и локальный `given Loggable[T] = loggable.instance`. Импортируй `tofu.logging.derivation.derived`, удали дублирующий инстанс и неиспользуемый импорт `loggable`. Сохрани остальные тайпклассы, методы модели и компаньона, включая перегрузки `apply`.

```scala
import tofu.logging.Loggable
import tofu.logging.derivation.derived

case class LogCaveat(
  name: Option[String],
  context: Map[String, String]
) derives Loggable
```

Оставляй явную локальную деривацию только при конкретном препятствии, например если изменится формат логов, выбор вложенного инстанса или публичный API. Сохрани ручные реализации и инстансы с дополнительной обработкой.

### Деривация вне компаньона

Если `loggable.generate[T]` вызывался в отдельном модуле инстансов или для явно передаваемого значения вне компаньона, сохрани область видимости. Для типа с `Mirror.Of[T]` используй `loggable.instance[T]`. В этом примере `CacheLog` — существующий тип без `derives Loggable`.

```scala
import tofu.logging.Loggable
import tofu.logging.derivation.loggable
import tofu.logging.zlogs.ZLogAnnotation

val cacheLoggable: Loggable[CacheLog] = loggable.instance[CacheLog]

val annotation: ZLogAnnotation[CacheLog] =
  ZLogAnnotation.make[CacheLog]("cache")(using cacheLoggable)
```

В `ZLogAnnotation.make[A](name)(implicit Loggable[A])` второй список объявлен через `implicit`: если инстанс передаётся явно, используй `(using cacheLoggable)` и сохрани тот же инстанс; если он выводится автоматически, не добавляй список аргументов. Не меняй имя аннотации и `make` на `makePlain` без основания. Сохрани scope инстансов и сравни поля, вложенность и поведение `@masked`, `@hidden`, `@unembed`. Для обёрток и типов без `Mirror.Of[T]` не применяй `instance` механически: сохрани существующий Loggable или найди подходящий инстанс по фактической ошибке.

Источники: [derived](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/package.scala), [instance](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/LoggingDerivationImpl.scala), [ZLogAnnotation](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/interop/zio2/logging/src/main/scala/tofu/logging/zlogs/ZLogAnnotation.scala).
