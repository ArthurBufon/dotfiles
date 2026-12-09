# Rice Catppuccin para Debian + XFCE

Variação do [rice Nord](../nord/README.md) com a paleta [Catppuccin](https://catppuccin.com/) **Mocha** e acento **Mauve**: fundo `#1E1E2E`, texto `#CDD6F4` e destaques lilás `#CBA6F7`. A estrutura do desktop continua a mesma; só as cores e os temas mudam.

## O que muda em relação ao Nord

- Tema GTK: [Catppuccin GTK](https://github.com/Fausto-Korpsvart/Catppuccin-GTK-Theme), escuro, acento Mauve
- Ícones: Papirus Dark com pastas [Catppuccin Mocha Mauve](https://github.com/catppuccin/papirus-folders)
- Kitty: [mocha.conf](../../../kitty/.config/kitty/mocha.conf), já versionado no repositório
- Starship: mesmo layout do Nord com a paleta Mocha, em [starship.toml](starship.toml)
- Rofi: mesmo launcher com a paleta Mocha, em [rofi/config.rasi](rofi/config.rasi)
- Topbar: fundo `#1E1E2E` e CSS em [gtk-3.0/gtk.css](gtk-3.0/gtk.css)
- Fastfetch: arte em braille e moldura com ícones Nerd Font nas cores pastel rosa `#F5BDE6` e azul-céu `#89DCEB`, em [fastfetch/](fastfetch/)
- Obsidian: tema comunitário Catppuccin

Continuam iguais: fontes, painéis, Picom, atalhos, Redshift, energia da tela e as cores do `dircolors` Nord, que combinam com o Mocha.

Consulte o [tutorial](TUTORIAL.md) para aplicar.
