## Устанавливаем соединение

~~~
curl http://localhost:9092/
~~~

Ответ "Good morning sir"

## Создать объект

~~~
echo "Hello World" > mytestfile
curl -v -X POST -T mytestfile http://localhost:9092/files
~~~

## Получение объекта

~~~
curl -v -X GET -o newfile http://localhost:9092/files/<object_id>
cat newfile
~~~

# Проверка
 * Настроить минимум 1 машину для развёртки сервера
 * Выполнить шаги по запуску