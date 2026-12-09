# Rice Nord para Debian + XFCE

Rice escuro, limpo e discreto para Debian 13 com XFCE em X11. A base é a paleta Nord: fundo `#2E3440`, texto claro e acentos azulados. O foco é em um desktop agradável para uso diário, não em efeitos.

## Estado atual

- Tema GTK e XFWM: [Nordic](https://github.com/EliverLara/Nordic)
- Ícones: [Papirus Dark](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)
- Fonte da interface: Noto Sans 10
- Fonte do terminal: JetBrainsMono Nerd Font 10
- Terminal: Kitty com paleta Nord e transparência de 92%
- Shell: Zsh com badges pill Starship e eza com ícones
- Fastfetch: arte em braille rosa pastel e seções com ícones Nerd Font numa moldura azul-céu, em [fastfetch/](fastfetch/)
- Topbar: 36 px, `#2E3440` com 88% de opacidade, encostada no topo e com os cantos de baixo arredondados; relógio e seta ficam dentro do próprio painel da topbar; um painel transparente reserva espaço apenas no monitor principal
- Painel: relógio central no formato `◢◤  HH:MM - dd/mm/aaaa  ネオン`, com a hora em negrito e uma setinha à direita
- Bandeja: dropdown aberto pela setinha, com as seções **Sistema** (som, bateria, Bluetooth, rede, idioma) e **Apps** (apps abertos)
- Calendário: popup próprio em Nord no lugar do calendário padrão do relógio
- Área de trabalho: sem ícones
- Janelas: Picom com cantos de 12 px, sombras discretas, também no dropdown da bandeja, e barras de título com 88% de opacidade; o Chrome usa a barra de título do sistema para seguir essa transparência
- Launcher: Rofi com busca fuzzy, ícones e atalho `Super+Space`
- Redshift: temperatura fixa de 4200 K
- Obsidian: tema Nordic no cofre pessoal
- Wallpaper: escuro e compatível com Nord; a imagem é uma escolha local e não é versionada

## Dependências

```text
xfce4
xfce4-power-manager-plugins
xfce4-pulseaudio-plugin
papirus-icon-theme
fonts-noto-core
fonts-noto-cjk
kitty
fastfetch
zsh
picom
redshift
starship
rofi
eza
git
python3-gi
x11-utils
gir1.2-gtk-3.0
```

`starship.toml` é a configuração completa e específica deste rice Nord. O XFWM continua como gerenciador de janelas, mas o compositor nativo fica desativado: o Picom é o único compositor. Não há blur, Conky, dock, Polybar, animações ou CSS grande.

Consulte o [tutorial](TUTORIAL.md) para instalar e reproduzir a configuração.
