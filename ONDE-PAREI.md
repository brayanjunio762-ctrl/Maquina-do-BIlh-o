# Onde parei

Última sessão: 29/12/2026, à noite.

## Pronto e funcionando

- **Máquina** — roda de 12 balões a 88°/s, escudos de aço nos prêmios raros, balões vazios,
  som de catraca, inversão de giro, frases de erro medidas em graus, registro com código de entrega.
- **OBS** — instalado e configurado no PC de casa (`desktop-dlcsq35`):
  fonte Navegador apontando para `Downloads\maquina-de-baloes\index.html`,
  1080x1920, áudio pelo OBS, tela do OBS em 1080x1920, fonte ajustada.
- **TikFinity** — instalado, logado.
- **Conexão** — o overlay conectou no `ws://127.0.0.1:21213/`. Pill verde, "CONECTADO".

## Travado

**O perfil do TikTok não tem acesso a LIVE.** Precisa de 18 anos ou mais e 1.000 seguidores.
Sem live, nenhum presente chega, e a máquina não tem o que fazer.

**Destino da transmissão não configurado no OBS.** Falta Configurações → Transmissão,
que depende da chave, que depende da live liberada.

## Não testado

O caminho presente → lâmina nunca viu um presente de verdade. O leitor foi escrito em cima do
formato documentado do TikFinity e agora aceita também o formato aninhado, mas nenhum evento
real passou por ele ainda. A caixa de diagnóstico no painel existe justamente para isso.

Dá para testar sem live: TikFinity → aba **Ações** → criar uma ação ligada a um presente e
disparar o teste dela. Se o diagnóstico piscar, o caminho está provado.

## Próximos passos, em ordem

1. Testar o disparo pela aba Ações do TikFinity, sem precisar de live.
2. Escolher o caminho:
   - **Crescer até 1.000 seguidores** gravando a máquina pelo OBS (botão Iniciar gravação,
     grava sem transmitir) e cortando em vídeos curtos. Já sai em 1080x1920.
   - **Transmitir hoje em outra plataforma** — Twitch, Kick e YouTube não exigem seguidores
     para abrir transmissão. O motor escuta um WebSocket, e o Streamer.bot entrega eventos
     dessas três no mesmo formato. São poucas linhas no mapa de presentes.
3. Botar a câmera na cena do OBS, que hoje tem só a máquina em fundo preto.
4. Gravar 30 segundos de teste e assistir no celular, para conferir se figura e nome leem bem.
