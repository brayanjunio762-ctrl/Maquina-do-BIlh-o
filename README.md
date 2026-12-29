# Máquina de balões

Overlay de live: uma roda de balões gira e uma lâmina desce quando chega um presente.
Estoure o balão e ganhe o prêmio.

## Arquivos

| Arquivo | Para quê |
| --- | --- |
| `index.html` | O overlay. É este que entra no OBS como Browser Source (1080x1920). |
| `simulador.html` | A mesma máquina dentro de uma tela de celular, com botões de presente para testar sem estar ao vivo. |

## Como usar no OBS

1. Instale o [OBS](https://obsproject.com/) e o [TikFinity](https://tikfinity.com/), os dois no mesmo computador.
2. No TikFinity, informe o seu @ do TikTok e deixe o app aberto.
3. No OBS: Fontes → **+** → **Navegador** → marque **Arquivo local** → aponte para `index.html`.
4. Largura 1080, altura 1920. Marque **Controlar áudio pelo OBS**.
5. Clique em **Interagir** na fonte e aperte `C` → **Entrada de eventos** → **Conectar**.
   A pill no topo vira "Conectado".

A conexão usa `ws://127.0.0.1:21213/`, que é o canal local do TikFinity. Por isso só
funciona com o arquivo salvo no disco — numa página hospedada o navegador bloqueia.

## Teclas

| Tecla | O que faz |
| --- | --- |
| `C` | Abre e fecha o painel |
| `H` | Esconde tudo menos a roda |
| `M` | Liga e desliga o som |
| espaço | Dispara uma lâmina na mão |

## Painel

- **Lâminas por presente** — qual presente dispara qual lâmina
- **Dificuldade** — abertura da lâmina, tamanho do balão, fresta do escudo, vagas vazias,
  com a tabela de chance recalculando ao vivo
- **Prêmios da roda** — `nome | raridade | figura | escudos | prêmio`
- **Entrada de eventos** — endereço do WebSocket e comando de lâmina grátis no chat

## Como o jogo funciona

Os balões são os presentes do TikTok, e o tamanho segue o preço: Rosa é o maior e mais
fácil, Universo é o menor de todos. O que sai de dentro é o prêmio entregue na hora —
dueto, moderador, co-host, salve.

O golpe resolve num instante só, no frame em que a lâmina chega no fundo, então a
velocidade da roda é espetáculo e não vantagem. Os prêmios raros ficam entre duas chapas
de aço que só facão e motosserra danificam; escudo quebrado reabre por 45 segundos.

Balões cinzas são vazios e não valem nada — e são os maiores da roda.

## Decisões de desenho

- O `!lamina` no chat dispara a mesma lâmina do maior presente: presente compra
  espetáculo, não chance melhor.
- A tabela de chance fica visível, para o chat conferir que a roda não é armada.
- "Foi quase" só aparece quando o erro foi mesmo pequeno, medido em graus.
- O som é de fliperama, não de caça-níquel.
