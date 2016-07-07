# Ideas?

## Api

### Декларации:
- `.set`
- `.singleton`
- `.bind`
- `.factory`

### Вызовы:
- `.make`
- `.call`

#### Тупо установка значения 

> Типы аргументов: (string, any)

Возвращается установленное значение.

```js
app.set('some', 23);

// ...

app.make('some'); // 23
app.make('some'); // 23
```

#### Установка функции (класса)

> Типы аргументов: (any, function) или (function)

При резолве (make) возвращается объект от этой функции. Всегда один и тот же.

```js
app.singleton('some', Class);

// ...

app.make('some', Class); // Object#1
app.make('some', Class); // Object#1
```

```js
app.singleton(Class); 
// тоже самое что и
app.singleton(Class, Class); 
// Получение: app.make(Class)
```

#### Фектори с инстанциированием

> Типы аргументов: (any, function) или (function)

При резолве (make) возвращается объект от этой функции. Всегда новый.

```js
app.bind('some', Class);

//...

app.make('some', Class); // Object#1
app.make('some', Class); // Object#2
```

```js
app.bind(Class);
// тоже самое что и
app.bind(Class, Class);
// Получение: app.make(Class)
```
#### Фектори

> Типы аргументов: (any, function)

При каждом резолве (make) вызывается функция с аргументом `app` (ссылка на контейнер).

```js
app.factory('some', (app) => new Map);

// ...

app.make('some'); // Map#1
app.make('some'); // Map#2
```

#### Вызов функций (методов)

> Типы аргументов: (string|function|object, string)

При каждом резолве вызывается метод (аргумент 2) с указанным контекстом (аргумент 1)

```js
app.call(object, 'method');

// ...

app.make('some'); // method result
app.make('some'); // method result
```

## Резолв

#### Резолв через `.make('some')`

Аргумент - строка

- Если в контейнере есть 'some' - зарезолвить
- Если нет - ошибка

#### Резолв через `.make(User)`

Аргумент - функция (класс)

- Если есть - зарезолвить
- Если нет - вызвать `.bind(User, User).make(User)`

#### Резолв через `.call(object, 'method')`

Аргумент - объект (любой, кроме функции) и строка

- Вызвать метод с контекстом `object`

#### Резолв через `.call('some', 'method')`

Аргумент - строка и строка

- Вызвать `method` у элемента контейнера `some`, т.е. аналогично: `app.call(app.make('some'), 'method')`

#### Резолв через `.call(User, 'method')`

Аргумент - функция + строка

- Вызвать `method` у элемента контейнера `User`, т.е. аналогично: `app.call(app.make(User), 'method')`

## Декларации инжекта для резолва

```js
class Any {
    @Inject(User)
    some(user) { ... }
}

// Вызов метода 'some' с прокидыванием User объекта

app.bind(User); // Говорим, что каждый раз новый объект юзера
app.call(new Any, 'some');
```

```js
@Inject(User)
class Any {
    constructor(user) { ... }

    @Inject(Message)
    some(Message) {}
}

// Создание объекта Any с прокидыванием в конструктор User и вызов метода some 
// с прокидыванием объекта Message

app.bind(Message); // Говорим, что каждый раз новый объект сообщеньки
app.singleton(User); // Говорим, что каждый раз один и тот же объект юзера
app.call(Any, 'some');
```