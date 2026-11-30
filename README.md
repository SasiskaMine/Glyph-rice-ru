<div align="center">

<img src="assets/title.svg" width="760" alt="Glyph: тема в стиле Nothing OS для Hyprland + Quickshell">

**Тема «Глифы» (Glyph) на русском языке** — русская локализация риса для Hyprland + Quickshell.

> Оригинальный автор темы: **Nebelung-L** ([Nebelung-cloud/glyph-rice](https://github.com/Nebelung-cloud/glyph-rice)).  
> Этот репозиторий содержит **перевод интерфейса темы на русский язык** (с сохранением оригинальной лицензии GPLv3).

<br>

![Glyph desktop](screenshots/desktop.png)

</div>

<div align="center"><img src="assets/divider-dots.svg" width="720" alt=""></div>

<h2 align="center">Что изменено в русской версии</h2>

- **Полный перевод интерфейса Quickshell на русский язык**:
  - `Home` — приветствие по времени суток (`Доброе утро` / `Добрый день` / `Добрый вечер` / `Доброй ночи`), виджеты (`цпу`, `озу`, `гпу`, `диск`, `батарея`, `плеер`, `календарь`), а также исправлен вертикальный отступ строки статуса под именем.
  - `Lock` — экран блокировки (`введите пароль`, `проверка…`, `неверный пароль`, русская локаль даты).
  - `Prefs` — все разделы настроек (`ДОМ`, `ПАНЕЛЬ`, `БАР`, `ВИД`, `СТИЛЬ`, `ОКНА`, `ЭКРАН`, `АУДИО`, `ПИТАНИЕ`, `ВВОД`, `ПРОСТОЙ`, `ОБОЛОЧКА`).
  - `Launcher`, `Quick`, `Deck`, `Bar`, `Clip`, `Charms`, `Cal`, `Power`, `Shot`, `Editor`, `Walls`, `Vpn`, `Buds`, `Glyph`, `Weather` — все подписи, подсказки клавиш, режимы питания, погода и уведомления.
- **Шрифт и типографика**:
  - UI и моноширинные метки переведены на **`JetBrainsMono Nerd Font`** (с `Font.Medium` для меток) для чёткого отображения кириллицы.
  - Локаль дат и месяцев переключена на `ru_RU`.

<div align="center"><img src="assets/divider-glyph.svg" width="720" alt=""></div>

<h2 align="center">Что внутри</h2>

| Модуль | Описание | Клавиша |
|---|---|---|
| **Bar** | лаунчер, рабочие столы, часы, трей | |
| **Home** | часы, приветствие, бенто-виджеты, сетка точек | |
| **Glyph** | светодиодная индикация по краям экрана: громкость, яркость, уведомления, прогресс | |
| **Launcher** | программы, стиль, трей, калькулятор | `Super` |
| **Quick** | быстрые настройки, игровой режим, плеер, уведомления | `Super` `A` |
| **Deck** | нижняя выдвижная панель (часы, погода, производительность, сеть, плеер) | `Super` `Space` |
| **Prefs** | живые настройки темы, экранов, звука, ввода и простоя | `Super` `I` |
| **Shot** | скриншоты, встроенный редактор, запись экрана | `Print` |
| **Clip** | история буфера обмена | `Super` `V` |
| **Charms** | каомодзи, эмодзи, символы | `Super` `.` |
| **Walls** | выбор обоев с эффектом точек | `Super` `Shift` `W` |
| **VPN** | панель Clash Verge | `Super` `P` |
| **Cal** | календарь и фокус-таймер | клик по часам |
| **Power** | меню питания | `Super` `Esc` |
| **Lock** | экран блокировки | `Super` `L` |

<div align="center"><img src="assets/divider-matrix.svg" width="720" alt=""></div>

<h2 align="center">Установка</h2>

```sh
git clone https://github.com/SasiskaMine/Glyph-rice-ru.git ~/.local/share/glyph
~/.local/share/glyph/install.sh                  # Arch: пакеты, сервисы, симлинки, SDDM
~/.local/share/glyph/install.sh --links          # любой дистрибутив: только симлинки
```

## Благодарности и лицензия

- Оригинальный проект и автор: **[Nebelung-L — glyph-rice](https://github.com/Nebelung-cloud/glyph-rice)**.
- Лицензия: **GNU General Public License v3.0** (см. [LICENSE](LICENSE)).
