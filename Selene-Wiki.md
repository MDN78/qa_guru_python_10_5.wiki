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

<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(230, 237, 243); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(13, 17, 23); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong style="box-sizing: border-box; font-weight: var(--base-text-weight-semibold, 600);">Примеры отличия XPath-селекторов от CSS-селекторов:</strong></p>
CSS | XPath
-- | --
browser.element('#userName') | browser.element('//*[@id="userName"]')
browse.all('#output p') | browser.all('//*[@id="output"]//p')

<!--EndFragment-->
</body>
</html>
