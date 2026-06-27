# Starship Mono

A minimal, monochrome powerline-style theme for [Starship](https://starship.rs/) — the cross-shell prompt. Smooth light-to-dark gradient segments for OS, directory, git status, language versions, and more.

![preview](assets/preview.png)

## Features

- Monochrome gradient palette (light gray → near-black)
- Powerline-style segments with smooth arrow separators
- OS icon, username, current directory
- Git branch and status
- Language version indicators (C, Rust, Go, Node.js, PHP, Java, Kotlin, Haskell, Python)
- Conda environment indicator
- Command execution time and duration

## Installation

1. Install [Starship](https://starship.rs/guide/#%F0%9F%9A%80-installation) if you haven't already:

   ```bash
   curl -sS https://starship.rs/install.sh | sh
   ```

2. Download `starship.toml` from this repository and place it in your Starship config directory:

   ```bash
   mkdir -p ~/.config
   curl -o ~/.config/starship.toml https://raw.githubusercontent.com/<your-username>/starship-mono/main/starship.toml
   ```

3. Make sure Starship is initialized in your shell config (`~/.zshrc`, `~/.bashrc`, etc.):

   ```bash
   # Bash
   eval "$(starship init bash)"

   # Zsh
   eval "$(starship init zsh)"

   # Fish
   starship init fish | source
   ```

4. Restart your shell or run `exec $SHELL` to apply the theme.

## Requirements

- A font with [Nerd Font](https://www.nerdfonts.com/) glyphs (for icons to render correctly)

## License

This project is licensed under the [MIT License](LICENSE).

---

# Starship Mono (Русский)

Минималистичная монохромная powerline-тема для [Starship](https://starship.rs/) — кроссшелловского промпта. Плавный градиент сегментов от светлого к тёмному: ОС, директория, статус git, версии языков и другое.

![предпросмотр](assets/preview.png)

## Возможности

- Монохромная градиентная палитра (светло-серый → почти чёрный)
- Сегменты в стиле powerline с плавными разделителями-стрелками
- Иконка ОС, имя пользователя, текущая директория
- Ветка и статус git
- Индикаторы версий языков (C, Rust, Go, Node.js, PHP, Java, Kotlin, Haskell, Python)
- Индикатор окружения Conda
- Время выполнения и длительность команд

## Установка

1. Установите [Starship](https://starship.rs/guide/#%F0%9F%9A%80-installation), если ещё не установлен:

   ```bash
   curl -sS https://starship.rs/install.sh | sh
   ```

2. Скачайте `starship.toml` из этого репозитория и поместите его в конфигурационную директорию Starship:

   ```bash
   mkdir -p ~/.config
   curl -o ~/.config/starship.toml https://raw.githubusercontent.com/<your-username>/starship-mono/main/starship.toml
   ```

3. Убедитесь, что Starship инициализирован в конфиге вашей оболочки (`~/.zshrc`, `~/.bashrc` и т.д.):

   ```bash
   # Bash
   eval "$(starship init bash)"

   # Zsh
   eval "$(starship init zsh)"

   # Fish
   starship init fish | source
   ```

4. Перезапустите оболочку или выполните `exec $SHELL`, чтобы применить тему.

## Требования

- Шрифт с глифами [Nerd Font](https://www.nerdfonts.com/) (для корректного отображения иконок)

## Лицензия

Этот проект распространяется под лицензией [MIT](LICENSE).
