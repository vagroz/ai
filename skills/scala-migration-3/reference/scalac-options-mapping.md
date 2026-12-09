# Параметры компилятора

## Итоговая базовая конфигурация Scala 3.9.x

Места применения настроек и порядок переключения компилятора описаны в [migration.md](migration.md#2-переключи-сборку). Для промежуточного компилятора 3.3 адаптируй только нужные опции по его справке, используя `-Ykind-projector`. Полный набор ниже предназначен для итоговой 3.9.x.

Встрой этот набор в существующие настройки проекта. Сохрани его структуру и порядок применения `Compile`, `Test` и отдельных модулей. Проверь эффективные значения через `show ... / scalacOptions`.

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
  "-Werror",
  "-explain",
  "-explain-types",
  "-Xmax-inlines", "64",
  "-Ybackend-parallelism", availableProcessors.toString
)
```

В `params` уже входят `explicits`, `implicits` и `synthetics`. После каждой временной диагностики или компиляции с `-rewrite` восстанови `-Werror` в итоговой сборке. Ослабление разрешено только для промежуточных прогонов Scala 3. Если нужно подавить отдельное предупреждение, проверь его источник и правило проекта.

## Выбор флагов по результатам аудита

| Если | То |
| --- | --- |
| В используемых исходниках имеются type lambdas с `_`, например `Either[E, _]` в позиции `F[_]` | Включи `-Xkind-projector:underscores` и сохрани эти лямбды при миграции. Для wildcard используй `?`. Остатки `*`, `Lambda` и `λ` проверяй по месту и исправляй нативной type lambda, если выбранный режим их не принимает. |
| Type lambdas с `_` отсутствуют | Включи `-Xkind-projector`. К примеру, `Either[E, *]` имеет смысл type lambda в этом режиме. Обычная декларация `F[_]` и старый `_`-wildcard сами по себе не требуют `:underscores`. |
| Нужен промежуточный проход на Scala 3.3 | Используй соответствующий режим `-Ykind-projector` или `-Ykind-projector:underscores` для 3.3. При переключении на 3.7.4 или выбранный патч 3.9.x используй `-Xkind-projector` с тем же режимом. |
| Для исходной Scala 2 заданы плагины `kind-projector` или `better-monadic-for` | Убери эти зависимости и их `-P:`-опции из конфигураций модулей, переведённых на Scala 3. Для Kind Projector используй встроенный флаг по строкам выше. Поведение for-comprehensions проверяй по [pitfalls.md](pitfalls.md#for-comprehensions-после-better-monadic-for). |
| Проект уже полагается на `-language:implicitConversions` | Сохрани флаг в существующей области. Если он не нужен, не добавляй глобально по умолчанию. |
| На Scala 2 включены `-Xlint:private-shadow` или `-Xlint:type-parameter-shadow` | Перенеси каждую действующую проверку на `-Wshadow:private-shadow` или `-Wshadow:type-parameter-shadow`. |
| На Scala 2 использовался `semanticdb-scalac` или проекту нужен SemanticDB | Используй существующую sbt-настройку `semanticdbEnabled := true` в нужной области. Для Scala 3 убери прежний Scala 2 compiler plugin и проверь задачу, которая читает SemanticDB. |
| Текущая конфигурация задаёт поддерживаемый `-release` или JDK сборки новее минимальной Java в эксплуатации | Сохрани или задай `-release` с фактической целевой версией. Например, `Seq("-release", "17")` для runtime на Java 17 и сборки на более новом JDK. Проверь настройки `javacOptions`, если проект компилирует Java. Если эксплуатация требует Java ниже 17, остановись и вынеси это на решение пользователя. |
| Предупреждения приходят из сгенерированного кода | Сначала проверь поддержку Scala 3 генератором. Для неизбежного предупреждения используй точечный `-Wconf` в затронутом модуле. Проверь шаблон по реальному пути из диагностики и справке `-Wconf:help` целевого компилятора. Сохраняй действующие исключения только после такой проверки. |
| Базовая сборка впервые прошла | Включи `-Wnonunit-statement` отдельным шагом и проверь найденные места. Этот флаг ловит неиспользуемое значение в позиции инструкции внутри блока. `-Wvalue-discard` относится к приведению выражения к ожидаемому `Unit`. |
| После первой зелёной сборки имеются `@nowarn` | Включи `-Wunused:nowarn` и проверь подавления, которые больше не срабатывают. |
| Нужна проверка инициализации классов, в том числе если использовался `-Xcheckinit` | После первой зелёной сборки попробуй отдельный диагностический прогон с `-Wsafe-init`. Это экспериментальный статический анализ. Постоянное включение согласуй как улучшение. |

## Флаги, требующие отдельного решения

- Для первой миграции используй стандартный языковой режим выбранного патча Scala 3.9.x. `-source:...-migration` и `-rewrite` применяй только на промежуточных проходах. Удали их из итоговой конфигурации.
- `-new-syntax` вводит требование к синтаксису `if`/`while`/`for`. Если команда хочет обязательный стиль, согласуй его в режиме улучшений. `-source:future` оставь отдельным решением, так как он включает будущие правила языка.
- `-language:strictEquality` включай только в режиме улучшений после ответа пользователя. Правило влияет на допустимость `==` и `!=` через `CanEqual`. Исключения для тестов требуют отдельного решения.
- При сравнении Scala 2 и 3 удаляй Scala 2-only опции из конфигурации целевых модулей. У `-Xsource-features:*`, ряда `-Xlint:*`, `-Wmacros:*` и `-Ymacro-*` прямой замены может не быть. Если предупреждение существовало раньше, проверь его семантику по таблице, а неподдерживаемые проверки укажи в отчёте.

## Источники

- [Таблица опций Scala 2.13.18 и Scala 3.9.0](https://docs.scala-lang.org/scala3/guides/migration/compiler-options.html)
- [Kind Projector](https://docs.scala-lang.org/scala3/guides/migration/kind-projector.html)
- [Семантика `-Wunused`](https://scalacenter.github.io/scalafix/docs/rules/RemoveUnused.html)
- [Safe Initialization](https://www.scala-lang.org/api/3.9_LTS/docs/other-new-features/safe-initialization.html)
- [Multiversal Equality](https://docs.scala-lang.org/scala3/reference/contextual/multiversal-equality.html)
