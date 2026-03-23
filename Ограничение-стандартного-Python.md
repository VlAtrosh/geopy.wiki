Стандартный Python не предоставляет встроенных инструментов для работы с географическими данными. При решении задач геокодирования разработчики сталкиваются с проблемами:

- Ручная работа с HTTP API — необходимо писать код для каждого провайдера (Nominatim, Google, Yandex)

- Отсутствие контроля частоты запросов — легко превысить лимиты и получить блокировку

- Сложные формулы расчета расстояний — требуется учитывать кривизну Земли (формула гаверсинусов)

- Нет механизмов кэширования — повторные запуски делают одинаковые запросы

- Разнообразие форматов ответов — каждый API возвращает данные в своей структуре

Пример проблемы:
```
import requests
import time
import math

# Ручное геокодирование через Nominatim API
def manual_geocode(address):
    time.sleep(1)  # ручная задержка
    response = requests.get(
        'https://nominatim.openstreetmap.org/search',
        params={'q': address, 'format': 'json'}
    )
    data = response.json()
    if data:
        return float(data[0]['lat']), float(data[0]['lon'])
    return None, None

# Ручной расчет расстояния (формула гаверсинусов)
def manual_distance(lat1, lon1, lat2, lon2):
    R = 6371  # радиус Земли в км
    dlat = math.radians(lat2 - lat1)
    dlon = math.radians(lon2 - lon1)
    a = math.sin(dlat/2)**2 + math.cos(math.radians(lat1)) * \
        math.cos(math.radians(lat2)) * math.sin(dlon/2)**2
    return 2 * R * math.asin(math.sqrt(a))
```

Этот подход приводит к дублированию кода, сложности поддержки и потенциальным ошибкам