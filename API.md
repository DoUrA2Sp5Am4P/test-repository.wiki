# Создание выражения
```
curl -i -X POST http://localhost:8080/expressions?expression=<выражение>
```
![png](https://github.com/DoUrA2Sp5Am4P/test-repository-png/blob/main/1.png?raw=true)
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
![png](https://github.com/DoUrA2Sp5Am4P/test-repository-png/blob/main/2.png?raw=true)