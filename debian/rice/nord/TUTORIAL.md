# Tutorial: Rice Nord no Debian 13 + XFCE + X11

Este guia reproduz o rice documentado aqui. Ele presume uma sessão XFCE em X11 e configura tudo no usuário atual.

## 1. Instale os pacotes

```bash
sudo apt update
sudo apt install -y \
  xfce4 \
  xfce4-power-manager-plugins \
  xfce4-pulseaudio-plugin \
  papirus-icon-theme \
  fonts-noto-core \
  fonts-noto-cjk \
  kitty \
  fastfetch \
  zsh \
  picom \
  redshift \
  starship \
  rofi \
  eza \
  git \
  python3-gi \
  x11-utils \
  gir1.2-gtk-3.0
```

## 2. Salve a configuração atual

```bash
mkdir -p ~/backup-xfce-before-nord
cp -a ~/.config/xfce4 ~/backup-xfce-before-nord/
cp -a ~/.themes ~/backup-xfce-before-nord/ 2>/dev/null || true
cp -a ~/.local/share/icons ~/backup-xfce-before-nord/icons 2>/dev/null || true
cp -a ~/.config/rofi ~/backup-xfce-before-nord/ 2>/dev/null || true
cp -a ~/.config/kitty ~/.config/picom ~/.config/autostart ~/backup-xfce-before-nord/ 2>/dev/null || true
cp -a ~/.config/starship.toml ~/.config/redshift.conf ~/.zshrc ~/backup-xfce-before-nord/ 2>/dev/null || true
```

## 3. Instale tema e ícones

```bash
mkdir -p ~/.themes
git clone --depth 1 https://github.com/EliverLara/Nordic.git /tmp/Nordic
cp -a /tmp/Nordic ~/.themes/Nordic
```

Instale também a fonte usada pelo Kitty a partir deste repositório. Ajuste o caminho caso o clone esteja em outro local:

```bash
mkdir -p ~/.local/share/fonts
cp -a ~/dotfiles/fonts/JetBrainsMonoNerd ~/.local/share/fonts/
cp -a ~/dotfiles/fonts/JetBrainsMono ~/.local/share/fonts/
fc-cache -f
```

## 4. Aplique o XFCE

Execute os comandos dentro da sessão gráfica XFCE. Eles usam `xfconf-query`, já fornecido pelo XFCE.

```bash
xfconf-query -c xsettings -p /Net/ThemeName -s Nordic
xfconf-query -c xsettings -p /Net/IconThemeName -s Papirus-Dark
xfconf-query -c xsettings -p /Gtk/FontName -s 'Noto Sans 10'
xfconf-query -c xsettings -p /Gtk/MonospaceFontName -s 'JetBrains Mono 10'

xfconf-query -c xfwm4 -p /general/theme -s Nordic
xfconf-query -c xfwm4 -p /general/title_font -s 'Noto Sans Bold 10'

xfconf-query -c xfce4-desktop -p /desktop-icons/style -s 0
```

### Restaure a topbar

A topbar salva tem 36 px no monitor principal e cantos de baixo arredondados. O painel 1 ocupa a largura toda e contém o relógio, no centro, e a setinha da direita, que abre o dropdown da bandeja. Não ponha esses itens em painéis transparentes por cima dele: o XFCE não garante qual painel fica por cima, e às vezes o fundo cobre os outros. A margem esquerda do relógio no `gtk.css` compensa a largura da setinha, para ele ficar no centro da tela. O arredondamento vem do `gtk.css` e vale para todos os painéis; por isso o fundo vem de um painel só, já que com vários os cantos apareceriam também nas emendas. Um segundo painel transparente, com 42 px, reserva espaço para a barra somente no monitor principal; os 6 px a mais deixam uma folga entre a topbar e as janelas. O estilo usa a paleta Nord, com o fundo `#2E3440` em 88% de opacidade, o mesmo valor das barras de título no Picom. A configuração salva corresponde a dois monitores de 1920 × 1080, com o principal à direita; ajuste a posição dos painéis se sua disposição for diferente.

Para restaurar o painel sem que o XFCE sobrescreva o arquivo em cache, encerre a sessão gráfica e entre em um terminal TTY. Substitua `~/dotfiles` pelo caminho do clone, se necessário:

```bash
mkdir -p ~/.config/xfce4/xfconf/xfce-perchannel-xml ~/.config/gtk-3.0
cp ~/dotfiles/xfce/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml \
  ~/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-panel.xml
cp ~/dotfiles/xfce/.config/gtk-3.0/gtk.css ~/.config/gtk-3.0/gtk.css
cp -a ~/dotfiles/xfce/.config/xfce4/panel ~/.config/xfce4/
```

Entre novamente no XFCE e remova a margem superior global, caso ela esteja configurada:

```bash
xfconf-query -c xfwm4 -p /general/margin_top -n -t int -s 0
```

Assim, as janelas podem ocupar toda a altura do segundo monitor. Ajuste a posição dos painéis nas preferências do XFCE se necessário.
O menu de diretório do painel salvo aponta para `/home/arthur`; ajuste-o nas preferências do painel para a sua pasta pessoal.

### Ative o dropdown da bandeja

A [setinha](bandeja-dropdown) no canto direito da topbar abre e fecha um dropdown em duas seções: em cima o sistema (som, bateria, Bluetooth, rede e idioma) e embaixo os apps abertos, em blocos. Clique na seta de novo para fechar.

O dropdown é um quinto painel do XFCE em modo vertical, com 4 colunas de 64 px (256 × 205 px). A área de notificação mostra primeiro os ícones clássicos (rede, idioma, Bluetooth) e depois os dos apps, e é essa ordem que separa as seções. Fechado, o painel fica na horizontal e no modo "esconder sempre", para que a faixa de 3 px que o XFCE deixa à mostra fique dentro da topbar. Como a topbar é translúcida, uma regra do Picom deixa essa faixa invisível. O script só alterna modo, posição e o ícone da seta. O `gtk.css` zera o atraso do XFCE para esconder painéis (sem isso o fechamento leva cerca de 1,4 s) e desliga a abertura ao passar o mouse pela faixa.

O [script](bandeja-dropdown) usa Python, `xfconf-query` e `xwininfo` (pacote `x11-utils`):

```bash
install -Dm755 ~/dotfiles/debian/rice/nord/bandeja-dropdown ~/.local/bin/bandeja-dropdown
install -Dm644 ~/dotfiles/debian/rice/nord/bandeja-fundo.svg ~/.local/share/bandeja-dropdown/fundo.svg
```

Os rótulos **Sistema** e **Apps** e a linha entre as seções fazem parte da [imagem de fundo](bandeja-fundo.svg) do painel, porque a área de notificação não aceita outros itens no meio dela. O `gtk.css` abre o espaço dos rótulos com a margem de cima do som, da bateria e dos apps; se mudar essas margens ou o tamanho do painel, ajuste as posições no SVG.

O Blueman precisa usar o ícone clássico para ficar na seção do sistema:

```bash
gsettings set org.blueman.general plugin-list "['!StatusNotifierItem']"
```

Reinicie o `blueman-applet` (ou a sessão) depois do comando. Um app novo que também use o ícone clássico aparece na seção do sistema.

O lançador salvo em `launcher-23` aponta para `/home/arthur/.local/bin/bandeja-dropdown` e o fundo do painel 5 para `/home/arthur/.local/share/bandeja-dropdown/fundo.svg`; em outra pasta pessoal, ajuste a linha `Exec` em `~/.config/xfce4/panel/launcher-23/bandeja-dropdown.desktop` e rode `xfconf-query -c xfce4-panel -p /panels/panel-5/background-image -s "$HOME/.local/share/bandeja-dropdown/fundo.svg"`. As posições do dropdown (`POSICAO_ABERTO` e `POSICAO_FECHADO`) seguem a mesma disposição de monitores da topbar; ajuste-as no script se ela for diferente.

### Troque o calendário do relógio

O [calendário em popup](calendario-popup) substitui o calendário padrão que abre ao clicar no relógio. Ele mostra a data em destaque e o mês em uma grade que começa no domingo. O dia de hoje fica preenchido em azul e os fins de semana em azul claro. As setas ou a rodinha do mouse trocam de mês, e o botão **Hoje** volta para o dia atual. Clicar no relógio de novo, apertar `Esc` ou clicar fora fecha o popup.

O script usa Python com GTK 3 (`python3-gi` e `gir1.2-gtk-3.0`). Instale-o e ligue-o ao clique do relógio:

```bash
install -Dm755 ~/dotfiles/debian/rice/nord/calendario-popup ~/.local/bin/calendario-popup
xfconf-query -c xfce4-panel -p /plugins/plugin-8/command -n -t string -s "$HOME/.local/bin/calendario-popup"
```

O painel salvo já traz esse comando, apontando para `/home/arthur/.local/bin/calendario-popup`. Em outra pasta pessoal, rode o `xfconf-query` acima. O popup abre 36 px abaixo do topo da tela, a altura da topbar; se mudar o tamanho do painel, ajuste `ALTURA_PAINEL` no script. Se o relógio ainda abrir o calendário antigo, reinicie o painel com `xfce4-panel -r`.

Para voltar ao calendário padrão:

```bash
xfconf-query -c xfce4-panel -p /plugins/plugin-8/command -r
```

### Enfeites do relógio

O relógio tem `◢◤` à esquerda e `ネオン` ("neon" em katakana) à direita, separados da hora por dois espaços largos (em space). Os enfeites usam a JetBrainsMono Nerd Font, e o `ネオン` depende do `fonts-noto-cjk`. A hora e a data têm a Noto Sans fixa no formato, porque sem isso elas aparecem na fonte dos enfeites. O painel salvo já traz esse formato. Para aplicá-lo à mão:

```bash
ESPACO=$'  '
xfconf-query -c xfce4-panel -p /plugins/plugin-8/digital-time-format -s "<span font=\"JetBrainsMono NF 10\">◢◤</span>${ESPACO}<span font=\"Noto Sans 10\"><b>%H:%M</b> - %d/%m/%Y</span>${ESPACO}<span font=\"JetBrainsMono NF 10\">ネオン</span>"
```

O relógio só redesenha quando o minuto vira. Todo `%` do formato é lido como código de data, então não use `%` dentro das tags: um `alpha="50%"`, por exemplo, trava o relógio. Use o valor numérico, como `alpha="32768"`.

## 5. Configure o Kitty

Os arquivos versionados preservam a fonte JetBrainsMono Nerd Font 10, a paleta Nord, opacidade de 92%, tamanho inicial, Zsh, sessão padrão e o seletor de sessões `F7`, seguido de `P`.

```bash
mkdir -p ~/.config/kitty
cp -a ~/dotfiles/kitty/.config/kitty/. ~/.config/kitty/
```

Reabra o Kitty. Os perfis locais apontam para pastas em `~/projects`; ajuste os caminhos se seus projetos estiverem em outro lugar. As sessões SSH exigem acesso e chaves configurados na nova máquina.

### Fastfetch

O `fastfetch` mostra a [arte em braille](fastfetch/anime.txt) em rosa pastel à esquerda. À direita, ele mostra as seções **SYSTEM**, **HARDWARE** e **INTERFACE** com ícones Nerd Font, numa moldura azul-céu pastel. Os ícones dependem da JetBrainsMono Nerd Font configurada no Kitty.

```bash
mkdir -p ~/.config/fastfetch
ln -sfn ~/dotfiles/debian/rice/nord/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc
ln -sfn ~/dotfiles/debian/rice/nord/fastfetch/anime.txt ~/.config/fastfetch/anime.txt
fastfetch
```

Para trocar a arte, substitua o conteúdo de `anime.txt`. As cores ficam em `config.jsonc` no formato `38;2;R;G;B`: o rosa é `38;2;245;189;230` (`#F5BDE6`) e o azul-céu é `38;2;137;220;235` (`#89DCEB`).

## 6. Configure o prompt e as listagens

Este rice possui uma configuração Starship própria em `starship.toml`. A partir desta pasta, instale-a assim:

```bash
mkdir -p ~/.config/dircolors
ln -sfn ~/dotfiles/debian/rice/nord/starship.toml ~/.config/starship.toml
ln -sfn ~/dotfiles/zsh/.config/dircolors/nord ~/.config/dircolors/nord
```

O link mantém as cores do `dircolors` sincronizadas com o arquivo versionado em `zsh/.config/dircolors/nord`.

No `~/.zshrc`, carregue o arquivo de cores antes das configurações de completion e o Starship depois delas:

```zsh
if [[ -f "$HOME/.config/dircolors/nord" ]]; then
  eval "$(dircolors -b "$HOME/.config/dircolors/nord")"
else
  eval "$(dircolors -b)"
fi

if command -v starship >/dev/null; then
  eval "$(starship init zsh)"
fi
```

O prompt mostra badges pill para diretório, Git e alterações Git, seguidos de `❯`. O `dircolors` deixa diretórios azuis, links ciano, executáveis verdes e erros vermelhos.
Para a configuração completa do shell e suas dependências, consulte o [README principal](../../../README.md).

Para listagens com ícones e diretórios primeiro, adicione ao `~/.zshrc`:

```zsh
if command -v eza >/dev/null; then
  alias ls='eza --icons --group-directories-first --oneline'
  alias ll='eza --icons --group-directories-first --long --header --git'
  alias la='eza --icons --group-directories-first --all --long --header --git'
  alias lt='eza --icons --group-directories-first --tree --level=2'
fi
```

Use `ls` para uma lista vertical com ícones, `ll` para detalhes, `la` para incluir ocultos e `lt` para uma árvore de até dois níveis. Abra um novo Zsh com `exec zsh`.

## 7. Configure cantos arredondados com Picom

Crie `~/.config/picom/picom.conf`:

```conf
backend = "xrender";
corner-radius = 12;
frame-opacity = 0.88;

shadow = true;
shadow-radius = 10;
shadow-opacity = 0.22;
shadow-offset-x = -5;
shadow-offset-y = -5;

rules = (
  { match = "window_type = 'dock'"; corner-radius = 0; shadow = false; },
  # Dropdown da bandeja: o único painel mais alto que a topbar (36 px)
  { match = "window_type = 'dock' && height > 40"; corner-radius = 12; shadow = true; },
  # Faixa de 3 px que o XFCE deixa do dropdown fechado, dentro da topbar translúcida
  { match = "window_type = 'dock' && height < 10"; opacity = 0; },
  { match = "window_type = 'desktop'"; corner-radius = 0; shadow = false; },
  { match = "fullscreen"; corner-radius = 0; shadow = false; },
);
```

O `frame-opacity` deixa as barras de título com 88% de opacidade, o mesmo valor do fundo da topbar. Ele só vale para barras desenhadas pelo XFWM: apps que desenham a própria barra não mudam. No Chrome, ative **Usar barra de título e bordas do sistema** em `chrome://settings/appearance` para a transparência valer também nele. Use o `frame-opacity` do Picom, e não a opção de opacidade das decorações do XFWM: ela depende do compositor nativo, que fica desativado.

Desative o compositor nativo e inicie o Picom:

```bash
xfconf-query -c xfwm4 -p /general/use_compositing -s false
picom --daemon --config ~/.config/picom/picom.conf
```

Para iniciar em cada login, crie `~/.config/autostart/picom.desktop`. Substitua `SEU_USUARIO` pelo nome da sua conta:

```ini
[Desktop Entry]
Type=Application
Name=Picom
Exec=picom --config /home/SEU_USUARIO/.config/picom/picom.conf
OnlyShowIn=XFCE;
X-GNOME-Autostart-enabled=true
```

## 8. Configure o Rofi

A configuração versionada usa a paleta Nord, JetBrainsMono Nerd Font, ícones, busca fuzzy e uma lista de sete resultados. Instale-a a partir do clone deste repositório:

```bash
mkdir -p ~/.config/rofi
ln -sfn ~/dotfiles/debian/rice/nord/rofi/config.rasi \
  ~/.config/rofi/config.rasi
```

Na sessão gráfica XFCE, configure `Super+Space` para abrir o launcher de aplicativos:

```bash
xfconf-query -c xfce4-keyboard-shortcuts \
  -p '/commands/custom/<Super>space' \
  -n -t string -s 'rofi -show drun'
```

Teste a configuração e confira o atalho registrado:

```bash
rofi -show drun
xfconf-query -c xfce4-keyboard-shortcuts \
  -p '/commands/custom/<Super>space'
```

O primeiro comando abre o launcher; `Esc` o fecha. O segundo deve exibir `rofi -show drun`.

### Atalhos do ambiente

| Atalho | Ação |
| --- | --- |
| `Super+Enter` | Abrir Kitty |
| `Super+Space` | Abrir Rofi |
| `Super+B` | Abrir Chrome |
| `Super+Q` | Fechar a aba atual |
| `Super+Up` | Maximizar janela |
| `Super+Left` / `Super+Right` | Mover janela entre monitores |
| `Super+M` | Mostrar área de trabalho |

Para restaurar os atalhos personalizados, execute na sessão XFCE:

```bash
install -Dm755 ~/dotfiles/xfce/.local/bin/fechar-aba ~/.local/bin/fechar-aba
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Super>Return' -n -t string -s kitty
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Super>b' -n -t string -s google-chrome
xfconf-query -c xfce4-keyboard-shortcuts -p '/commands/custom/<Super>q' -n -t string -s "$HOME/.local/bin/fechar-aba"
xfconf-query -c xfce4-keyboard-shortcuts -p '/xfwm4/custom/<Super>Up' -n -t string -s maximize_window_key
xfconf-query -c xfce4-keyboard-shortcuts -p '/xfwm4/custom/<Super>Left' -n -t string -s move_window_to_monitor_left_key
xfconf-query -c xfce4-keyboard-shortcuts -p '/xfwm4/custom/<Super>Right' -n -t string -s move_window_to_monitor_right_key
xfconf-query -c xfce4-keyboard-shortcuts -p '/xfwm4/custom/<Super>m' -n -t string -s show_desktop_key
```

O Chrome deve estar instalado para `Super+B`. O script de `Super+Q` usa Python 3 e as bibliotecas X11 e XTest; no Kitty envia `Ctrl+Shift+Q` e nos demais aplicativos envia `Ctrl+W`.

## 9. Evite bloqueio e desligamento da tela

Na sessão XFCE em X11, desative os tempos de DPMS ligados à tomada e remova o
comando de bloqueio da sessão:

```bash
xfconf-query -c xfce4-power-manager -p /xfce4-power-manager/dpms-on-ac-off -n -t int -s 0
xfconf-query -c xfce4-power-manager -p /xfce4-power-manager/dpms-on-ac-sleep -n -t int -s 0
xfconf-query -c xfce4-session -p /general/LockCommand -n -t string -s ''
```

Desative a inicialização automática do Light Locker e encerre o processo que
possa ter sido iniciado antes dessa alteração:

```bash
mkdir -p ~/.config/autostart
printf '[Desktop Entry]\nHidden=true\n' > ~/.config/autostart/light-locker.desktop
pkill light-locker
```

Por fim, desative o protetor de tela e o DPMS do X11 na sessão atual:

```bash
xset s off
xset -dpms
```

Esses comandos do `xset` valem somente para a sessão gráfica atual; repita-os
após cada login se não os adicionar aos aplicativos de inicialização do XFCE.

Para reproduzir a inicialização automática desta máquina:

```bash
mkdir -p ~/.config/autostart
cp ~/dotfiles/xfce/.config/autostart/disable-screen-power.desktop ~/.config/autostart/
```

Confira o resultado com `xfconf-query -c xfce4-power-manager -lv`,
`xfconf-query -c xfce4-session -lv` e `xset q`. Em `xset q`, o campo
`timeout` do protetor de tela deve ser `0` e o DPMS deve aparecer como
`Disabled`; valores de DPMS em `0` por si só não desativam o protetor de tela.

## 10. Redshift e Obsidian

Siga o [guia do Redshift](../../../redshift/guia.md) para aplicar o filtro de 4200 K e iniciar com o XFCE. Para o Obsidian, consulte o [guia de aparência](../../../obsidian/guia.md).

## 11. Finalize

Escolha um wallpaper escuro com tons Nord e saia/entre na sessão. Verifique o compositor com `pgrep -a picom`; deve haver apenas um processo Picom.
