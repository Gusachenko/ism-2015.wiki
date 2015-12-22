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