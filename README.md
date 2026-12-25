# Brawl Together

Versão atual: **v1.11.1**

## Novidades da v1.11.1

**Mudou da v1.11 para a v1.11.1**
- **Sala dos amigos em qualquer país:** a sala de um amigo da Steam agora aparece em "Entrar em sala" mesmo que ele esteja em outra região. Se a Steam recusar a entrada, o jogo liga direto no dono da sala.
- **Partida pela internet:** o pé do outro jogador não fica mais preso no ar quando ele troca de direção, e quem cai para no mesmo lugar nas duas telas.
- **Versões diferentes:** a sala mostra de qual versão ela é, e o jogo explica por que não dá para entrar.
- **Bazuca:** só o tiro direto despedaça. Se explodir perto, joga longe e machuca, também quem atirou.
- A bazuca volta a sair por sorte na rodada 3, como as outras armas.

**Mudou da v1.10 para a v1.11**
- **Partida pela internet:** o boneco do outro jogador agora dá passos e anda liso, mesmo com alguém em outro país. Antes ele deslizava com as pernas paradas e aos trancos.
- Corrigido um erro que se repetia sem parar no menu depois de sair de uma sala.
- O corte nos pedaços do corpo ficou liso, e o sangue não mancha mais a boca.

**Desde a v1.6**
- **O Ringue agora tem três rodadas:**
  - **Rodada 1:** boxe normal, com a torcida arremessando objetos no ringue.
  - **Rodada 2:** cai uma gaiola que dá choque, a luz apaga e os objetos saem de alçapões na lona.
  - **Rodada 3:** a bola de demolição derruba a parede e aparecem bazuca, granada, dinamite, taco de beisebol e marreta. Quem é acertado em cheio pela explosão se desfaz em pedaços e volta inteiro depois.
- **Lobby novo:** todos esperam a luta dentro de uma academia de boxe, com saco de pancada, boneco de treino, armário para trocar a cor das luvas e do calção, e coisas para pegar, arremessar e quebrar.
- **Combate refeito:** jab, cruzado, gancho e uppercut com preparo e peso, socos no corpo, defesa, golpes em quem está caído, e dá para agarrar e arremessar quem desmaiou.
- **Terceira pessoa** na tecla **T**.
- **Sangue e hematomas** novos, com inchaço no rosto.
- **Torcida nova**, só de fãs de luta, e uma música por rodada.

**Mapas:** nesta versão só o **Ringue** está no jogo. Os outros nove mapas da v1.6 saíram para serem refeitos.

## Download

| Sistema | Download |
|---|---|
| 🪟 **Windows** | [**Baixar para Windows**](https://github.com/matheusmmh/bt-arquivo-2611/releases/latest/download/Brawl.Together.Windows.zip) |
| 🍎 **Mac** (Apple Silicon M1/M2/M3/M4 e Intel) | [**Baixar para Mac**](https://github.com/matheusmmh/bt-arquivo-2611/releases/latest/download/Brawl.Together.Mac.zip) |

Os arquivos ficam na página da [versão mais recente](https://github.com/matheusmmh/bt-arquivo-2611/releases/latest). As versões antigas continuam na lista de [versões](https://github.com/matheusmmh/bt-arquivo-2611/releases).

## Como abrir

**Windows**
Extraia o zip e abra `Brawl Together.exe` dentro da pasta.

**Mac**
1. Dê dois cliques no zip para extrair. Deixe a pasta `Brawl Together Mac` onde quiser (por exemplo em Aplicativos).
2. Como o jogo não é assinado pela Apple, o macOS bloqueia na primeira vez (diz que está "danificado" ou que é de "desenvolvedor não identificado"). Para liberar, abra o **Terminal**, digite `xattr -cr ` (com um espaço no final), arraste o `Brawl Together.app` para a janela do Terminal e aperte Enter.
3. Se ainda não abrir, rode também no Terminal `codesign --force --deep -s - `, arraste o `Brawl Together.app` de novo e aperte Enter.
4. Abra o `Brawl Together.app`. Na primeira vez o Mac pede permissão para o microfone (chat de voz).

## Controles

| Tecla | O que faz |
|---|---|
| **WASD** | andar |
| **Clique esquerdo / direito** | socar com a mão esquerda / direita |
| **Shift + clique** | cruzado |
| **Espaço + Shift + clique** | gancho |
| **Espaço + clique** | uppercut |
| **Espaço** | defender |
| **Ctrl** | abaixar |
| **E** | pegar e largar (com algo na mão, o clique arremessa) |
| **F** | usar (no lobby) |
| **T** | trocar entre primeira e terceira pessoa |
| **H** | mostrar os comandos no lobby |
| **F11** | tela cheia |

## Jogar online

- Todos os jogadores precisam estar na **mesma versão** (v1.11.1). As anteriores não conectam com ela.
- Deixe a **Steam aberta e logada** antes de abrir o jogo. Windows e Mac jogam juntos.
- Quem cria a sala escolhe o modo (**Equipes** ou **Todos**), de 2 a 8 lutadores e quantos bots, e começa a luta.
- Na mesma rede Wi-Fi também dá para jogar sem Steam.
- A sala dos seus **amigos da Steam** aparece em "Entrar em sala" em qualquer país. Se não aparecer: quem criou aperta **Esc** e vê o **código da sala**. O outro digita o código (ou o endereço do computador, na mesma rede).

## Computador fraco?

No menu, ligue **Gráficos leves (potato)**: modelos com bem menos polígonos e efeitos mais leves. As hitboxes não mudam.
