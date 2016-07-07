# Ideas?

## Api

### Тупо установка значения 

Возвращается установленное значение.

app.set('some', 23);
> app.make('some'); // 23
> app.make('some'); // 23

### Установка функции

При резолве (make) возвращается объект от этой функции. Всегда один и тот же.

app.singleton('some', Class);
> app.make('some', Class); // Object#1
> app.make('some', Class); // Object#1

### Фектори с инстанциированием

При резолве (make) возвращается объект от этой функции. Всегда новый.

app.bind('some', Class);
> app.make('some', Class); // Object#1
> app.make('some', Class); // Object#2

### Фектори

При каждом резолве (make) вызывается функция с аргументом `app` (ссылка на контейнер).

app.factory('some', (app) => new Map);
> app.make('some'); // Map#1
> app.make('some'); // Map#2

### Вызов функций (методов)

При каждом резолве вызывается метод (аргумент 2) с указанным контекстом (аргумент 1)

app.call(object, 'method');
> app.make('some'); // method result
> app.make('some'); // method result


Декларации:
- `.set`
- `.singleton`
- `.bind`
- `.factory`

Вызовы:
- `.make`
- `.call`

Резолв через `.make('some')`:
- Если в контейнере есть 'some' - зарезолвить
- Если нет - ошибка

Резолв через `.make(User)`
- Если есть - зарезолвить
- Если нет - вызвать `.bind(User, User).make(User)`

Резолв через `.call(object, 'method')`
- Вызвать метод с контекстом `object`

Резолв через `.call('some', 'method')`
- Вызвать `method` у элемента контейнера `some`, т.е. аналогично: `app.call(app.make('some'), 'method')`

Резолв через `.call(User, 'method')`
- Вызвать `method` у элемента контейнера `User`, т.е. аналогично: `app.call(app.make(User), 'method')`

## Декларации инжекта

```js
class Any {
    @Inject(User)
    some(user) { ... }
}

/// Вызов метода 'some' с прокидыванием User объекта
app.call(new Any, 'some');
```

```js
@Inject(User)
class Any {
    constructor(user) { ... }

    @Inject(Message)
    some(Message) {}
}

/// Создание объекта Any с прокидыванием в конструктор User и вызов метода some с прокидыванием объекта Message
app.call(app.make(Any), 'some');
// или
app.call(Any, 'some');
```