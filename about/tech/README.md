# Технические сведения

Раздел для тех, кому интересно, как устроена игра внутри.

## Технологии

| Задача | Решение |
| --- | --- |
| Язык | Kotlin |
| Интерфейс | Jetpack Compose |
| Архитектура | MVVM |
| Навигация | Navigation Compose |
| Датчики | SensorManager |
| Хранение прогресса | DataStore |
| Звук | SoundPool |

## Целевые характеристики

- отклик на нажатие — не более 100 мс;
- реакция на сенсорное событие — не более 200 мс;
- частота опроса датчиков — не менее 50 Гц;
- отрисовка — до 60 кадров в секунду;
- слушатели датчиков <u>отключаются</u> при сворачивании приложения.

## Пример: подписка на датчик

Так на Android подписываются на акселерометр и отписываются от него:

```kotlin
val sensorManager = getSystemService(Context.SENSOR_SERVICE) as SensorManager
val accelerometer = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER)

// onResume
sensorManager.registerListener(listener, accelerometer, SensorManager.SENSOR_DELAY_GAME)

// onPause — обязательно, иначе датчик продолжит расходовать батарею
sensorManager.unregisterListener(listener)
```

Если `getDefaultSensor` вернул `null`, датчика на устройстве нет, и включается [решение без датчика](/guide/sensors/fallback/).

## Полезные ссылки

Официальная документация по датчикам Android:

[![Документация Android Developers: обзор датчиков](android-sensors-link.png)](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview)

*Нажмите на картинку — страница откроется в браузере.*

---

[← О проекте](/about/) · [На главную](/)
