# Collapsible Widget

[![Build and Deploy](https://github.com/lokilaufer/ahj-anim/actions/workflows/deploy.yml/badge.svg)](https://github.com/lokilaufer/ahj-anim/actions/workflows/deploy.yml)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://lokilaufer.github.io/ahj-anim)

Виджет "collapsible"-контейнеров на чистом JavaScript, который может разворачиваться и сворачиваться.

## Демо

Посмотреть работающий виджет можно на [GitHub Pages](https://lokilaufer.github.io/ahj-anim)

## Особенности

- ✨ Чистый JavaScript (без jQuery)
- 🎨 Плавные анимации открытия/закрытия
- 📱 Адаптивный дизайн
- 🔧 Легко настраивается через CSS
- 📦 Сборка через Webpack
- 🚀 Автоматический деплой на GitHub Pages через GitHub Actions

## Использование

### HTML структура
```html
<div class="collapsible">
    <button class="collapsible__trigger">
        <span class="collapsible__title">Заголовок</span>
        <img src="./images/arrow.svg" alt="arrow" class="collapsible__arrow">
    </button>
    <div class="collapsible__content">
        <div class="collapsible__content-inner">
            Ваш контент здесь
        </div>
    </div>
</div>