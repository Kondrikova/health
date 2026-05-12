#### Образ приложения в docker
Образ лежит по ссылке - https://hub.docker.com/repository/docker/kseniasharapova/health-app/general

#### Запуск
Запуск minikube: `minikube start` \
Создание сущностей deployments, service, ingress: `kubectl apply -f .` \

#### Проверка работы приложения
`curl http://arch.homework/` возвращает `Application is running!` \
`curl http://arch.homework/health` возвращает `{"status": "OK"}` \
`curl http://arch.homework/otusapp/ksharapova/` возвращает `Application is running!` \
`curl http://arch.homework/otusapp/ksharapova/health` возвращает `{"status": "OK"}`

#### Описание сущностей:
- deployments - `dp.yaml`
- service - `service.yaml`
- ingress:
    - `ingress.yaml` - основной
    - `ingress-otus.yaml` - для перенаправления с `/otusapp/{student name}/*`
P.S.: Не удалось сделать все в одном ingress файле, так как ожидаемое поведение не совпадало с фактическим:
    - `curl http://arch.homework/` возвращал `Application is running!`
    - `curl http://arch.homework/health` возвращал `Application is running!`, а ожидалось `{"status": "OK"}`
    - `curl http://arch.homework/otusapp/ksharapova/` возвращал `Application is running!`
    - `curl http://arch.homework/otusapp/ksharapova/health` возвращал `{"status": "OK"}`

#### Очистка после проверок
Удаление всех ресурсов и кластера minikube:`minikube delete` \