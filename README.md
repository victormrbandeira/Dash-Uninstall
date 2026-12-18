Desinstalar pelo Dash (dash-uninstall@victor)

<img width="564" height="488" alt="Captura de tela de 2026-12-18 18-37-45" src="https://github.com/user-attachments/assets/105dbc54-095d-4694-9ec5-452ded0d9142" />

Extensão para o GNOME Shell 51.x que adiciona "Desinstalar aplicativo" ao menu de botão direito dos ícones do dash (nativo e Dash to Dock).

Instalação:

bash: gnome-extensions install --force "dash-uninstall@victor.shell-extension.zip"

Na primeira vez no Wayland, saia da sessão e entre de novo para o GNOME detectar a extensão. Depois:

bash: gnome-extensions enable dash-uninstall@victor

Para ver erros: journalctl -f -o cat /usr/bin/gnome-shell | grep dash-uninstall

O que cada tipo de app faz
Origem	O que é removido
Flatpak (sistema ou usuário)	App + ~/.var/app/<id> + runtimes sem uso
Pacote em camada do rpm-ostree	Pacote (rpm-ostree uninstall); precisa reiniciar
AppImage em ~/.local/share/applications	AppImage + atalho + ícones
Outro atalho local	Só o atalho .desktop

Não aparece o item (ou avisa o motivo) para: apps de distrobox/toolbox e pacotes da imagem base do Bazzite — esses não podem ser removidos com segurança por aqui.

Antes de apagar qualquer coisa, a extensão sempre mostra um diálogo de confirmação (o botão padrão é Cancelar).

Se o item não aparecer (versão 2)
Confirme que a extensão está ativa: gnome-extensions info dash-uninstall@victor (o estado deve ser ENABLED). Depois de instalar ou atualizar, saia da sessão e entre de novo.
Dê o botão direito no app e veja o log:
bash
journalctl -b -o cat /usr/bin/gnome-shell | grep dash-uninstall | tail -20

Linhas esperadas:

dash-uninstall: extensão ativada — a extensão carregou.
dash-uninstall: item adicionado ao menu de <app>.desktop [flatpak|rpm-ostree|local|unsupported] <caminho> — o item foi criado e mostra de onde o app foi classificado.
dash-uninstall: menu ignorado (não é um ícone do dash): <classe> — o menu foi visto, mas não reconhecido como do dash.

Desde a versão 2 o item aparece em todos os apps do dash. Se o app não puder ser desinstalado por aqui (distrobox, Homebrew, pacote da imagem base...), o clique mostra o motivo.
