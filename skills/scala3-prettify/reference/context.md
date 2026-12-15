# Контекстные объявления и вызовы

Работай группами связанных определений и потребителей. Проверь изначально выбранные кодеки, readers, логгеры, `Ordering` и другие конкурирующие инстансы на реальных данных. Сохрани место деривации и видимость кастомных инстансов, особенно у [PureConfig](../../scala-migration-3/reference/pureconfig.md#место-деривации) и [Circe](../../scala-migration-3/reference/circe.md). Используй обычную сборку 3.9.x.

Для массовых простых объявлений можно отдельно применить `Seq("-Yimplicit-to-given", "-rewrite")` по [схеме sbt](rewrite.md#запуск-в-sbt) без `-source:…-migration`. Сначала проверь поддержку на выбранном патче и diff одного модуля. Этот [флаг компилятора](https://github.com/scala/scala3/blob/3.9.0/compiler/src/dotty/tools/dotc/config/ScalaSettings.scala) не правит импорты. Не полагайся на него для классов, преобразований, выбора инстансов и семантики инициализации. До проверки обычной сборки заверши перенос вручную.

## Правила замены

| Было | Цель |
| --- | --- |
| `implicit val ord: Ordering[User] = byId` | `given ord: Ordering[User] = byId`. Сохрани имя, видимость и точный тип. |
| `implicit lazy val x: T = make()` | `given x: T = make()`. Проверь циклы и однократное создание. |
| `implicit def x: T = make()` | Для повторного вычисления `given x: () => T = make()`. Обычный безусловный `given` может закэшировать результат. |
| `implicit def box[A](implicit a: Show[A]): Show[Box[A]] = build(a)` | `given box: [A] => (a: Show[A]) => Show[Box[A]] = build(a)`. Проверь явные вызовы фабрики. |
| `implicit object Foo extends TC[A]` | `given Foo: TC[A]:` с телом, если достаточно типа `TC[A]`. Для публичного singleton с дополнительными методами сохрани обычный `object Foo` и предоставь именованный `given fooInstance: Foo.type = Foo`. |
| `def f(x: X)(implicit ctx: C)` и `f(x)(ctx)` | `def f(x: X)(using ctx: C)` и `f(x)(using ctx)`. Для выводимых аргументов оставь `f(x)`. Проверь конструкторы, `override` и перегрузки. |
| `implicitly[TC[A]]` | Для явно используемого context bound обратись к имени из `as`, в остальных случаях используй `summon[TC[A]]`. Проверь зависимые типы и вывод типов. |
| `implicit ctx => body` в callback | [Проверь API библиотеки](#callback). Используй эквивалентный метод с `C ?=> R`. Если его нет, сохрани `C => R` и используй `case given C =>`. |

Безусловный [given](https://docs.scala-lang.org/scala3/reference/contextual/givens.html) обычно вычисляется при первом обращении. Для прежней eager-инициализации оставь обычный `val` на исходном месте и делегируй ему `given`. Для пересоздания используй [by-name given](https://docs.scala-lang.org/scala3/reference/contextual/more-givens.html#by-name-givens). Если прежний `implicit var` хранит изменяемое состояние, сохрани хранилище и предоставь текущее значение без кэша. Проверь явные обращения, стабильность пути и порядок эффектов.

На одном и том же компиляторе 3.9 замена двух старых `implicit` на `given` может поменять выбранный тип. При конкуренции общего и частного инстансов проверь реальное поведение до и после. При необходимости сузь импорт или передай прежний инстанс через `using`. Не меняй глобально приоритеты.

## Callback

Для каждого `implicit ctx => body` в основном коде и тестах действуй в таком порядке.

1. Проверь, есть ли в подключённой версии библиотеки эквивалентный метод или перегрузка с [контекстной функцией](https://docs.scala-lang.org/scala3/reference/contextual/context-functions.html) `C ?=> R`. Если есть, используй этот API. Передай тело напрямую. Если в теле нужен сам `ctx` по имени, напиши `ctx ?=> body`.

   Например, в [ZIO 2](https://zio.dev/guides/migrate/zio-2.x-migration-guide/) вместо `Unsafe.unsafe { implicit unsafe => runtime.unsafe.run(effect) }` вызови `Unsafe.unsafely`.

   ```scala
   Unsafe.unsafely:
     runtime.unsafe.run(effect)
   ```

2. Если такого API нет, сохрани обычную функцию `C => R` и свяжи контекст через [образец `given`](https://docs.scala-lang.org/scala3/reference/contextual/more-givens.html#pattern-bound-given-instances). Если `asComplex` принимает `Source => R`, вызов выглядит так.

   ```scala
   src.asComplex:
     case given Source => process()
   ```

   Если тело обращается к параметру по имени, используй `case source @ given Source =>`. Бери точный тип параметра из сигнатуры callback. Проверь, что образец покрывает все допустимые значения и не требует непроверяемого приведения.

Не оставляй `implicit ctx =>` и не вводи локальный `given current: C = ctx` для такой замены. Проверь компиляцию вызова, тип результата и выбор контекстного аргумента.

## Context bounds

Примени [именованные и групповые context bounds](https://docs.scala-lang.org/scala3/reference/contextual/context-bounds.html) во всех целевых модулях.

1. Объедини цепочки ограничений одного параметра типа в исходном порядке. Замени `[A: Encoder: Decoder]` на `[A: {Encoder, Decoder}]`. Фигурные скобки здесь обязательны.
2. Если в теле или сигнатуре есть явное обращение к инстансу, дай ему имя через `as`. Замени `summon` или `implicitly` прямой ссылкой только после проверки, что поиск выбирал именно этот инстанс. Учитывай локальные `given` и вложенные области видимости.
3. Если инстанс нужен только для контекстного поиска, оставь ограничение без имени. В одной группе можно сочетать оба варианта.

```scala
import io.circe.{Decoder, Encoder, Json}

def serialize[A: Encoder as encoder](value: A): Json =
  encoder(value)

def roundTrip[A: {Encoder as enc, Decoder}](value: A) =
  enc(value).as[A]
```

В `roundTrip` вызов `enc(value)` использует именованный `Encoder[A]`, а `as[A]` получает `Decoder[A]` через контекстный поиск.

Переноси подходящие параметры `(using encoder: Encoder[A])` в `[A: Encoder as encoder]` только при сохранении контракта. Сравни развёрнутые сигнатуры до и после. Компилятор помещает ограничения перед остальными параметрами последнего списка `using` или создаёт новый список в конце. Если последующий список параметров ссылается на имя ограничения, `using` появится перед этим списком.

Проверь порядок и имена аргументов в явных вызовах, `override` и зависимые типы. Например, при `(using ctx: RequestContext, enc: Encoder[A])` перенос одного `enc` в context bound поменяет порядок аргументов. В таком случае сохрани явный `using`. Проверь компиляцию потребителей и тесты. Укажи в отчёте оставшиеся цепочки и причины исключений.

## Импорты и расширения

- `import Instances.*` не импортирует новые `given`. Сначала выбирай по имени, например `import Instances.userCodec`, или по типу, например `import Instances.given Ordering[User]`. Для осознанного совместного импорта используй `import Instances.{given, *}`. Проверь и `export`. Не добавляй `.given` ко всем wildcard-импортам.
- В PureConfig 0.17.7+ убирай deprecated `pureconfig.generic.derivation.default.*` только если он использовался для встроенного `ConfigReader`. Проверь поля с default, ключи и дискриминаторы. Для Circe сравни JSON до и после, включая ошибки декодирования.
- Переноси методы `implicit class` в [extension](https://docs.scala-lang.org/scala3/reference/contextual/extension-methods.html) у прежнего владельца. Сохрани типы, видимость, контекстные параметры и оценку получателя. Обнови явные импорты класса на импорты методов.

```scala
object syntax:
  extension [A](xs: List[A])(using ord: Ordering[A])
    def sortedDistinct: List[A] = xs.distinct.sorted(using ord)
```

Если обёртку создают через `new`, указывают как тип, используют её `this`, поля, кеш или побочные эффекты конструктора, сохрани обычный класс и делегируй ему из `extension`. Проверь именованные обращения к прежнему конвертеру, операторы с `:` на конце, конфликтующие методы и стирание типов. При необходимости раздели владельцев или используй обоснованный `@targetName`. Для публикуемой библиотеки проверь совместимость с потребителями.

## Неявные преобразования

Различай методы, контекстные фабрики и преобразования по сигнатуре и использованию. Учитывай вставленные компилятором вызовы. Для поиска временно убери конкретное преобразование в изолированной копии, проверь зависимые модули и тесты. Проверь также места, где может молча выбираться другая перегрузка.

1. Требуется только `x.method` — перенеси метод в `extension`.
2. Требуется значение другого типа — предпочитай явный `x.toTarget`, `Target.from(x)` или существующий конструктор. Сохрани прежние ошибки и проверку входа. Для ID, потенциальных потерь, парсинга и эффектов сделай границу явной. Не заменяй аргумент по имени на вычисляемый заранее.
3. Автоматическая адаптация нужна для совместимости или DSL — оставь узкий именованный `given Conversion[A, B]` у прежнего владельца и импортируй адресно. Сохрани явные вызовы старого метода через обычный `def`, если они нужны. Не добавляй обратное преобразование автоматически.

В Scala 3.9 для собственного API можно разрешить преобразование на одном параметре через [Conversion.into](https://www.scala-lang.org/news/3.9/). Пример для осознанно поддерживаемого DSL.

```scala
final case class Label(value: String)

object Labels:
  given textToLabel: Conversion[String, Label] = text => Label(text)

def render(label: Conversion.into[Label]): String = label.value

import Labels.textToLabel
val greeting = render("hello")
```

`into` не создаёт преобразование. Проверь контракт до изменения сигнатуры. Для существующего внешнего API при предупреждении о вставке `given Conversion` импортируй `scala.language.implicitConversions` локально в месте использования. Не разрешай преобразования глобально. Для каждого сохранённого случая укажи типы, владельца, причину и тест. [Неявные преобразования](https://docs.scala-lang.org/ru/scala3/book/ca-implicit-conversions.html)
