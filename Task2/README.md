# Task2. Динамическое масштабирование контейнеров

## Состав решения

| Файл | Назначение |
|------|------------|
| [deployment.yaml](deployment.yaml) | Deployment тестового приложения `scaletestapp`: 1 реплика, `limits.memory: 30Mi`, `requests.memory: 10Mi`, порт 8080. |
| [service.yaml](service.yaml) | Service (NodePort) для доступа к приложению из хоста через `minikube service scaletestapp --url`. |
| [hpa.yaml](hpa.yaml) | Horizontal Pod Autoscaler (`autoscaling/v2`): масштабирование по утилизации памяти, target 80% от `requests`, min 1, max 10. |
| [locustfile.py](locustfile.py) | Сценарий нагрузочного тестирования Locust: GET `/` с интервалом 1–5 сек. |
| [screenshots.md](screenshots.md) | Скриншоты Dashboard и Locust, подтверждающие масштабирование подов под нагрузкой. |

## Конфигурация

- `requests.memory: 10Mi` задан специально: HPA считает утилизацию памяти в процентах от `requests`, поэтому без `requests` метрика `memory` была бы `<unknown>`. Целевые 80% от `10Mi` ≈ `8Mi` на под, при этом `limits.memory` = `30Mi` (по условию задания).
- HPA использует метрику `Resource`/`memory`, `averageUtilization: 80`, `minReplicas: 1`, `maxReplicas: 10`.
- Автоматическое уменьшение числа реплик работает со стандартным `scaleDown.stabilizationWindowSeconds: 300` (5 минут), поэтому после снятия нагрузки поды удаляются не мгновенно.

## Воспроизведение

```bash
minikube start --driver=docker
minikube addons enable metrics-server

kubectl apply -f Task2/deployment.yaml
kubectl apply -f Task2/service.yaml
kubectl apply -f Task2/hpa.yaml

# URL приложения (напр. http://192.168.49.2:30443)
minikube service scaletestapp --url

# Нагрузка: 500 пользователей, 100/сек ramp-up
cd Task2
locust -f locustfile.py --host "$(minikube service scaletestapp --url)"

# Наблюдение за HPA и подами
watch -n 2 kubectl get hpa scaletestapp
```

## Результаты нагрузки

Нагрузочный тест Locust: **500 пользователей**, ramp-up **100/сек**.
Итог: **52 214 запросов**, **~162 RPS**, **0% ошибок**.

Изменение количества реплик по скриншотам ([screenshots.md](screenshots.md)):

| Скриншот | Метрика памяти | Реплик | Комментарий |
|----------|----------------|--------|-------------|
| [img.png](img.png) | 25% / 80% | 1 | До нагрузки |
| [img_1.png](img_1.png) | 213% / 80% | 3 | HPA добавил 2 пода |
| [img_2.png](img_2.png) | 87% / 80% | 3 | Нагрузка на исходном поде, новые поды простаивают |
| [img_3.png](img_3.png) | 74% / 80% | 4 | HPA добавил ещё один под |

HPA увеличил количество реплик с 1 до 4 вслед за ростом утилизации памяти выше целевых 80%.

## Особенность распределения нагрузки

На скриншотах видно, что трафик остаётся на исходном поде `whvzs` (CPU ~41m, память ~24Mi), а новые поды почти простаивают (~1m CPU, ~2Mi). Это штатное поведение:

- Kubernetes Service балансирует **TCP-соединения**, а не отдельные HTTP-запросы;
- Locust использует keep-alive, и все пользователи установили соединения с единственным подом ещё до масштабирования;
- старые соединения закреплены за исходным подом через conntrack/kube-proxy, новые поды получают только новые соединения.

Все поды присутствуют в EndpointSlice, `sessionAffinity: None`. Для равномерного распределения нужны новые TCP-соединения (например, `curl --no-keepalive` на каждый запрос или запуск новых пользователей Locust после scale-up). HPA при этом корректно считает среднюю утилизацию памяти по всем подам.

## Примечание

После остановки нагрузки снижение количества реплик происходит не сразу: HPA использует `scaleDown.stabilizationWindowSeconds: 300` (5 минут) и формулу `ceil(currentReplicas * currentUtilization / target)`, поэтому при 4 репликах для шага вниз метрика должна опуститься ниже ~60%. Доказательством выполнения задания служат скриншоты масштабирования из [screenshots.md](screenshots.md).
