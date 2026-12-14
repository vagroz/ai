# Параметры компилятора

## Примеры настроек Scala 3.9.x

Места применения настроек и порядок переключения компилятора описаны в [migration.md](migration.md#2-переключи-сборку). Примеры ниже относятся к выбранной 3.9.x; включай проверки по правилам ниже.

Используй этот набор как справочник, а не как обязательную полную замену. При миграции сохраняй уже включённые проверки или их подтверждённые аналоги для Scala 3. Новые предупреждения и проверки, отсутствовавшие на Scala 2, не включай при миграции. Сохрани структуру и порядок применения `Compile`, `Test` и отдельных модулей. Проверь эффективные значения через `show ... / scalacOptions`.

```scala
private lazy val availableProcessors: Int = Math.min(
  java.lang.Runtime.getRuntime.availableProcessors(),
  16
)

lazy val scala3BaseOptions: Seq[String] = Seq(
  "-encoding", "UTF-8",
  "-deprecation",
  "-feature",
  "-unchecked",
  "-Wvalue-discard",
  "-Wunused:imports,locals,privates,patvars,params",
  "-Xkind-projector:underscores",
  "-explain",
  "-explain-types",
  "-Xmax-inlines", "64",
  "-Ybackend-parallelism", availableProcessors.toString
)
```

В `params` уже входят `explicits`, `implicits` и `synthetics`. Не подавляй предупреждения только ради зелёной сборки.

## Enumeratum на Scala 3

Если в модуле есть `findValues` из Enumeratum (включая `ValueEnum`), добавь `-Yretain-trees` в его Scala 3 `scalacOptions` сразу при переключении сборки, до первой компиляции. Настрой его для `Compile` и тестовых конфигураций, где компилируются такие объявления, и сохрани в итоговой сборке. Флаг сохраняет деревья классов верхнего уровня для доступа из макросов. Для `ValueEnum` он требуется по документации Enumeratum.

[Документация Enumeratum](https://github.com/lloydmeta/enumeratum#installation) · [Опции компилятора Scala 3](https://docs.scala-lang.org/scala3/guides/migration/options-new.html)

## Диагностика ошибок

Добавь `-explain` сразу при переключении модулей на Scala 3. Сохрани его в итоговых `scalacOptions` для `Compile` и тестовых конфигураций, чтобы получать подробные объяснения ошибок. Это диагностический флаг, он не включает новые предупреждения.

## Выбор флагов по результатам аудита

| Если | То |
| --- | --- |
| Во всех проектах | Включи и сохрани `-Xkind-projector:underscores`: `_` — placeholder type lambda, `?` — wildcard. Сохрани существующие лямбды с `_`, например `Either[E, _]` в позиции `F[_]`. Для `*`, `Lambda` и `λ` предпочитай `_`, а для сложных случаев используй [правила миграции](migration.md#4-приведи-исходники-к-синтаксису-scala-3). |
| Для исходной Scala 2 заданы плагины `kind-projector` или `better-monadic-for` | Убери эти зависимости и их `-P:`-опции из конфигураций модулей, переведённых на Scala 3. Для Kind Projector используй встроенный флаг по строкам выше. Поведение for-comprehensions проверяй по [pitfalls.md](pitfalls.md#for-comprehensions-после-better-monadic-for). |
| Проект уже полагается на `-language:implicitConversions` | Сохрани флаг в существующей области. Если он не нужен, не добавляй глобально по умолчанию. |
| На Scala 2 включены `-Xlint:private-shadow` или `-Xlint:type-parameter-shadow` | Перенеси каждую действующую проверку на `-Wshadow:private-shadow` или `-Wshadow:type-parameter-shadow`. |
| На Scala 2 использовался `semanticdb-scalac` или проекту нужен SemanticDB | Используй существующую sbt-настройку `semanticdbEnabled := true` в нужной области. Для Scala 3 убери прежний Scala 2 compiler plugin и проверь задачу, которая читает SemanticDB. |
| Текущая конфигурация задаёт поддерживаемый `-release` или JDK сборки новее минимальной Java в эксплуатации | Сохрани или задай `-release` с фактической целевой версией. Например, `Seq("-release", "17")` для runtime на Java 17 и сборки на более новом JDK. Проверь настройки `javacOptions`, если проект компилирует Java. Если эксплуатация требует Java ниже 17, остановись и вынеси это на решение пользователя. |
| Предупреждения в generated-коде | Проверь поддержку Scala 3 генератором при ошибке сборки. Не редактируй результат генерации и не вводи подавления ради чистого лога. |

При сравнении Scala 2 и 3 удаляй Scala 2-only опции из конфигурации целевых модулей. У `-Xsource-features:*`, ряда `-Xlint:*`, `-Wmacros:*` и `-Ymacro-*` прямой замены может не быть. Если предупреждение существовало раньше, проверь его семантику по таблице, а неподдерживаемые проверки укажи в отчёте.

## Источники

- [Таблица опций Scala 2.13.18 и Scala 3.9.0](https://docs.scala-lang.org/scala3/guides/migration/compiler-options.html)
- [Kind Projector](https://docs.scala-lang.org/scala3/guides/migration/kind-projector.html)
- [Семантика `-Wunused`](https://scalacenter.github.io/scalafix/docs/rules/RemoveUnused.html)
