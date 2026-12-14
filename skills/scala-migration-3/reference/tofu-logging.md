# Tofu: логирование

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
  ZLogAnnotation.make[CacheLog]("cache")(using cacheLoggable)
```

Это независимые примеры derivation: не создавай одновременно дублирующие implicit-инстансы. В `ZLogAnnotation.make[A](name)(implicit Loggable[A])` второй список объявлен через `implicit`: если инстанс передаётся явно, используй `(using cacheLoggable)` и сохрани тот же инстанс; если он выводится автоматически, не добавляй список аргументов. Не меняй имя аннотации и `make` на `makePlain` без основания. Сохрани scope инстансов и сравни поля, вложенность и поведение `@masked`, `@hidden`, `@unembed`. Для обёрток и типов без `Mirror.Of[T]` не применяй `instance` механически: сохрани существующий Loggable или найди подходящий инстанс по фактической ошибке.

Источники: [derived](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/package.scala), [instance](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/logging/derivation/src/main/scala-3/tofu/logging/derivation/LoggingDerivationImpl.scala), [ZLogAnnotation](https://github.com/tofu-tf/tofu/blob/v0.14.3/modules/interop/zio2/logging/src/main/scala/tofu/logging/zlogs/ZLogAnnotation.scala).
