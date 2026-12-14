# Quicklens на Scala 3

Если компилятор не находит `ModifyPimp`, а затем сообщает об отсутствии `.modify`, сначала исправь импорт. Обе ошибки могут иметь одну причину.

```diff
-import com.softwaremill.quicklens.ModifyPimp
+import com.softwaremill.quicklens.modify
```

Сохрани вызов без изменений:

```scala
config.modify(_.rolesConfig.cacheInvalidateJobBatchSize).setTo(testBatchSize)
```

Повтори компиляцию затронутого модуля и конфигурации. Не меняй версию библиотеки и не переписывай цепочку на вложенные `copy` из-за ошибки импорта. При использовании других расширений проверь их импорты отдельно.
