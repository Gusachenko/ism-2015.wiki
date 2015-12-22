
# Цель:

Реализация объектного хранилища на основе GlusterFS

# Задачи

  * Создание и автоматическое развертывает конфигурации Gluster
  * Выработка стратегии реализации объектного интерфейса доступа к BLOB
  * Реализация объектного интерфейса на клиентской либо на серверной стороне

# Системные требования
 * Linux
 * Docker
 * Pip
 * Puthon-dev
 * Vagrunt 

# Установка и запуск
## Установка
 * Выполнить sudo usermod -aG docker %user%
 * Выполнить pip install -r requirements.txt
 * В containers.yml добавить машины на которых установлен докер и пользователю прописан ключ

## Структура containers.yml
Сервер добавлять в credentials
~~~
server:
          name: glusterfs-server # имя контейнера
          image: "farmatholin/glusterfs-server:latest" # докер образ
          credentials:
            - user: user # имя пользователя
              key: "key/open_key" # путь к ключу 
              ip: "192.168.94.134" # ip машины
~~~

## Запуск

~~~
./pgluster.py
pgluster> up
~~~

Выполнится развёртка контейнеров на удалённой машине, поднятие клиента и подключение его к серверу.

# Проверка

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