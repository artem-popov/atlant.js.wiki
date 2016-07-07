Atlant.js

#Инициализация

Для того чтобы начать работать с Атлантом, надо создать его инстанс:


    const atlant = new Atlant();

Первое что надо сделать - задать хорошие настройки.

    atlant.use(new this.atlant.renders.react(React))
        .setConsoleProfile({ error: true, action: false, render: false, server: false })
        .await(true)
        .set( 'mainView' );

Настройки, как и все в атланте, кроме команд и событий, "навешиваются" на атлант через chaining.

Далее, задать Роуты, на которые нужно добавить реакцию:
     atlant.when('/', () => atlant.stream().draw(() => <div>Root</div>).end())
           .when('/', () => atlant.stream().draw(() => <div>Root2</div>).end())
           .when('/about', () => atlant.stream().draw(() => <div>About</div>).end())
           .otherwise(() => atlant.stream().draw(() => <div></div>).end())

Здесь задано два одинаковых роута! Но сработает только первый. Все when'ы взаимоисключаемые. Срабатывает только один из них. В случае, если ни один из них не сработал - срабатывает .otherwise().

Есть несколько видов when'ов:
when - срабатывает при каждой смене роута, когда URL соответствует строке, переданой первым параметром, однако только 1 из всех when'ов может сработать.
match - срабатывает при каждой смене роута, когда URL соответствует строен, переданной первым параметром, здесь каждый из match'ей может сработать, хоть все их них.
matchOnce - срабатывает только раз (т.е. при последующих сменах роутов он не отрабатывает)



В Атланте есть следующие сущности:

###Настройки
###Команды
###Утилиты
###Роуты
###Потоки
###События


#Настройки

###setConsoleProfile  
Данная настройка позволяет отрегулировать, какие типы отладочных сообщений Атлант должен выводить. 

    atlant.setConsoleProfile({ error: true, action: true, render: true, server: true })

###await
Данная настройка в случае true запрещает прерывать XHR при смене роута. 
По умолчанию: false.

    atlant.await(true)

###use
Позволяет задать рендер, которым Атлант будет пользоваться. Выбор невелик, используйте всегда

    import React from 'React/addons';
    atlant.use( new this.atlant.renders.react(React));

###set
Указывает Атланту наименование view, которое будет использоваться по умолчанию. Т.е. вместо:

    atlant.stream().draw(() => <div></div>, 'mainView').end()

можно написать:

    atlant.set('mainView').stream().draw(() => <div></div>).end();


###setContext
Нужно задавать контекст для Атланта, чтобы он мог использовать нужные объекты для history и location.

Передавайте на сервере в .setContext() req и res - объекты "запроса" и "ответа", полученные от middleware функции express:

          atlant.setContext({req, res})

#Команды:

###attach
###destroy
###publish
###stringify

#Утилиты
###utils

#События:

###onRenderEnd
