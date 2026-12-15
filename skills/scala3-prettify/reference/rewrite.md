# Переписывание на текущей Scala 3.9.x

Проект перенесён напрямую с 2.13.18 на 3.9.x. Оставь выбранный патч во всех модулях. Версия компилятора, стандартная библиотека и зависимости неизменны. Меняй только временный режим языка `-source`. Не запускай `++` и не меняй `scalaVersion`.

## Один целевой проход

В обычном режиме 3.9.x уже компилируются все целевые исходники. Конструкции, которые безусловно стали ошибками, устранены на базовом этапе. Задача этого шага — исправить оставшиеся устаревшие формы. Выполни один `-source:3.9-migration -rewrite` на каждую группу исходников. Не запускай цепочку режимов 3.4–3.8 и отдельную диагностику старого приоритета `given`.

[Рекомендации к выпуску](https://www.scala-lang.org/news/3.9/) и [Migration Guide](https://docs.scala-lang.org/scala3/guides/migration/migrating-to-3-9.html) описывают последовательные проходы при переносе старых исходников. Здесь основание для сокращения — успешная обычная сборка на целевом компиляторе и реализация [MigrationVersion.needsPatch](https://github.com/scala/scala3/blob/3.9.0/compiler/src/dotty/tools/dotc/config/MigrationVersion.scala). Она проверяет режим миграции и нижний порог `warnFrom`. Например, в [парсере 3.9.0](https://github.com/scala/scala3/blob/3.9.0/compiler/src/dotty/tools/dotc/parsing/Parsers.scala) порог 3.4 проходят и `WithOperator`, и `WildcardType`, и `VarargSpliceAscription` при режиме 3.9-migration.

Не полагайся на полную эквивалентность цепочке. Для части правил важен конкретный режим, а `ImportWildcard`, `ImportRename` и `Scala2Implicits` в 3.9.0 имеют порог `future`. Не включай `-source:future` или `future-migration` ради этих правок. Используй таблицу ниже и отдельный перенос контекстных объявлений.

## Запуск в sbt

Временно включи подробные предупреждения `-deprecation` и `-feature`. Проверь локальные импорты версии языка, которые переопределяют `-source`. Пример для отдельного процесса sbt и модуля с общими опциями Compile и Test без другого `-source`.

```bash
sbt 'set core / scalacOptions ++= Seq("-source:3.9-migration", "-rewrite")' \
    'show core / Compile / scalacOptions' 'show core / Test / scalacOptions' \
    'core / clean' 'core / Test / compile'
sbt 'core / clean' 'core / compile' 'core / Test / compile'
```

- Подставь реальный модуль. Проверь делегирование настроек заранее. При переопределениях выставляй временные опции адресно в нужной конфигурации, заменяя конфликтующие флаги, включая парные формы с отдельным аргументом. В целевом миграционном проходе должен быть ровно один `-source`. В остальных оставь штатный режим 3.9. Не меняй сборку ради временных флагов.
- Учитывай повторную компиляцию Compile при запуске Test и то, что `-rewrite` пишет прямо в исходники. Если меняются общие исходники или есть пользовательские правки, работай в изолированной копии с актуальным содержимым. Проверяй состав diff, включая возможное автоматическое удаление импортов. Не переноси посторонние правки.
- В интерактивном sbt или при `--client` выполни `reload` после каждого временного прохода, включая ошибку. Не оставляй `set` для следующего шага. Если компиляция упала, проверь частичный diff уже собранных модулей. Устрани причину, при необходимости повтори тот же проход. Исправляй неподдержанные конструкции вручную в обычном режиме 3.9. Не запускай тесты с миграционными флагами.

## Что проверить вручную

| Исходная форма | Целевая форма и ограничение |
| --- | --- |
| `import p._`, `import p.{X => Y, Z => _}` | `import p.*`, `import p.{X as Y, Z as _}`. Сохрани скрытия. При объединении четырёх и более обычных имён используй `*` только при неизменном разрешении имён и инстансов. |
| `T with U` в типе | `T & U`, в типизированном паттерне `case x: (T & U) =>`. |
| `extends Base(cfg) with Logging with Metrics` | Обязательно перепиши на `extends Base(cfg), Logging, Metrics` по [правилам Scala 3](https://docs.scala-lang.org/scala3/reference/contextual/derivation.html#syntax). Сохрани порядок родителей, аргументы конструкторов, параметры типов, комментарии и `derives`. |
| `List[_]` как неизвестный тип | `List[?]`. Сохрани `-Xkind-projector:underscores` и `Either[E, _]` как конструктор типа. Отличай их от `_.field`, `case _` и скрытия импортов. |
| `f(xs: _*)`, `f _` | `f(xs*)`, `f` с проверкой перегрузки и ожидаемого типа функции. Сохрани вызовы `f()`. |
| `var field: T = _` | `scala.compiletime.uninitialized` только при прежней семантике инициализации поля. |
| Устаревший буквенный infix-вызов | Выбирай `xs.map(f)`. Сохрани намеренные `infix` и символьные операторы. Учитывай приоритет и ассоциативность. |
| Нелокальный `return` в замыкании | Разбери поток управления. Для синхронного раннего выхода рассмотри `scala.util.boundary` и `boundary.break`. Не переноси выход через отложенный эффект. |

- Проверяй правки опровержимых паттернов в `val`. Не принимай автоматически `.runtimeChecked` или `: @unchecked` без проверки риска `MatchError`.

Проверь списки родителей у `class`, `trait`, `object`, `enum` и его вариантов, в том числе в тестах. Для поиска кандидатов используй `rg -n '\bwith\b' -g '*.scala'` и проверяй контекст каждого совпадения. Заменяй только разделители родителей после `extends`. Не применяй эту замену к `new A with B`, объявлениям `given`, пересечениям типов или файлам сборки Scala 2. Заверши замену до коммита с контекстными абстракциями. На автоматическую замену в Scalafmt 3.11.5 не рассчитывай.

## Отступы и двоеточия

Для проекта со Scalafmt используй его как основной инструмент. Сохрани закреплённую версию, ширину отступов, исключения и [диалекты сборки](../../scala-migration-3/reference/verification.md#форматирование). Текущий пример рассчитан на Scalafmt 3.11.5. Для других поддерживаемых версий используй таблицу ниже. Не меняй версию форматтера только ради переименованных ключей.

Обеспечь согласование диалекта с целевым флагом Scala `-Xkind-projector:underscores`. Включи `allowUnderscoreAsTypePlaceholder`, сохрани поддержку `?` для wildcard-типов и включи все преобразования `newSyntax`. Парсер будет различать `Type.AnonymousParam` и `Type.Wildcard`, поэтому [правило переписывания](https://github.com/scalameta/scalafmt/blob/v3.11.5/scalafmt-core/shared/src/main/scala/org/scalafmt/rewrite/ConvertToNewScala3Syntax.scala) сохранит `Either[E, _]` и сможет обновить wildcard-импорты, переименования и varargs. Не включай `scala3Future`.

Используй следующие [настройки](https://scalameta.org/scalafmt/docs/configuration.html#scala3-rewrites) для [Scalafmt 3.11.5](https://github.com/scalameta/scalafmt/blob/v3.11.5/scalafmt-core/shared/src/main/scala/org/scalafmt/config/RewriteScala3Settings.scala).

```hocon
runner.dialect = scala3
runner.dialectOverride.allowUnderscoreAsTypePlaceholder = true

rewrite.scala3 {
  convertToNewSyntax = true
  newSyntax.control = true
  newSyntax.deprecated = true
  endMarker.spanHas = all
  endMarker.insert.breaks.min = 45
  optionalBraces {
    enabled = true
    fewerBraces.span.max = 3600
    fewerBraces.parensToo = false
  }
}

fileOverride {
  "glob:**/*.sbt" {
    runner.dialect = sbt1
    runner.dialectOverride.allowUnderscoreAsTypePlaceholder = false
    rewrite.scala3 = false
  }
  "glob:**/project/*.scala" {
    runner.dialect = scala212
    runner.dialectOverride.allowUnderscoreAsTypePlaceholder = false
    rewrite.scala3 = false
  }
}
```

Применяй настройки Scala 3 только к соответствующим исходникам. Пример `fileOverride` относится к sbt 1.x. Объедини его с существующими правилами, проверь вложенные каталоги метапроекта и другие исходники сборки. Явно отключай у них унаследованные преобразования Scala 3 и override для плейсхолдера, если такие файлы компилируются Scala 2.

Для других поддерживаемых версий используй соответствующие имена ключей внутри `rewrite.scala3`. Остальные настройки, включая диалект для Kind Projector и `fileOverride`, сохраняй.

| Версия | Включение | Максимальный размер блока | Преобразование круглых скобок |
| --- | --- | --- | --- |
| 3.10.1–3.10.7 | `removeOptionalBraces.enabled` | `removeOptionalBraces.fewerBracesMaxSpan` | `removeOptionalBraces.fewerBracesParensToo` |
| 3.10.8–3.11.1 | `optionalBraces.enabled` | `optionalBraces.fewerBraces.maxSpan` | `optionalBraces.fewerBraces.parensToo` |
| 3.11.2+ | `optionalBraces.enabled` | `optionalBraces.fewerBraces.span.max` | `optionalBraces.fewerBraces.parensToo` |

Автоматически добавляй `end` для конструкций длиннее 45 строк без необязательных фигурных скобок. `endMarker.insert.breaks.min = 45` означает не меньше 45 переносов строк (46 строк и более). `spanHas = all` считает конструкцию целиком. Сохраняй уже существующие `end`, в том числе в коротких конструкциях. Не включай удаление маркеров и не добавляй фигурные скобки ради длины. Учитывай [ограничения вставки Scalafmt](https://scalameta.org/scalafmt/docs/configuration.html#rewritescala3endmarkerinsertremove). Для старых версий используй эквивалентные параметры внутри `rewrite.scala3`.

| Версия | Порог вставки end | Область подсчёта |
| --- | --- | --- |
| 3.10.1–3.10.2 | `insertEndMarkerMinLines = 46` | `countEndMarkerLines = all` |
| 3.10.3–3.10.7 | `endMarker.insertMinSpan = 46` | `endMarker.spanHas = all`, `endMarker.spanIs = lines` |
| 3.10.8–3.11.1 | `endMarker.insert.minBreaks = 45` | `endMarker.spanHas = all` |
| 3.11.2+ | `endMarker.insert.breaks.min = 45` | `endMarker.spanHas = all` |

Положительный максимум включает преобразование последней группы с одним аргументом в фигурных скобках. Ограничь суммарную длину видимых токенов внутри аргумента значением 3600 для всех версий форматтера. Пробелы между токенами, отступы и переносы строк в этот размер не входят. Порог соответствует ориентиру 120 × 30 символов и не задаёт точное число строк. Для аргументов длиннее этого порога сохраняй фигурные скобки, когда они уже есть. Для `parensToo` используй `false`. Проверь прежние правила `insert`, `remove` и пресеты. Убери противоречащие цели ограничения для Scala 3, которые вставляют скобки обратно или мешают их удалению. Сохрани остальные настройки форматирования и исключения.

Перед массовым форматированием проверь небольшую выборку исходников с компиляторным флагом `-Xkind-projector:underscores` и фактической версией Scalafmt. В неё включи конструктор типа `Either[E, _]`, wildcard-тип `List[?]`, объявление `F[_]` и выражения со старыми импортами и varargs. Проверь, что первые три формы сохранены, `import p._` заменён на `import p.*`, переименование использует `as`, а `f(xs: _*)` переписано в `f(xs*)`. В той же выборке проверь класс, `for` и вызов с аргументом-блоком. Проверь границу 45/46 строк после форматирования на двух методах с многострочным телом без `end`, где Scalafmt допускает вставку. Не требуй `end` в синтаксических позициях, в которых его вставка невозможна. Убедись, что файлы метапроекта не получили синтаксис Scala 3. Проверь diff и обычную компиляцию. При несовместимости конкретной версии форматтера уточни его диалект или правила для проблемной формы. Временное отключение `newSyntax.deprecated` допустимо только для диагностики. Оставляй его выключенным постоянно лишь при доказанной необходимости, с ручным переносом оставшегося синтаксиса и объяснением в отчёте.

Если форматтера нет или проектная версия не поддерживает правила, выполни [два раздельных прохода](https://docs.scala-lang.org/scala3/guides/migration/syntax-rewriting.html) по той же схеме sbt, заменив пару флагов сначала на `Seq("-new-syntax", "-rewrite")`, затем на `Seq("-indent", "-rewrite")`. После каждого проверь обычную компиляцию. Не совмещай эти опции в одном проходе. Оставшиеся вызовы с блоком преобразуй вручную. При отсутствии поддержки автоматической вставки `end` расставь маркеры вручную в подходящих конструкциях длиннее 45 строк.

```scala
object Buckets:
  def active(ids: List[Int]): List[Int] =
    ids.filter: id =>
      id >= 0 && id < 1000000

  def label(id: Int): String =
    if id < 0 then "invalid" else id.toString
```

- Используй `:` для непустых тел классов, объектов, трейтов и подходящих аргументов-блоков. После `=`, `=>`, `match`, `then`, `else`, `do`, `yield` и `extension (x: T)` достаточно переноса с отступом.
- Сохрани обязательные скобки в групповых импортах, интерполяции и цитатах макросов. Проверь привязку `else`, `catch`, `finally`, вызовы с несколькими списками аргументов, цепочки `.map` / `.flatMap` и вложенные ZIO Test DSL. Не меняй границы лямбд и содержимое многострочных строк.
- Повторный запуск форматтера не должен менять результат. Проверь штатные задачи, например `scalafmtCheckAll` и `scalafmtSbtCheck`, если они подключены. Подтверди результат чистой компиляцией и тестами.
