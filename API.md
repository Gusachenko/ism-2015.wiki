#### Создать объект
Отправить файл

~~~
echo "Hello World" > mytestfile
curl -v -X POST -T mytestfile http://localhost:9092/files
~~~


#### Получение объекта
Можно получить файл выполнив команду:

~~~
curl -v -X GET -o newfile http://localhost:9092/files/<object_id>
cat newfile
~~~