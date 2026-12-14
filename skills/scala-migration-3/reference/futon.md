# Futon

## Futon.Doobie: исключение кортежей

Если в проекте есть `Futon.Doobie` с универсальными методами `readMM` и `putMM`, при переходе на Scala 3 обнови их, исключив кортежи из `C[self.Repr]`. Это предотвращает неоднозначность между общим адаптером и деривацией Doobie для кортежей. Сохрани существующие инстансы и поведение; не заменяй общий адаптер перечислением контейнеров.

Сохрани работающие type lambdas с `_`. Для вложенных `λ[x => Read[C[x]]]` и `λ[x => Put[C[x]]]` используй локальные именованные типы, как в примере. `Read[C[_]]` ставит placeholder внутри `C` и не выражает требуемую абстракцию над всей композицией.

```scala
import scala.util.NotGiven

given readMM[C[_]](using
  i: Read[C[self.Repr]],
  notTuple: NotGiven[C[self.Repr] <:< Tuple]
): Read[C[self.Type]] =
  type ReadContainer[X] = Read[C[X]]
  self.substituteTo[ReadContainer](i)

given putMM[C[_]](using
  i: Put[C[self.Repr]],
  notTuple: NotGiven[C[self.Repr] <:< Tuple]
): Put[C[self.Type]] =
  type PutContainer[X] = Put[C[X]]
  self.substituteTo[PutContainer](i)
```

Пример показывает замену существующих методов, а не дополнительные инстансы: удали старые определения, чтобы не создать дубликаты. При переходе на `given` сохрани имена, область видимости, явные обращения и поведение импортов. Исключение кортежей меняет применимость инстансов и добавляет контекстный параметр в сигнатуру: проверь публичный контракт и совместимость потребителей; если их нельзя сохранить, согласуй изменение с пользователем. Если сохранение контракта требует оставить старые определения `implicit def`, точечно обнови их и не проводи массовый перевод. Новые инстансы объявляй только через `given`. Проверь компиляцию кортежей и используемых контейнеров, а также существующие тесты работы с БД.

## Futon newtype и ZIO Schema

При замене `Derive.All` на проектный `Futon.All` проверь используемые инстансы: состав `Futon.All` может не включать `zio.schema.Schema`, даже если прежний `Derive.All` его предоставлял. Если компиляция сообщает `Deriving schema for ...Type is not supported`, сначала проверь наличие `zio.schema.Schema` для самого newtype. Для проекта, где доступен метод Futon `deriving`, добавь отсутствующий инстанс в companion newtype:

```scala
import zio.schema.Schema

object AclResourceId extends NewType.Of[String] with Futon.All:
  given Schema[AclResourceId] = deriving
```

Это `zio.schema.Schema`, а не `sttp.tapir.Schema`. Используй пример только если `deriving` доступен в проекте и инстанса ещё нет; сохрани исходную семантику схемы и проверь компиляцию и существующие тесты сериализации. Не добавляй инстансы всем newtype заранее.
