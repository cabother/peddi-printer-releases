# Pizzaria System - Agente de impressão

Downloads do agente de impressão do Pizzaria System. O agente roda no computador da pizzaria (ou do bar/restaurante) e imprime os pedidos do sistema nas impressoras térmicas, inclusive as ligadas no cabo de rede.

Este repositório só publica as versões prontas para instalar. O código-fonte não é público.

## Download (última versão)

| Sistema | Arquivo |
|---|---|
| Windows 10/11 | [pizza-printer-agent-windows.zip](https://github.com/cabother/printer-agent-releases/releases/latest/download/pizza-printer-agent-windows.zip) |
| Linux (64 bits) | [agent-linux-amd64](https://github.com/cabother/printer-agent-releases/releases/latest/download/agent-linux-amd64) |

Versões anteriores e o `SHA256SUMS.txt` de cada uma ficam em [Releases](https://github.com/cabother/printer-agent-releases/releases).

## Instalação

1. Baixe o arquivo do seu sistema. No Windows, extraia o zip em `C:\PizzariaAgent`.
2. Abra o agente (no Windows, clique com o botão direito em `agent.exe` > **Executar como administrador**). O navegador abre o assistente de configuração.
3. Siga as etapas: pizzaria, token do agente (gerado no painel em **Configurações > Impressora**), impressora, teste e concluir.

O passo a passo completo está no `README-INSTALL.md`, que vem dentro do zip.

## Licença

O agente é software proprietário, licenciado só para uso com o Pizzaria System: veja [LICENSE](LICENSE). Ele inclui componentes de código aberto de terceiros, listados com as respectivas licenças em [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
