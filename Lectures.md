== Multi-Agent Systems and Social Robotics ==
'''Instructor: Trayan Iliev'''<br>
'''E-mail: t_iliev@ fmi.uni-sofia.bg'''

{| class="wikitable"
|+ '''Course Program - Topics and Materials'''
|-
! No
! Topic
! Materials
|- 
|1
|Представяне на курса, въведение в областта. Видове медии. Основни термини и понятия. Хипертекст и хипермедия. Софтуерен архитектурен стил REST (REpresentational State Transfer) и HATEOAS (Hypermedia Аs Тhe Engine Оf Application State). Разработка от край до край на цялостни, разпределени хипермедийни приложения (Web 2.0 Mashups) – с богат JavaScript клиент, собствени и готови уеб услуги в стил REST и БД
|* [http://iproduct.org/wp-content/uploads/2017/02/MMT_Web_Basics.pdf Presentation 0: Basic Web Concepts, HTTP [PDF,BG]]
* Usability Recommendations by Jakub Linowski: [http://goodui.org ]
* [http://iproduct.org/wp-content/uploads/2017/02/MMT_Hypermedia_REST.pdf Presentation 1: Multimedia, Hypermedia, REST [PDF,EN]]

|-
|2
|Мултимедия и Интернет – специфика на проектирането на мултимедийни уеб приложения. Проектиране и тестване на изживяването на потребителите – User Experience (UX). Стартиране на мултимедиен уеб проект – дефиниране на целите, анализ на групите потребители и техните нужди. Дефиниране на сценарии за употреба. Подход на прототипиране. Lean UX методология за разработка на мултимедийни уеб приложения. 
|* [http://iproduct.org/wp-content/uploads/2017/02/Design_Usability_LeanUX.pdf Presentation 2: Design. Usability. User Experience (UX). LeanUX [PDF,BG]]


|-
|3
|Обектно-ориентиран JavaScript. Примитивни типове и обекти. Достъп до обектите по референция. Свойства функции и методи. Използване на this. Методи call,  apply и bind. Прототипно наследяване (prototypal inheritance), полиморфизъм и предефиниране на методи (method overriding), класове и конструктори. Класово наследяване и използване на instanceof. Шаблони при реализация на обектно-ориентирани JS приложения (JS design patterns) - Prototype, Constructor, Module, Singleton, Observer, Factory, Mixin, Decorator. Използване на Visual Studio Code.
|* [http://iproduct.org/wp-content/uploads/2017/02/JS_App_Development_2017.pdf Presentation 3: Introduction to JavaScript. Object-Oriented and Functional JavaScript. Inheritance. Design Patterns [PDF,EN]]

|-
|4
|Разработка на растерна, векторна графика и анимация – специфика, техники, технологии, файлови формати, инструментални средства, Web графика и анимация, анимация с CSS 3. Използване на <canvas> таг и JS програмни интерфейси (API) за визуализация на графика с HTML 5. Събитийно-ориентирано програмиране с JavaScript. Разработка на интерактивни мултимедийни приложения с HTML 5 и JavaScript – слушатели на събития, drag-and-drop. Разработка на видео за уеб – специфика, технологии, файлови формати, инструменти. Вграждане на видео с HTML 5 таг <video>, създаване на собствен видео плейър с HTML 5 и JS. Разработка на аудио материали за уеб – специфика, технологии, файлови формати, инструменти. Вграждане на звук в мултимедийни уеб приложения с HTML 5 таг <audio>. Създаване на уеб игри чрез комбиниране на анимация, интерактивност и звук с HTML 5 и JS.
|

|-
|5
|Новости в ЕCMAScript 2015 (ES 6, Harmony) - класове, конструктори, let и var, ламбда функции (=>), Promises. JavaScript модули и модулни системи - CommonJS и ES 6. Инструменти за изглаждане на уеб приложения (build toolchain) - npm, babel, babel-cli, system.js, lite-server,  webpack. Конфигуриране на ES6 среда за разработка със System.js и Webpack, Webpack Dev Server, Hot Module Replacement, development/production конфигурации.
|

|-
|6
|Въведение в TypeScript – функции, интерфейси, duck typing,  класове и конструктори, public/private свойства, get and set достъп до свойства, static и instance страни, функционални типове и интерфейси, ламбда изрази и използване на this, optional/ default/ rest параметри,  разширяване на интерфейси, enums. Модули в TypeScript – namespaces/ modules, използване на import, export и require. Взаимодействие с външни JS библиотеки – ambient декларации на типове и ambient модули. Резолюция на модули. Зареждане на модули със System.js. Generic параметри на типа – generic функции и класове, generic конструктори, bounded generics. Извеждане на типа (type inference) и съвместимост на типове (type compatibility). Смесване на декларации  (declaration merging). Декоратори. Конфигуриране, изграждане и разгръщане на TypeScript проект – tsconfig.json, typings, опции на компилатора. Интеграция с билд инструменти – tsc, npm, webpack. 
|


|-
|7
|Използване на библиотеките jQuery, Bootstrap, Materialize (Google Material Design спецификация) за реализиране на адаптивни към устройството мобилни и уеб (responsive web design) приложения с високо качество на потребителското изживяване (UX). 
|

|-
|8
|Single Page Applications (SPA) с ReactJS, JSX и ECMAScript 6 – MV* шаблони. Изграждане на React компоненти и примерно приложение - Comments Manager. React API. Използване на JSX в React. Показване на динамични стойности. Композиране на компоненти с използване на свойства. Компоненти запазващи вътрешно състояние (stateful components) – установяване на начално състояние, промяна на състояние на компонент. Събития в React, обработка на  DOM събития. JSX  в дълбочина – разлики с HTML, трансформация към JavaScript, изрази, if-else. Композиция на компоненти – собственост (ownership), this.props.children,  React.Children utilities, child reconciliation, stateful children и dynamic children с използване на ключове. Трансфер на свойства. Използване на миксини и ES6 класове. Чисти (stateless, pure) функции като компоненти. Интеграция с други JavaScript библиотеки. Използване на markdown -  __html, dangerouslySetInnerHTML.  Ajax заявки с използване на jQuery. Работа с форми – интерактивни свойства, контролирани и неконтролирани компоненти. React Router – пътища и компоненти, именувани компоненти, параметри напътя, връзки, вложени пътища, активни пътища, redirection, histories – browserHistory и hashHistory. 
|

|-
|9
|Single Page Applications (SPA) с Angular 2 и TypeScript - Angular Command Line Interface (CLI), свързване (binding), интерполация и вградени директиви, форми и валидация, Angular 2 услуги и инжектиране на зависимостите (Dependency injection - DI), рутиране и HTML 5 History API, асинхронни операции и реактивно програмиране (Angular 2 HTTP client и RxJS), Test Driven Development (TDD), анимации. Разработка на примерно приложение - Products Manager.
|

|-
|10
|HTTP протокол и мултимедийни типове (MIME типове). Разработка на уеб услуги (APIs) – JavaScript Object Notation (JSON) APIs на Node.js + Express  сървърна платформа. Съхраняване и извличане на данните в/от NoSQL база от данни MongoDB/ RethinkDB. Софтуерен архитектурен стил REST (REpresentational State Transfer) и HATEOAS (Hypermedia as the Engine of Application State)
|

|-
|11
|Разработка на интерактивни мултимедийни приложения с HTML 5 и JavaScript APIs – Audio, Video, Canvas, Camera & Microphone, Geolocation & Maps, Local Storage, History, File API, WebSocket. Разработка на цялостно разпределено хипермедийно приложение (Web 2.0 Mashup) от край до край – с богат JavaScript клиент, собствени и готови уеб услуги в стил REST / JSON APIs и БД.
|

|}