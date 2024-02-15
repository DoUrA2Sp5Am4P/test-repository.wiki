# Создание выражения
```
curl -i -X POST http://localhost:8080/expressions?expression=<выражение>
```
![1](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/91dbaf76-bedf-4e3b-88ea-7d70de29aae4)
# Просмотр статусов всех выражений
```
curl -i -X GET http://localhost:8080/expressions
```
Поля  возвращаемого JSON
## id
## expression
## status
Возможные статусы: "Createad","Processing","Compleated"
## created_at
Время в формате RFC3339
## completed_at
Время в формате RFC3339
![2](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/38b6e274-65fc-4d78-9ca1-2f31bbde0437)
# Просмотр статуса выражения по id
```
curl -i -X GET http://localhost:8080/expressions/<id выражения>
```
Если выражение не найдено возвращает 404
Поля  возвращаемого JSON
## id
## expression
## status
Возможные статусы: "Createad","Processing","Compleated"
## created_at
Время в формате RFC3339
## completed_at
Время в формате RFC3339
![3](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/991c98e4-90d7-4b6c-9521-de04e2ba8ee9)
# Информация о времени выполнения операций
```
curl -i -X GET http://localhost:8080/operations
```
Поля  возвращаемого JSON
## name
("Сложение", "Вычитание", "Умножение", "Деление")
## execution_time
Время выполнения в секундах (по умолчанию для сложения - 1, для вычитания -2, для умножения - 3, для деления - 4)
![4](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/c99815a3-fafb-4ead-8cd0-43e188321c06)
# Изменение времени выполнения для операций
```
curl -i -X POST http://localhost:8080/operations/addition?time=<время в секундах>
curl -i -X POST http://localhost:8080/operations/subtraction?time=<время в секундах>
curl -i -X POST http://localhost:8080/operations/multiplication?time=<время в секундах>
curl -i -X POST http://localhost:8080/operations/division?time=<время выполнения в секундах>
```
При успешном изменении возвращает "Changed OK"
При ошибке "Invalid operations"
![5](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/620b4a51-4034-4e55-99f3-9ae539032755)
# Получение задачи для вычисления
```
curl -i -X GET http://localhost:8080/tasks
```
Данную операцию совершает worker, для получения новой задачи.
**Внимание: полученная задача удаляется из списка задач.**
_Не рекомендую выполнять данную операцию, так как какое-нибудь выражение может навсегда остаться в статусе Processing._
# Получение результатов вычислений
```
curl -i -X GET http://localhost:8080/results
```
## id
## value
По умолчанию, если выражение не посчитано, у него value "Не посчитано".
Если произошла ошибка при вычислении, то value "Error, when calculating".
![6](https://github.com/DoUrA2Sp5Am4P/test-repository/assets/113227954/249c71b5-bc27-4b9c-886a-6ec9eaaa77b6)
