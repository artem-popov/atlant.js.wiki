Atlant.js

#Инициализация

Для того чтобы начать работать с Атлантом, надо создать его инстанс:


    const atlant = new Atlant();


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
