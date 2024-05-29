Описываем в одном месте внутри селектора :root в таком виде:
```css
:root {
  --color-primary-1: #fff;
  --color-primary-2: #fff;
  --color-secondary-1: #fff;
  --color-secondary-2: #fff;
}
```
Далее файл в переменную импортируешь в файл стилей через
```css
@import '../path/to/global/style.css'
```
Используем так:
```css
.class {
  background: var(--color-primary-1);
}
```
Крутость этих переменных в том, что ты можешь их перезаписывать и засчёт этого можно например менять темы. Все цвета, фильтры и тд держим тут

