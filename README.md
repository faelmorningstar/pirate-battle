# 🏴‍☠️ Pirate Battle

Jogo de batalha naval em visão de cima (top-down), para um jogador, feito para o desafio **Frontend Game Developer da Jungle Gaming**. Você pilota um navio ao redor de uma ilha, atira com canhão frontal e laterais, enfrenta dois tipos de inimigo e registra cada partida em um ranking e histórico.

**[▶ Jogar agora](https://pirate-battle-mu.vercel.app)** · funciona no computador (teclado) e no celular (joystick touch).

<p align="center">
  <img src="tests/visual-baselines/chromium/arena.png" alt="Arena no desktop: navio do jogador, inimigos e ilha central com HUD de vida, pontos e tempo" width="68%">
  &nbsp;
  <img src="tests/visual-baselines/mobile-chromium/arena.png" alt="Arena no celular com joystick circular e três botões de tiro" width="22%">
</p>

## Destaques técnicos

- **React 19 + PixiJS 8 lado a lado:** React cuida de menus, HUD e formulários; PixiJS (WebGL) desenha a arena, navios, projéteis e efeitos. A fronteira entre os dois está documentada em [ARCHITECTURE.md](ARCHITECTURE.md).
- **98 execuções de testes E2E com Playwright**, em perfil desktop e mobile, cobrindo gameplay, interface, áudio, rede, joystick e acessibilidade.
- **Testes de regressão visual** com screenshots de referência versionados (as imagens acima são esses próprios baselines).
- **API REST simulada com MSW**, que funciona até no build de produção, com **14 cenários de rede** selecionáveis na tela de opções: lentidão, timeout, erro HTTP, respostas fora de ordem, falha ao salvar com fila de reenvio e mais.
- **Dados com Axios + TanStack Query:** paginação, retry, cancelamento de requisições obsoletas e registro de partidas idempotente (sem duplicar resultado).
- **Acessibilidade:** botões semânticos, foco visível, abas com `role="tab"`, mensagens de status e HUD também em HTML (não só no canvas).
- **Mobile de verdade:** joystick touch 360° com zona morta, três botões de tiro simultâneos e áreas seguras de tela.
- **Profiling de produção** automatizado (FPS, P95 e memória), com relatório em [PERFORMANCE_REPORT.md](PERFORMANCE_REPORT.md).
- **TypeScript em modo strict** e balanceamento centralizado em um único arquivo tipado.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Interface | React 19 + TypeScript (strict) |
| Arena do jogo | PixiJS 8 |
| Dados | Axios + TanStack Query |
| API simulada | MSW |
| Testes | Playwright (E2E e visuais) |
| Build | Vite · Lint com Oxlint |

## Como rodar

Requisitos: Node.js 20+ e npm. Não precisa de variáveis de ambiente.

```bash
npm install
npm run dev
```

Abra a URL que o Vite mostrar no terminal.

```bash
npm run build     # checagem de tipos + build de produção
npm run preview   # serve o build localmente
npm run lint      # Oxlint
npx playwright install chromium   # só na primeira vez
npm run test:e2e  # testes Playwright
```

## Controles

| Ação | Teclado | Touch |
| --- | --- | --- |
| Avançar | `W` | Joystick |
| Virar | `A` / `D` | Joystick |
| Canhão frontal | `Espaço` | Botão de tiro central |
| Bordada esquerda (3 tiros) | `Q` | Botão de tiro esquerdo |
| Bordada direita (3 tiros) | `E` | Botão de tiro direito |
| Pausar / continuar | `P` | Botão de pausa |

No touch, os controles podem ser usados ao mesmo tempo (andar, virar e atirar). O joystick também aceita as setas do teclado quando focado.

## Como funciona o jogo

- Partidas de 60 a 180 segundos e intervalo de inimigos de 1 a 12 segundos, ajustáveis em Opções.
- Dois inimigos: o **Chaser** persegue e bate no seu navio; o **Shooter** se aproxima e atira.
- Cada inimigo precisa de dois acertos e vale um ponto. A partida acaba quando o tempo ou a vida chegam a zero.
- O jogo pausa sozinho se a aba perder o foco.

## Documentação detalhada

| Assunto | Onde |
| --- | --- |
| Arquitetura, ciclo da simulação e colisões | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Regras completas e valores de balanceamento | [docs/gameplay-e-balanceamento.md](docs/gameplay-e-balanceamento.md) |
| Endpoints simulados e todos os cenários de rede | [docs/api-e-cenarios-de-rede.md](docs/api-e-cenarios-de-rede.md) · [NETWORK_AUDIT.md](NETWORK_AUDIT.md) |
| Testes, regressão visual e profiling | [docs/testes-e-performance.md](docs/testes-e-performance.md) · [GAMEPLAY_AUDIT.md](GAMEPLAY_AUDIT.md) · [PERFORMANCE_REPORT.md](PERFORMANCE_REPORT.md) |
| Acessibilidade, joystick e assets | [docs/acessibilidade-e-controles.md](docs/acessibilidade-e-controles.md) · [ASSET_INVENTORY.md](ASSET_INVENTORY.md) |

## Limitações conhecidas

- A API é simulada no navegador (MSW + localStorage), não é um backend real: não sincroniza entre dispositivos.
- A meta de 60 FPS não foi atingida no ambiente de teste com renderização por software (26 FPS médios); falta medir em GPU real e iPhone.
- Os testes rodam em Chromium; Safari/iPhone e o som em si ainda precisam de validação manual.

## Créditos

Assets oficiais fornecidos pela Jungle Gaming para o desafio, servidos localmente em `public/assets/pirate-battle/` (veja o [README da pasta](public/assets/pirate-battle/README.md)).
