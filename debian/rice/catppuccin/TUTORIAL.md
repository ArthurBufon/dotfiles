# Tutorial: Rice Catppuccin no Debian 13 + XFCE + X11

Este guia aplica as cores Catppuccin Mocha sobre a base do [rice Nord](../nord/TUTORIAL.md). Pacotes, fontes, topbar, Picom, atalhos e energia da tela são os mesmos: se a máquina ainda não tem essa base, siga antes o tutorial Nord completo. Os passos abaixo trocam somente as cores.

Execute os comandos dentro da sessão gráfica XFCE. Substitua `~/dotfiles` pelo caminho do clone, se necessário.

## 1. Salve a configuração atual

```bash
mkdir -p ~/backup-xfce-before-catppuccin
cp -a ~/.config/xfce4 ~/.config/gtk-3.0 ~/backup-xfce-before-catppuccin/
cp -a ~/.config/kitty ~/.config/rofi ~/backup-xfce-before-catppuccin/ 2>/dev/null || true
cp -a ~/.config/starship.toml ~/backup-xfce-before-catppuccin/ 2>/dev/null || true
```

## 2. Instale o tema GTK

```bash
git clone --depth 1 https://github.com/Fausto-Korpsvart/Catppuccin-GTK-Theme.git /tmp/Catppuccin-GTK-Theme
cd /tmp/Catppuccin-GTK-Theme
./install.sh --mode dark --accent mauve
ls ~/.themes
```

O instalador coloca o tema em `~/.themes`. Use o nome da pasta Catppuccin que o `ls` mostrar:

```bash
TEMA='nome-da-pasta-catppuccin'
xfconf-query -c xsettings -p /Net/ThemeName -s "$TEMA"
```

Se essa pasta tiver uma subpasta `xfwm4`, aplique-a também às janelas. Se não tiver, mantenha o tema de janelas atual.

```bash
ls ~/.themes/"$TEMA"/xfwm4 && xfconf-query -c xfwm4 -p /general/theme -s "$TEMA"
```

O repositório do tema foi arquivado pelo autor em outubro de 2026. O instalador continua funcionando, mas o tema não recebe mais atualizações.

## 3. Pinte as pastas do Papirus

```bash
git clone --depth 1 https://github.com/catppuccin/papirus-folders.git /tmp/papirus-folders
sudo cp -r /tmp/papirus-folders/src/* /usr/share/icons/Papirus
curl -L -o /tmp/papirus-folders/papirus-folders \
  https://raw.githubusercontent.com/PapirusDevelopmentTeam/papirus-folders/master/papirus-folders
chmod +x /tmp/papirus-folders/papirus-folders
/tmp/papirus-folders/papirus-folders -C cat-mocha-mauve --theme Papirus-Dark
xfconf-query -c xsettings -p /Net/IconThemeName -s Papirus-Dark
```

Para trocar o acento depois, liste as cores com `/tmp/papirus-folders/papirus-folders -l`.

## 4. Recolora a topbar

Copie o CSS dos botões e troque o fundo dos três painéis visíveis para `#1E1E2E`:

```bash
cp ~/dotfiles/debian/rice/catppuccin/gtk-3.0/gtk.css ~/.config/gtk-3.0/gtk.css

for painel in 1 3 4; do
  xfconf-query -c xfce4-panel -p /panels/panel-$painel/background-rgba \
    -t double -s 0.117647 -t double -s 0.117647 -t double -s 0.180392 -t double -s 1
done

xfce4-panel -r
```

O painel 22 é o espaçador transparente e fica como está.

## 5. Troque a paleta do Kitty

O `mocha.conf` já vem com a pasta `kitty` do repositório. Basta trocar o include:

```bash
sed -i 's/^include nord.conf$/include mocha.conf/' ~/.config/kitty/kitty.conf
```

Reabra o Kitty.

## 6. Troque o Starship e o Rofi

```bash
ln -sfn ~/dotfiles/debian/rice/catppuccin/starship.toml ~/.config/starship.toml
mkdir -p ~/.config/rofi
ln -sfn ~/dotfiles/debian/rice/catppuccin/rofi/config.rasi ~/.config/rofi/config.rasi
```

Abra um novo Zsh com `exec zsh` e teste o launcher com `rofi -show drun`.

## 7. Troque o Fastfetch

```bash
mkdir -p ~/.config/fastfetch
ln -sfn ~/dotfiles/debian/rice/catppuccin/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc
ln -sfn ~/dotfiles/debian/rice/catppuccin/fastfetch/anime.txt ~/.config/fastfetch/anime.txt
fastfetch
```

O layout usa ícones Nerd Font, então o Kitty precisa estar com a JetBrainsMono Nerd Font. A arte fica à esquerda, em rosa pastel. À direita aparecem as seções **SYSTEM**, **HARDWARE** e **INTERFACE**, com moldura azul-céu.

Para trocar a arte, substitua o conteúdo de `anime.txt`. Para trocar as cores, edite `config.jsonc`: o rosa é `38;2;245;189;230` e o azul-céu é `38;2;137;220;235`, no formato `38;2;R;G;B`.

## 8. Obsidian

No cofre, abra **Configurações → Aparência → Temas → Gerenciar**, instale o tema **Catppuccin** e ative-o. Nas opções do tema, escolha o sabor Mocha.

## 9. Finalize

Escolha um wallpaper escuro em tons de lilás ou azul e saia/entre na sessão.

## Voltar para o Nord

```bash
xfconf-query -c xsettings -p /Net/ThemeName -s Nordic
xfconf-query -c xfwm4 -p /general/theme -s Nordic
/tmp/papirus-folders/papirus-folders -D --theme Papirus-Dark
cp ~/dotfiles/xfce/.config/gtk-3.0/gtk.css ~/.config/gtk-3.0/gtk.css
for painel in 1 3 4; do
  xfconf-query -c xfce4-panel -p /panels/panel-$painel/background-rgba \
    -t double -s 0.180392 -t double -s 0.203922 -t double -s 0.25098 -t double -s 1
done
xfce4-panel -r
sed -i 's/^include mocha.conf$/include nord.conf/' ~/.config/kitty/kitty.conf
ln -sfn ~/dotfiles/debian/rice/nord/starship.toml ~/.config/starship.toml
ln -sfn ~/dotfiles/debian/rice/nord/rofi/config.rasi ~/.config/rofi/config.rasi
mkdir -p ~/.config/fastfetch
ln -sfn ~/dotfiles/fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc
ln -sfn ~/dotfiles/fastfetch/anime ~/.config/fastfetch/anime
```
