### Установка зависимостей

~~~
sudo apt-get install python-pip python-dev

wget -qO- https://get.docker.com/ | sh
sudo usermod -aG docker %user%

$ pip install -r requirements.txt
~~~

### Конфигурирование


Используйте containers.yml

На удалённой машине нужно установить docker и дать права пользователю
[Установить Docker Linux](http://docs.docker.com/linux/step_one/).

Также нужно добавить пользователю ключ
либо свой и в настройках указать путь, либо key/open_key.pub
~~~
wget -qO- https://get.docker.com/ | sh
sudo usermod -aG docker %user%
~~~
***
Далее процесс настройки
~~~
server:
          name: glusterfs-server # имя контейнера
          image: "farmatholin/glusterfs-server:latest" # докер образ
          credentials:
            - user: user # имя пользователя
              key: "key/open_key" # путь к ключу 
              ip: "192.168.94.134" # ip машины
~~~

***

Запуск
~~~
$ ./pgluster.py
pgluster> up

#check
curl http://localhost:9092/
"Good morning sir"
~~~