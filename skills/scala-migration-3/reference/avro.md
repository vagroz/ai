# Vulcan и генерация Avro

## Vulcan и sbt-avrohugger

- Vulcan 1.14.0 публикуется для Scala 3; его Scala 3 реализация `vulcan.generic` предоставляет `Codec.derive[A]` с `Mirror.Of[A]`. Сохрани версию и существующий вызов и импорт `vulcan.generic.*`, если компиляция проходит; не обновляй Vulcan только из-за миграции Scala. При ошибке проверь нужные `Codec` для полей и типы, затем фактическую диагностику. Не переходи автоматически на Vulcan 2: у него другие координаты, API и есть изменения поведения. Сравни Avro schema (имена, namespace, поля, defaults, union и logical types) и существующие примеры сериализации до и после миграции.
- Документация sbt-avrohugger 2.17.1 заявляет поддержку кода для Scala 3. Сохрани текущую версию и настройки, выполни штатную генерацию и компиляцию с выбранной Scala 3; отдельно проверь используемые source sets. Это подтверждает поддержку в целом, но не гарантирует работу всех схем и параметров на Scala 3.9. Сгенерированные файлы не редактируй вручную: при ошибке ищи причину в генераторе, его настройках или исходной схеме; не меняй контракт Avro ради компиляции. Сравни схемы и проверь доступные тесты сериализации.

Источники: [Vulcan 1.14.0 Scala 3 derivation](https://github.com/typelevel/vulcan/blob/v1.14.0/modules/generic/src/main/scala-3/vulcan/generic/package.scala), [Vulcan 2 migration](https://typelevel.org/vulcan/migration.html), [sbt-avrohugger 2.17.1](https://github.com/julianpeeters/sbt-avrohugger/blob/v2.17.1/README.md).
