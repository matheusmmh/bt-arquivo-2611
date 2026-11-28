# Brawl Together

Versão atual: **v1.6**

## Novidades da v1.6

- **10 mapas**, cada um com seu cenário, música, plateia e perigos:
  - Ringue Clássico
  - Caldeirão de Lava
  - Castelo dos Pêndulos
  - Navio Pirata na Tempestade
  - Caverna de Gelo
  - Fábrica de Prensas
  - Estação Lunar
  - Discoteca Elétrica
  - Templo da Selva
  - Circo Maluco

  No menu dá para escolher o mapa ou deixar em **Aleatório**.
- **Até 8 lutadores**, no modo **Todos contra todos** ou em **Equipes** (azul contra vermelho). Offline você luta contra até 7 bots.
- **Objetos para arremessar** em cada mapa, cada um com seu som: banquinho, caldeirão, galinha, barril, bola de neve, extintor, torta...
- **Os bots desviam dos perigos** quando eles avisam (grade brilhando, sombra da estalactite, faixa do pêndulo...).
- O ringue cresce conforme o número de jogadores.

## Download

| Sistema | Download |
|---|---|
| 🪟 **Windows** | [**Baixar para Windows**](https://github.com/matheusmmh/bt-arquivo-2611/releases/latest/download/Brawl.Together.Windows.zip) |
| 🍎 **Mac** (Apple Silicon M1/M2/M3/M4 e Intel) | [**Baixar para Mac**](https://github.com/matheusmmh/bt-arquivo-2611/releases/latest/download/Brawl.Together.Mac.zip) |

Os arquivos ficam na página da [versão mais recente](https://github.com/matheusmmh/bt-arquivo-2611/releases/latest). A partir da v1.6 eles passam de 100 MB e não cabem mais dentro do repositório; as versões antigas continuam na lista de [versões](https://github.com/matheusmmh/bt-arquivo-2611/releases).

## Como abrir

**Windows**
Extraia o zip e abra `Brawl Together.exe` dentro da pasta.

**Mac**
1. Dê dois cliques no zip para extrair. Deixe a pasta `Brawl Together Mac` onde quiser (por exemplo em Aplicativos).
2. Como o jogo não é assinado pela Apple, o macOS bloqueia na primeira vez (diz que está "danificado" ou que é de "desenvolvedor não identificado"). Para liberar, abra o **Terminal**, digite `xattr -cr ` (com um espaço no final), arraste o `Brawl Together.app` para a janela do Terminal e aperte Enter.
3. Se ainda não abrir, rode também no Terminal `codesign --force --deep -s - `, arraste o `Brawl Together.app` de novo e aperte Enter.
4. Abra o `Brawl Together.app`. Na primeira vez o Mac pede permissão para o microfone (chat de voz).

## Jogar online

- Todos os jogadores precisam estar na **mesma versão** (v1.6).
- Quem cria a sala escolhe o mapa, o modo e quantos jogadores cabem (de 2 a 8). A luta começa quando o anfitrião clica em **Começar luta**.
- Deixe a **Steam aberta e logada** antes de abrir o jogo. Windows e Mac jogam juntos.
- Na mesma rede Wi-Fi também dá para usar a opção de rede local, sem Steam.
- Se a sala não aparecer na lista: quem criou vê o **código da sala** (Steam) e o **endereço na rede local**. O outro digita um deles em "Procurar salas" e clica em Entrar.

## Computador fraco?

No menu inicial, ligue **Gráficos leves (potato)**: modelos com bem menos polígonos e efeitos mais leves. As hitboxes não mudam.
