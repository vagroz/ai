# Перенос ожиданий и слоёв

## Выбор паттерна

Предпочитай ожидания в эффекте теста и явный `mock[Service]` в слое. Если существующий дизайн передаёт ожидания через слой и перенос в тело теста существенно усложняет миграцию, допустим `SimplerZIOMockMigration`, с ограничениями ниже. Независимо от паттерна сравнивай исходное и новое поведение каждого сценария.

Пример Scala 2.13 с синтаксисом `_` (в проекте с `-Xsource:3` используй его принятый синтаксис и проверяй компиляцию). Сервис и тест должны получать один экземпляр мока:

```scala
import org.scalamock.ziotest.ScalamockZIOSpec
import zio._
import zio.test._

trait UserRepository {
  def find(id: Int): Task[String]
}

object UserRepositorySpec extends ScalamockZIOSpec {
  override def spec: Spec[TestEnvironment with Scope, Any] =
    suite("repository")(
      test("returns user") {
        for {
          _ <- ZIO.serviceWith[UserRepository] { repo =>
            (repo.find _).expects(42).returnsZIO("Ada")
          }
          user <- ZIO.serviceWithZIO[UserRepository](_.find(42))
        } yield assertTrue(user == "Ada")
      }
    ).provide(mock[UserRepository])
}
```

Для теста реального сервиса добавь его слой в тот же `provide`; не создавай ещё один мок того же сервиса внутри скрытого хелпера. Если тест сам использует `ZIO.serviceWith[Repository]`, слой обязан предоставить `Repository` в окружение теста, а не только конечный сервис. Общие одинаковые зависимости можно предоставить на уровне сьюта. `provide` и `provideShared` имеют разные жизненные циклы; при shared-слоях отдельно проверь изоляцию моков и ожиданий, порядок построения и аспекты. Не выноси общие слои механически, если это меняет тесты.

## Соответствие API

| ZIO Mock / задача | ScalaMock Classic с ZIO Test |
| --- | --- |
| `ZIOSpecDefault` + `@mockable[Service]` | `ScalamockZIOSpec` + `mock[Service]` |
| Ожидание вызова | `(m.method _).expects(arg).returnsZIO(result)` внутри тестового эффекта |
| Успех / ошибка | `returnsZIO(value)` / `failsZIO(error)` для подходящей сигнатуры |
| Безаргументный метод `def get: UIO[A]` | `(() => m.get).expects().returnsZIO(value)` |
| `Mock.empty` | `mock[Service]` без ожиданий, если методы не должны вызываться; сохрани проверку неожиданных вызовов |
| Ровно `n` | `.repeated(n)` для 7.5.5; в других версиях проверь реализацию и семантику |
| Диапазон / любое число | `.repeated(min to max)` / `.anyNumberOfTimes()` только при эквивалентном исходном контракте |
| Упорядоченные / неупорядоченные ожидания | `inSequence { ... }` / `inAnyOrder { ... }`, с учётом поведения matchers |
| Assertions аргументов | ZIO Test `Assertion` можно передать в `expects` при наличии синтаксиса интеграции; см. ограничения ниже |
| Захват / динамический ответ | Соответствующие `capture` и `onCall`; сверяй типы и момент выполнения эффекта |

Таблица не означает автоматическое преобразование: сравни исходную семантику альтернатив, повторений, конкурентных вызовов, ошибок и композиции. Отдельно проверь сложные сигнатуры (перегрузки, полиморфные или каррированные методы, `ZStream`, значения по умолчанию). Используй `returns` / `onCall`, если ZIO-специфичный helper не соответствует типу. Выбирай корректный синтаксис и импорты для используемой версии Scala и ScalaMock.

В исходниках 7.5.5 `repeated(count)` вызывает `repeat(count)`, а тот задаёт диапазон `count to count`: это ровно `count`, значение по умолчанию — один вызов. Для иных версий проверяй документацию или код и не ослабляй контракт. [CallHandler 7.5.5](https://github.com/scalamock/scalamock/blob/v7.5.5/core/shared/src/main/scala/org/scalamock/handlers/CallHandler.scala).

## Ожидания внутри слоя

В ScalaMock 7.5.5 Scala 2 `createMockedLayer` принимает эффект `URIO[Service, Any]`, а не функцию от сервиса:

```scala
import org.scalamock.ziotest.{ScalamockZIOSpec, SimplerZIOMockMigration}
import zio._

object ExampleSpec extends ScalamockZIOSpec with SimplerZIOMockMigration {
  val repoLayer: ULayer[UserRepository] =
    createMockedLayer {
      ZIO.serviceWith[UserRepository] { repo =>
        (repo.find _).expects(42).returnsZIO("Ada")
      }
    }
  // Предоставь repoLayer в тесте вместе с остальными зависимостями.
}
```

Импорты и `UserRepository` предполагаются из предыдущего примера. Для другой версии проверь фактическую сигнатуру API. Не добавляй несколько независимо созданных mocked layers одного типа: они создают несколько моков, и ожидания могут относиться к другому экземпляру. Объединяй ожидания одного сервиса в один слой и прослеживай, какой экземпляр получает тестируемый сервис. Избегай инициализации ожиданий при создании объекта спеки вне тестового эффекта или построения слоя. [Исходники и предупреждение 7.5.5](https://github.com/scalamock/scalamock/blob/v7.5.5/zio/shared/src/main/scala-2/org/scalamock/ziotest/SimplerZIOMockMigration.scala).

## Подводные камни и проверка

- ZIO Test `Assertion` интегрируется как matcher через `argAssert`; по актуальной документации это может нарушать произвольный порядок обработки даже в `inAnyOrder`. Если версия поддерживает `allowUnorderedCalls`, проверь его применение и снижение подробности ошибки. Для точных значений предпочитай прямые значения и проверяй фактическое поведение конкретной версии. [Документация](https://scalamock.org/classic/zio-test/).
- `ScalamockZIOSpec` 7.5.5 добавляет инициализацию и проверку ожиданий, обработку property samples и `sequential`. При изменении базового класса не теряй собственные `aspects`, настройки и окружение спеки; проверь влияние последовательного запуска и переопределений. [Исходник](https://github.com/scalamock/scalamock/blob/v7.5.5/zio/shared/src/main/scala/org/scalamock/ziotest/internal/ScalamockZIOSpecSetup.scala).
- Для проверок ошибок сохраняй различие типизированного `fail`, дефекта и прерывания; для эффектов проверяй их реальное выполнение. Не меняй строгие ожидания на `stub`, где необъявленные вызовы обрабатываются иначе.
- Удаляй `zio.mock` импорты, аннотации и определения только после переноса всех использующих спек. Проверяй неожиданно пустой `testOnly`, незапущенные или игнорируемые тесты, и зависимости между тестовыми модулями.
