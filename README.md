# Pizzaria System - Conector de impressora

Downloads do Conector de impressora do Pizzaria System. O conector roda no computador da pizzaria (ou do bar/restaurante) e imprime os pedidos do sistema nas impressoras térmicas, inclusive as ligadas no cabo de rede.

Este repositório só publica as versões prontas para instalar. O código-fonte não é público.

## Download (última versão)

| Sistema | Arquivo |
|---|---|
| Windows 10/11 | [peddi-printer-agent-windows.zip](https://github.com/cabother/peddi-printer-releases/releases/latest/download/peddi-printer-agent-windows.zip) |
| Linux (64 bits) | [agent-linux-amd64](https://github.com/cabother/peddi-printer-releases/releases/latest/download/agent-linux-amd64) |

Versões anteriores e o `SHA256SUMS.txt` de cada uma ficam em [Releases](https://github.com/cabother/peddi-printer-releases/releases).

## Antes de começar

- Acesso de dono ao painel: em **Configurações > Impressora**, gere um token e clique em **Copiar configuração do conector**.
- A impressora térmica ligada no cabo USB ou no cabo de rede (na mesma rede do computador).

## Instalação no Windows

1. Baixe o `peddi-printer-agent-windows.zip` e extraia em `C:\PizzariaAgent`.
2. Clique com o botão direito em `agent.exe` > **Executar como administrador**. O navegador abre o assistente de configuração.
3. Cole a configuração copiada no painel (Ctrl+V) e siga as etapas: impressora, página de teste, ajustes e concluir (deixe marcado **Instalar e iniciar como serviço**).

O conector passa a rodar como serviço e liga junto com o computador. O passo a passo completo está no `README-INSTALL.md`, que vem dentro do zip.

## Instalação no Linux (Ubuntu e derivados)

1. Baixe o `agent-linux-amd64`.
2. No terminal, coloque o conector numa pasta fixa e abra o assistente:

   ```bash
   mkdir -p ~/pizzaria-agent
   mv ~/Downloads/agent-linux-amd64 ~/pizzaria-agent/agent
   chmod +x ~/pizzaria-agent/agent
   ~/pizzaria-agent/agent
   ```

   O navegador abre o assistente. Se não abrir, copie o endereço `http://127.0.0.1:9000/setup?key=...` que aparece no terminal.
3. Cole a configuração copiada no painel, siga as etapas e conclua com **Instalar e iniciar como serviço**. O conector vira um serviço de usuário do systemd:

   ```bash
   systemctl --user status pizzaria-printer-agent
   ```

4. Para o serviço subir junto com o computador, mesmo sem ninguém fazer login, rode uma vez:

   ```bash
   sudo loginctl enable-linger $USER
   ```

5. Impressora no cabo USB (`/dev/usb/lp0`): dê permissão ao seu usuário e entre de novo na sessão. Impressora de rede não precisa disso.

   ```bash
   sudo usermod -aG lp $USER
   ```

Para mudar a configuração depois: `~/pizzaria-agent/agent --setup`. Para remover o serviço: `~/pizzaria-agent/agent --uninstall`.

## Mais de uma impressora ou mais de um computador

Se a pizzaria cadastrou no painel o Balcão e setores como o Bar, o assistente mostra uma linha para cada impressora: escolha o aparelho de cada uma neste computador. Com o bar em outro computador, instale o conector lá também e marque **Não atender neste PC** nas impressoras que não são daquele computador.

## Conferir o download

Cada versão traz o `SHA256SUMS.txt`. No Linux: `sha256sum -c SHA256SUMS.txt --ignore-missing`.

## macOS

Ainda não há versão para macOS.

## Licença

O conector é software proprietário, licenciado só para uso com o Pizzaria System: veja [LICENSE](LICENSE). Ele inclui componentes de código aberto de terceiros, listados com as respectivas licenças em [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
