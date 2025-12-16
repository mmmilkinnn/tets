# ЛР 3. HA Postgres Cluster

## Часть 1. Поднимаем Postgres

Создалb файлы конфигурации:

1. [Dockerfile](./Dockerfile)
2. [docker-compose.yml](./docker-compose.yml)
3. [postgres0.yml](./postgres0.yml)
4. [postgres1.yml](./postgres1.yml)


Задеплоил командой:

```bash
docker-compose up -d
```
<img width="1280" height="808" alt="image" src="https://github.com/user-attachments/assets/18019648-2565-4f77-bcaa-500bf5c073bd" />

Проверил логи, pg-slave - мастер нода:
```bash
docker logs pg-master
docker logs pg-slave
docker logs zoo
```
<img  alt="image" src="https://github.com/user-attachments/assets/b4eacbfa-f312-4ce3-bad4-f43f4fc835ec" />

<img alt="image" src="https://github.com/user-attachments/assets/855a98bb-3fe6-457d-ad41-fda71a3b3b0e" />




## Часть 2. Проверяем репликацию

Подключение к postgres0:
```bash
psql -h 127.0.0.1 -p 5433 -U postgres -d postgres
```

![Добавление записей в слейв ноду не рабоатет тк нужна мастер](<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/f55f8c02-eb03-4fb2-98c6-8672a2c2d101" />
)

Подключение к postgres1:
```bash
psql -h 127.0.0.1 -p 5434 -U postgres -d postgres
```

Ту у нас нет скринов с созданием на 5434 

Создал таблицу и добавил в неё несколько записей на мастер ноде:

Просмотрел содержимое таблицы и попробовал её изменить на слейв ноде:

![Попытка удаления записи из слейв ноды](Images/ins-slav.png)

## Часть 3. Делаем высокую доступность

Добавил конфигурацию HAProxy: [haproxy.cfg](./haproxy.cfg)
<img width="1279" height="809" alt="image" src="https://github.com/user-attachments/assets/46289056-3d3c-4294-a67c-2f865802fa2b" />
<img width="1280" height="802" alt="image" src="https://github.com/user-attachments/assets/a9a80507-82f5-4337-8866-08f851a54612" />
<img width="1280" height="801" alt="image" src="https://github.com/user-attachments/assets/288a0647-4536-48f7-b851-221b41e387cc" />


Обновил файл [docker-compose.yml](./docker-compose.yml) и перезапустил проект, pg-slave снова стала мастер нодой:

pg-master:
<img width="1280" height="792" alt="image" src="https://github.com/user-attachments/assets/16bde63d-9e34-4abb-b7bb-110e0f2a375b" />

pg-slave:
<img width="1280" height="709" alt="image" src="https://github.com/user-attachments/assets/cd57a730-473f-42eb-83c3-148f4679dee1" />

zoo:
<img width="1259" height="247" alt="image" src="https://github.com/user-attachments/assets/e464e5c2-c804-4988-8284-377627d0eb51" />

haproxy:


Подключился к бд через HAProxy, произошел редирект на pg-slave:

<img width="1280" height="805" alt="image" src="https://github.com/user-attachments/assets/42ca9e8c-883f-4f2b-97ff-165c3d96550d" />

## Задание

### Описание задания

Любым способом выключаем доступ до ноды, которая сейчас является мастером (например, через docker stop). Некоторое время ждем, после этого анализируем логи и так же пытаемся считать/записать что-то в БД через entrypoint подключение. Затем необходимо расписать, получилось или нет, а так же объяснить, что в итоге произошло после принудительного выключения мастера (со скриншотами)

### Выполнение задания

Отключил мастер ноду pg-slave:

```bash
docker stop pg-slave
```
<img width="1280" height="824" alt="image" src="https://github.com/user-attachments/assets/6d590ea6-b139-4f8e-bd1b-539f97164709" />


pg-master:


haproxy:


Подключение через HAProxy:


<img width="1280" height="804" alt="image" src="https://github.com/user-attachments/assets/62ec01b5-7994-4def-b556-7e017ef1b334" />

При отключениии мастер ноды HAProxy сделал новым мастером слейв ноду, то есть отключил read-only режим для неё.

## Ответы на вопросы

1. *Порты 8008 и 5432 вынесены в разные директивы, expose и ports. По сути, если записать 8008 в ports, то он тоже станет exposed. В чем разница?*

> EXPOSE порты не публикуются на хосте, они будут доступны только связанным службам Docker-Compose, а порты прописанные в `ports` будут открыты на хост-машине.

2. *При обычном перезапуске композ-проекта, будет ли сбилден заново образ? А если предварительно отредактировать файлы postgresX.yml? А если содержимое самого Dockerfile? Почему?*

> Eсли изменить содержимое Dockerfile образ не будет сбилден заново, для пересборки образа нужно использовать флаг `--build`. При обычном перезапуске проекта пересборки образа не будет, потому что Docker-Compose использует существующий образ, если он есть. При изменении конфигов postgresX.yml пересборки образа не будет, потому что они монтированы как тома, то есть эти файлы копируются в ранее созданный образ.
