# Корутины

База — structured concurrency: корутина живёт в скоупе с владельцем и
отменяется вместе с ним; `GlobalScope` запрещён.

## Скоупы

- ViewModel — `viewModelScope`; View — `lifecycleScope`; сбор Flow в UI —
  `repeatOnLifecycle`.
- Скоуп привязан к владельцу: экран ушёл — работа отменилась.
- Работа на минуты и дольше, переживающая смерть процесса — WorkManager, не
  корутины.

## Dispatchers

- Не хардкодь: Dispatchers внедряй через конструктор (Default/IO) —
  тестируемость.
- suspend-функция main-safe: блокирующий вызов оборачивай
  `withContext(Dispatchers.IO)` внутри функции; вызывающий не думает о
  потоках.
- Блокировать поток в suspend-коде (`Thread.sleep`, блокирующий IO без
  withContext) запрещено; `runBlocking` — только main и тесты.

## Запуск и ожидание

- `launch` — fire-and-forget событие; `async/await` — когда нужен результат;
  ошибки async лови вокруг `await`.
- Параллельная работа — `coroutineScope { val a = async; val b = async }`
  внутри suspend-функции; структурно, не через GlobalScope.
- Независимые дочерние сбои — `supervisorScope`; иначе один child отменяет
  остальных.
- Внешние вызовы — `withTimeout`.

## Отмена

- Отмена кооперативная: в длинных циклах — `ensureActive()`/`yield`.
- Ресурсы освобождай в `finally`; suspend-очистка при отмене —
  `withContext(NonCancellable)`.
- `CancellationException` перехватил — перебрось.

## Flow

- Холодный Flow для потоков данных; `flowOn` — контекст выше по течению;
  `catch` — обработка выше по течению.
- Состояние UI — `StateFlow` с `stateIn(SharingStarted.WhileSubscribed(5000))`;
  единоразовые события — `SharedFlow`/Channel.
- Сбор в Compose — `collectAsStateWithLifecycle()`.

## Синхронизация и гонки

- В suspend-коде — `Mutex` вместо `synchronized`; не держи блокировку через
  suspend-вызов.
- Избегай race condition: mutable-состояние, к которому обращаются несколько
  корутин, — источник гонки; suspend-точка между чтением и записью даёт
  другой корутине вклиниться.
- Гонки предотвращай структурой: иммутабельные данные, одно место записи
  (StateFlow/Channel); общее состояние — под `Mutex`, счётчики — атомики;
  check-then-act не разрывай suspend-вызовами.
