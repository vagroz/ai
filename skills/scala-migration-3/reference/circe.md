# Circe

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

Пример `ConfiguredEncoder` и `ConfiguredDecoder` с discriminator также проверен на 0.14.15 для обоих модулей. Это не подтверждает остальные API раздела для 0.14.15.

- `io.circe.generic.auto.*` и `io.circe.generic.semiauto.*` доступны в `circe-generic` для Scala 3. Сохраняй обычные `deriveCodec`, `deriveEncoder` и `deriveDecoder`, если они компилируются; не заменяй работающую деривацию массово. Убрать `circe-generic-extras` не означает удалить `circe-generic`.
- `io.circe.generic.extras.Configuration` замени на `io.circe.derivation.Configuration` там, где используется configured derivation. Сохрани значение discriminator и остальные настройки. Для `deriveConfiguredCodec/Encoder/Decoder` используй `ConfiguredCodec/ConfiguredEncoder/ConfiguredDecoder.derived[T]` в scope, где доступна нужная `Configuration` и инстансы полей.

```scala
import io.circe.{Decoder, Encoder}
import io.circe.derivation.{Configuration, ConfiguredDecoder, ConfiguredEncoder}

given config: Configuration = Configuration.default.withDiscriminator("type")
given argumentEncoder: Encoder[ArgumentValue] = ConfiguredEncoder.derived[ArgumentValue]
given argumentDecoder: Decoder[ArgumentValue] = ConfiguredDecoder.derived[ArgumentValue]
```

Сохрани scope кодеков, существующие ручные инстансы и конфигурацию; пример относится к ADT `ArgumentValue`, не добавляй повторные инстансы. Discriminator применяется к суммарному типу; проверь JSON для каждого варианта ADT и обратное чтение. Удаляй `circe-generic-extras` только после переноса всех его использований; не удаляй другие зависимости без проверки их потребителей.

Источники: [auto](https://github.com/circe/circe/blob/v0.14.16/modules/generic/shared/src/main/scala-3/io/circe/generic/auto.scala), [semiauto](https://github.com/circe/circe/blob/v0.14.16/modules/generic/shared/src/main/scala-3/io/circe/generic/semiauto.scala), [configured derivation](https://github.com/circe/circe/blob/v0.14.16/modules/core/shared/src/main/scala-3/io/circe/derivation/ConfiguredCodec.scala).
