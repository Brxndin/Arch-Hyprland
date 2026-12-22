# Arch + Hyprland

Dotfiles de customizações para o sistema operacional Arch Linux usando como base o Hyprland e outros pacotes.

> O repositório serve principalmente para manter atualizado o sistema que eu uso diariamente, então ainda não tem um tutorial de instalação. Mas, se você sabe mexer com isso, aproveite o que precisar.

<img src="examples/split_4.png" alt="Exemplo de três janelas divididas na mesma workspace.">

## Conteúdo

A interface criada busca juntar leveza, praticidade e estética, com a estilização baseada no Glassmorphism.

Ela funciona baseada, principalmente, em atalhos de teclado, o que dá certa velocidade mas exige uso diário para se acostumar. Apesar de não terem menus dedicados para a customização e estética, o foco é esse, então dá pra mudar praticamente tudo.

O que tem nesse repositório é só um formato opinativo e que eu uso no dia a dia.

Os principais pacotes usados para a customização foram:

- **Core:** Hyprland (com Hyprlock e Hypridle), Waybar, Rofi, SDDM.
- **Terminal e Shell:** Kitty, Zsh, Fastfetch, Starship.
- **Aparência e Utilitários:** Mako, Thunar, awww e Pywal.

Além disso, foram feitos diversos scripts em Shell para automatizar algumas tarefas como, por exemplo:

- **Wallpaper e cores:** troca de wallpapers (incluindo GIFs) e cores dinâmicas das ferramentas e janelas dos aplicativos baseadas em sua paleta de cores.
- **Notificações:** atualizações disponíveis para o sistema ao iniciar, música atual do Spotify.
- **Screenshot:** script para automatizar a chamada das ferramentas, a nomeclatura e o salvamento de screenshots.
- **Game Mode:** opção de desativar certos efeitos e consumir menos recursos da placa de vídeo enquanto estiver em jogo (ou em qualquer outro momento)
- **System Lock:** wallpapers aleatórios ao bloquear a tela do sistema (Hyprlock).

## Atalhos

Lista dos atalhos principais. Para uma lista completa, verifique o arquivo [`./.config/hypr/hyprland.lua`](./.config/hypr/hyprland.lua).

| Atalho | Ação |
| :--- | :--- |
| `SUPER + Q` | Abrir Kitty (terminal) |
| `SUPER + R` | Abrir Rofi (menu de apps) |
| `SUPER + X` | Abrir Rofi (powermenu) |
| `SUPER + E` | Abrir Thunar (arquivos e pastas) |
| `SUPER + C` | Fechar janela atual |
| `SUPER + L` | Bloquear tela (Hyprlock) |

## Exemplos

Algumas imagens de exemplo com os efeitos do sistema e dinâmica de cores e wallpapers com os aplicativos. É possível ver mais exemplos em [`./examples`](./examples)

| | |
| :---: | :---: |
| <img src="examples/split_e_powermenu.png" alt="Exemplo de três janelas divididas na mesma workspace e do powermenu no meio delas."> | <img src="examples/rofi_1.png" alt="Exemplo do Rofi num wallpaper de cores azuladas."> |
| <img src="examples/rofi_2.png" alt="Exemplo do Rofi num wallpaper de cores rosadas."> | <img src="examples/split_2.png" alt="Exemplo de duas janelas dividindo o espaço da workspace."> |

## Observações

- **AUR:** Essa customização evita o uso de pacotes do AUR por questões de segurança e compatibilidade maior.
- **Python-Pywal:** Quando instalei o Pywal, ele ainda estava nos repositórios oficiais. Atualmente, como foi removido, talvez seja necessário baixar por outros meios ou usar algum substituto (como o `matugen`, que eu não uso por conta do resultado ser um pouco diferente). No caso de um substituto, talvez seja necessário ajustar os templates de cores que são gerados.
- **Fontes e ícones:** O setup usa **JetBrainsMono Nerd**, então glifos podem parecer quebrados no navegador do GitHub.
- **Instalação:** Usei `archinstall` com NetworkManager, btrfs, systemd-boot e type Minimal (então a maioria das coisas teve que ser baixada manualmente).
- **Configurações e IA:** A maior parte das configurações foi feita pesquisando e usando o Gemini, mas alguns atalhos, pacotes, funcionalidades e a escolha do estilo foram pessoais.
- **Nvidia RTX:** Algumas configurações e pacotes específicos foram usados por conta da minha GPU ser uma Nvidia RTX. O Hyprland não lida tão bem com os drivers, então são necessárias algumas configurações manuais específicas e alguns pacotes a mais para melhorar o funcionamento.
