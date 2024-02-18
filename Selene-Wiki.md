# Selene

## Установка Selene

```
pip install selene --pre
```

## Пример использования

```
from selene import browser, have

browser.open('https://demoqa.com/automation-practice-form')
browser.should(have.title('DEMOQA')) # проверка, что вкладка содержит текст «DEMOQA»

# Элемент по селектору «main-header» должен содержать текст «Box»
browser.element('[class="main-header"]').should(have.text('Box'))
```

Важно отметить, что Selene работает с CSS-селекторами и XPath

## CSS-селекторы

Важно: краткая запись класса начинается с символа ., а ID с #

SS-селекторы позволяют обращаться к различным элементам страницы и выполнять с ними различные действия. В примере выше CSS-селектор `main-header` указан после слова `element: browser.element('[class="main-header"]')`. В данном случае мы обращаемся к элементу по атрибуту и его значению, где class — атрибут, а `main-header` — значение.

Можно не указывать значение. Но тогда найдутся все элементы с указанным атрибутом. К примеру, `browser.element('[class]')`.

Можно указать элемент ещё более точно и обратиться не просто к атрибуту и значению, но и к его тегу, К примеру, `browser.element('[div[class="main-header"]')`. Но важно помнить, чтобы селекторы были стабильными и не стоит использовать очень длинные и точные описания. Достаточно указать уникальные атрибуты.

В наилучшем варианте стоит договориться с разработчиками, чтобы они сами указывали в коде проекта уникальные атрибуты для тестирования, которые никогда не будут меняться и использоваться только для целей тестирования.

Если значение атрибута состоит из нескольких слов, то мы можем обратиться только по основному. Для этого понадобится символ тильды (~). К примеру, в коде мы имеем селектор `cursive main-header bold`. Обратиться к нему можно `browser.element('[class~=main-header]')`. Можно ещё сократить и написать `browser.element('.main-header')`.

Ещё можно обращаться следующим образом: `browser.element('[id=userName]')`. Если сократить, то выйдет вот так: `browser.element('#userName')`.

## Что делать с дублирующими ID

Бывает такое, что разные элементы имеют в коде одинаковые ID. Поэтому если обращаться к этому элементу, то система всегда будет брать самый первый, который найдёт. Для решения этой проблемы есть несколько способов:

- Указать номер элемента
`browser.all('#currentAddress')[1]` или `browser.all("#currentAddress").first` . Если нужен второй элемент `browser.all("#currentAddress").second`
- Найти элемент в два подхода
`browser.element('#output #currentAddress')` или `browser.element('#output').element('#currentAddress')`

## XPath-селекторы

Если необходимо обратиться к элементу по атрибуту `for="gender-radio-1"`, то запись будет выглядеть так:

```
browser.element('[for="gender-radio-1"]')
```
Все атрибуты записываются в квадратных скобках.

## Base URL

Чтобы не писать полностью путь к странице можно ее основную часть вынести в base_url:

```
from selene import browser

browser.config.base_url = 'https://demoqa.com' # базовый URL. Данные конфигурации нужно выносить в отдельный файл conftest.py в виде фикстуры

browser.open('/automation-practice-form') # откроется https://demoqa.com/automation-practice-form
```

Выносить в base_url нужно только те части, которые не будут меняться. Выносить урл в base_url нужно когда у вас много тестов на один и тот же сайт, и чтобы не дублировать код.

## Работа с разными браузерами

По умолчанию Selene использует браузер Chrome. Если нужно использовать другой браузер, то нужно указать его в конфигурации:

Пример для Firefox:

```
from selene import browser

browser.config.driver_name = 'firefox' 

или 

from selene import browser
from selenium import webdriver

browser.config.driver = webdriver.Firefox()  # или если нужно добавлять специальныи опции то используют `FirefoxOptions()`
```

Пример для Edge:

```
from selene import browser

`browser.config.driver_name = 'edge'`

или

browser.config.driver = webdriver.Edge() # или если нужно добавлять специальныи опции то используют `EdgeOptions()`
```

## Поиск одного элемента

```
from selene import browser

browser.element('.main-header')
```

Команда browser.element('селектор') находит только один элемент. Если элементов несколько, то будет найден только первый.

Если нужно обратиться к определенному элементу, что находится внутри другого, то нужно использовать следующую запись:

```
browser.element('.main-header').element('.sub-header')
```

Таким образом мы ищем элемент с классом `main-header` и внутри него ищем элемент с классом `sub-header`.

## Поиск несколько элементов

```
from selene import browser

browser.all('.main-header')
```

Команда `browser.all('селектор')` находит все элементы, которые соответствуют селектору. Возвращает список элементов. Чтобы обратиться к определенному элементу, нужно добавлять уточнение.

Пример:

```
from selene import browser

browser.all('.main-header').first.should(have.text('Box')) # обращение к первому элементу и проверяется, что он содержит текст «Box»
```


