# Como colocar no ar

## O que cada programa faz

| Programa | Papel |
| --- | --- |
| **OBS** | Monta a tela (câmera + máquina) e envia pro TikTok |
| **TikFinity** | Escuta a live e avisa a máquina quando chega presente |

Overlay exige computador. Do celular sozinho não dá.

## Instalação, uma vez só

1. Baixe o [OBS](https://obsproject.com/) e o [TikFinity](https://tikfinity.com/), os dois no mesmo PC.
2. No TikFinity, faça login e informe seu @ do TikTok. Deixe o app aberto durante toda a live.
3. No OBS: Fontes → **+** → **Navegador** → marque **Arquivo local** → use **Explorar**
   e escolha o `index.html`. O campo de caminho é somente leitura, tem que ser pelo Explorar.
4. Largura **1080**, altura **1920**, e marque **Controlar áudio via OBS**.
5. Configurações → Vídeo: resolução base e de saída em **1080x1920**.
6. Selecione a fonte e aperte **Ctrl+F** para ajustá-la à tela.
7. Com a fonte selecionada, clique em **Interagir**, aperte `C`, vá em
   **Entrada de eventos** e clique em **Conectar**. A pill no topo vira "CONECTADO" em verde.

## Onde fica a chave de transmissão

No TikTok normal, pelo navegador do computador — não no app do celular.

1. `tiktok.com` logado → **Go LIVE** na barra lateral → `livecenter.tiktok.com/producer`
2. Título e categoria → **Save & Go LIVE**
3. Role até o fim: **Server URL** e **Stream Key** aparecem ali

A chave só existe depois que a live começou, e o TikTok emite uma nova a cada transmissão.
Então: cria a live, pega a chave, cola no OBS, inicia. Nesse meio-tempo a live já está no ar
com a tela parada, então deixe tudo pronto antes.

Se os campos nunca aparecerem, a conta não tem liberação para software de terceiro.
Alternativa: TikTok LIVE Studio, que tem exigência menor.

## Teclas, dentro da fonte (botão Interagir)

| Tecla | O que faz |
| --- | --- |
| `C` | Abre e fecha o painel |
| `H` | Esconde tudo menos a roda |
| `M` | Liga e desliga o som |
| espaço | Dispara uma lâmina na mão |

## Quando a ponte cair no meio da live

Vai cair em algum momento: o TikFinity lê uma interface interna do TikTok, sem promessa de
estabilidade. A pill volta para "Desconectado" e os presentes param de mover a lâmina.

1. **Continue a live.** Avise o chat e dispare na mão pela barra de espaço.
2. Tente **Conectar** de novo no painel.
3. Veja se o TikFinity tem atualização.

Treine o modo manual antes, para não aprender ao vivo.

## Se o presente chegar e a lâmina não descer

Abra `C` → **Entrada de eventos** e olhe a caixa de diagnóstico. Ela mostra tudo que chega
pelo canal, com horário, tipo do evento e os nomes dos campos.

- **Evento apareceu, lâmina não desceu** → o formato mudou. Os nomes dos campos estão na tela.
- **Nada apareceu** → o problema é a ponte, não o jogo. Confira o TikFinity.
