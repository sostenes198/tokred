[English](README.md) | **Português**

<img src="docs/assets/banner.pt-BR.png" alt="tokred. Rust, Claude Code, CLI. Mede e reduz o custo de tokens do Claude Code: roteamento de modelos, hooks fail-open, um proxy que só mede e um dashboard ao vivo." width="100%">

# tokred

[![CI](https://github.com/sostenes198/tokred/actions/workflows/ci.yml/badge.svg)](https://github.com/sostenes198/tokred/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/sostenes198/tokred?include_prereleases)](https://github.com/sostenes198/tokred/releases)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#contribuição-segurança-licença)

Reduza o custo e o uso de tokens do Claude Code: roteamento de modelos, proteções de contexto e métricas locais.

## O que é

O tokred é uma ferramenta de linha de comando local para macOS, Linux e Windows. Ele funciona em duas camadas:

1. **Hooks, subagentes e métricas.** Seis subagentes fixados no modelo certo para cada tipo de tarefa, hooks que reforçam essa delegação e bloqueiam leituras inúteis de contexto, e um relatório de tokens, custo e economia.
2. **Um proxy local opcional** entre o Claude Code e a API da Anthropic. Ele mede cada requisição com exatidão, aconselha você sobre o loop principal (nunca troca o modelo do loop principal) e serve um dashboard ao vivo. Dois outros recursos começam em modo somente medição e não mudam nada até você ligá-los: rotear requisições de subagentes e auxiliares para um modelo mais barato, e trocar resultados grandes de ferramentas por uma prévia que você pode ler por inteiro depois.

Tudo roda na sua máquina, sem conta e sem telemetria. Os números de economia são estimativas, não garantias.

## Por que eu fiz

Eu queria saber para onde iam os tokens das minhas próprias sessões do Claude Code e cortar a parte evitável: trabalho delegado rodando num modelo maior do que precisa, leituras de arquivo que não acrescentam nada à tarefa e resultados de ferramenta muito maiores do que a pergunta. O tokred mede primeiro e só muda o comportamento quando você liga, então a economia que ele reporta pode ser conferida contra o que de fato foi enviado.

Destaques de engenharia:

- **Arquitetura limpa em Rust:** 14 crates, regras de domínio puras no `tokred-core`, I/O só nas bordas, um único ponto de composição (o binário), `unsafe_code = forbid`.
- **Fail-open por projeto:** um hook que dá erro, pânico ou timeout sai com código 0 e sem saída, então o tokred nunca bloqueia o Claude Code.
- **Engenharia de release:** builds multiplataforma com `dist`, instaladores que verificam o checksum SHA-256 e um smoke test de cada release publicada em runners nativos e em containers Alpine, Debian e Fedora.
- **Portão de qualidade no CI:** formatação, Clippy (pedantic), testes em Linux, macOS e Windows, cobertura, MSRV, verificação de licenças e origens, CodeQL.
- **Registro de decisões:** toda escolha não óbvia está escrita em [docs/decisions.pt-BR.md](docs/decisions.pt-BR.md).

## Requisitos

- [Claude Code](https://code.claude.com)
- macOS, Linux ou Windows. Você não precisa de Rust para usar o tokred.

## Instalação

**macOS e Linux**

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/sostenes198/tokred/releases/latest/download/install.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://github.com/sostenes198/tokred/releases/latest/download/install.ps1 | iex
```

O instalador:

- baixa a release da sua plataforma e verifica o checksum SHA-256;
- instala o binário em `~/.tokred/bin` (Windows: `%LOCALAPPDATA%\tokred\bin`) e o adiciona ao seu `PATH`, sem `sudo`;
- executa `tokred configure` (hooks e agentes) e `tokred proxy enable` (pergunta a porta do proxy e se o dashboard pode gravar o conteúdo das conversas; `--no-proxy` pula esse passo).

Ele também define um wrapper `claude` no perfil do seu shell, que mantém as configurações do Claude Code alinhadas com a chave do proxy antes de cada execução; `command claude` roda o binário real.

Pré-releases só são instaladas quando você pede a versão delas. Para escolher uma versão, e para todas as outras opções, veja [instalação](docs/installation.pt-BR.md).

## Primeiros passos

Confira o que está instalado:

```sh
tokred doctor
```

Veja tokens, custo e economia no terminal:

```sh
tokred stats
```

Rode o Claude Code pelo proxy, só nesta execução:

```sh
tokred claude
```

Abra o dashboard ao vivo das suas sessões (precisa do proxy):

```sh
tokred dashboard
```

## Demonstração

`tokred stats` numa transcrição sintética de duas mensagens, offline. Não é uma conta real, e a economia fica em zero até os hooks e o proxy terem rodado de fato.

![tokred stats numa transcrição sintética](docs/assets/stats-demo.gif)

Imagem estática: [docs/assets/stats-demo.png](docs/assets/stats-demo.png). Vídeo: [docs/assets/stats-demo.mp4](docs/assets/stats-demo.mp4).

`tokred metrics` grava o mesmo período num relatório HTML autocontido:

![Relatório HTML do tokred metrics](docs/assets/metrics-report.png)

## Comandos

| Comando | O que faz |
|---|---|
| `tokred configure` | Adiciona os hooks e agentes do tokred ao Claude Code e cria o banco de dados e a configuração |
| `tokred doctor` | Mostra o que está instalado e o que precisa de atenção |
| `tokred stats` | Tokens, custo, economia e projeção |
| `tokred metrics` | O mesmo, mais um relatório em HTML |
| `tokred dashboard` | Abre o dashboard ao vivo no navegador |
| `tokred proxy enable` / `disable` / `status` | Liga ou desliga o proxy, ou mostra o que ele está fazendo |
| `tokred update` | Atualiza o tokred (quando o script o instalou) |
| `tokred unconfigure` | Remove apenas os hooks e agentes do tokred |
| `tokred uninstall` | Remove o tokred por completo |

Todos os comandos e opções: [comandos](docs/commands.pt-BR.md).

## Como funciona

```mermaid
flowchart LR
    CC[Claude Code] -->|evento de hook, JSON na entrada| H[tokred hooks<br/>fail-open]
    H -->|decisão ou dica| CC
    CC -->|requisições à API| P[proxy local<br/>127.0.0.1, opcional]
    P -->|encaminhadas| API[Anthropic API]
    H --> DB[(SQLite<br/>métricas locais)]
    P --> DB
    T[transcrições das sessões] --> M[tokred stats / metrics]
    DB --> M
    DB --> D[dashboard ao vivo]
```

O Claude Code executa um hook do tokred antes ou depois de certos eventos e passa JSON pela entrada padrão; o tokred responde com uma decisão ou uma dica de uma linha. Os hooks são fail-open: diante de qualquer erro, pânico ou timeout eles saem com código 0 e sem saída, então um bug no tokred não consegue bloquear o Claude Code. O proxy, quando habilitado, encaminha cada requisição à API da Anthropic e registra o que passou. Veja [arquitetura](docs/architecture.pt-BR.md).

## Privacidade

- **Local.** Métricas e configurações ficam na sua própria pasta de dados. O proxy escuta apenas em `127.0.0.1`, nunca registra credenciais e encaminha requisições somente à API da Anthropic.
- **O conteúdo das mensagens** só é guardado se você ativar `[proxy] log_bodies` (o instalador pergunta; sem terminal, o padrão é desligado). Detalhes: [dashboard](docs/dashboard.pt-BR.md) e [proxy](docs/proxy.pt-BR.md).
- **Rede.** Além do proxy, o tokred acessa o GitHub (no máximo uma verificação de versão por dia, e o `tokred update`) e baixa uma lista pública de preços (no máximo uma vez por dia, e o `tokred pricing sync`). Os hooks nunca usam a rede. Desligue as chamadas automáticas com `[update] mode = "off"`, `[pricing] auto_sync = false`, ou `TOKRED_OFFLINE=1` para as duas. Veja [configuração](docs/configuration.pt-BR.md).

## Documentação

O índice completo está em [docs/README.pt-BR.md](docs/README.pt-BR.md): instalação, comandos, configuração, hooks e agentes, métricas, proxy, roteamento, dashboard e os guias para quem contribui.

## Desinstalação

**macOS e Linux**

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/sostenes198/tokred/releases/latest/download/uninstall.sh | sh
```

**Windows (PowerShell)**

```powershell
irm https://github.com/sostenes198/tokred/releases/latest/download/uninstall.ps1 | iex
```

Ela remove tudo sem perguntar: o proxy e seu serviço, os hooks e agentes, o `ANTHROPIC_BASE_URL` do tokred nas configurações do Claude Code, a pasta de dados do tokred, o binário, a entrada no `PATH` e o wrapper `claude`.

## Contribuição, segurança, licença

- Contribuições são bem-vindas: veja [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md) e o [código de conduta](CODE_OF_CONDUCT.pt-BR.md).
- Reporte vulnerabilidades em particular: veja [SECURITY.pt-BR.md](SECURITY.pt-BR.md).
- Licenciado sob a [Apache License 2.0](LICENSE-APACHE) ou a [licença MIT](LICENSE-MIT), à sua escolha.
