# Chimney

## Chimney: импорты DSL на Scala 3

При переходе на Scala 3 замени импорт Scala 2 `io.scalaland.chimney.dsl.TransformerOps` на импорт используемых методов DSL. Для `.transformInto` используй `import io.scalaland.chimney.dsl.transformInto`; если в файле применяются другие методы DSL, импортируй их явно или используй `import io.scalaland.chimney.dsl.*` в соответствии с правилами импортов проекта. Пример:

```scala
import io.scalaland.chimney.dsl.transformInto

val domainId = src.id.transformInto[DomainSubjectId]
```

Сохрани существующие `Transformer`, настройки и семантику преобразования; не заменяй использование DSL вручную и не меняй версию библиотеки без конкретной причины. После замены проверь компиляцию и существующие тесты преобразования. Если импорт исправлен, но остаётся ошибка вывода преобразования, разбирай конкретную диагностику. [Документация Chimney: Quick Start](https://chimney.readthedocs.io/en/stable/quickstart/) · [варианты импортов DSL](https://chimney.readthedocs.io/en/stable/cheatsheet/).
