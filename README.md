# Hand-Tracking AR User Interface

Base de visão computacional no navegador: a câmera reconhece o movimento da mão e mostra efeitos AR por cima do vídeo, em tempo real. Inspirado na demo "Hand-Tracking AR User Interface" do vídeo de referência (projetos de Computer Vision com Python/OpenCV), recriado para rodar direto no navegador, sem instalar nada.

**Testar online:** https://lpegomes.github.io/hand-tracking-ar/

## Gestos

| Gesto | O que acontece |
|---|---|
| **Palma aberta** (dedos espalhados) | Abre o HUD circular ciano com anel laranja, marcas de escala e número de confiança, seguindo a mão |
| **Pinça** (polegar + indicador juntos) | Círculo amarelo/laranja ao redor da mão com o texto "Pinch detected" |
| **Joinha** (só o polegar aparecendo, pra cima) | Explosão de confetes coloridos atrás de você, chovendo enquanto segurar o gesto |
| **Indicador pra cima** (só ele estendido) | Foguinho aceso na ponta do dedo, tremulando e soltando faíscas, seguindo a mão |

O esqueleto da mão é desenhado com pontos vermelhos e linhas brancas sobre o vídeo espelhado. A tela também mostra o gesto atual (`GESTURE: OPEN_PALM / PINCH / THUMB_UP / INDEX_UP / NONE`) e o FPS real.

## Emoção facial

Junto com os gestos, o site lê a expressão do rosto: uma caixa branca de cantos arredondados acompanha a cabeça e o rótulo acima mostra a estimativa com percentual, tipo `feliz (86%)`.

| Expressão | Leitura |
|---|---|
| Sorriso | **feliz** |
| Boca bem aberta | **surpreso** |
| Sobrancelhas franzidas, boca reta | **sério** |
| Rosto normal | **neutro** |

É uma estimativa feita no navegador a partir dos pontos do rosto (boca e sobrancelhas), não um diagnóstico. Tem um botão "Emoção facial: ligada/desligada" embaixo do vídeo para desligar se pesar no aparelho.

## Como funciona

- Tudo em um arquivo só: `index.html` (HTML + CSS + JavaScript).
- A câmera é acessada com `getUserMedia` e só liga depois que você clica em "Ligar câmera" e autoriza.
- O rastreamento da mão usa o [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) carregado via CDN (jsdelivr), que devolve 21 pontos (landmarks) da mão a cada frame.
- O rosto usa o MediaPipe FaceMesh (também via CDN), alternando os frames com o Hands para não pesar: um frame para cada modelo.
- Os gestos são reconhecidos a partir dos pontos da mão: distância entre polegar e indicador para a pinça, dedos estendidos para a palma aberta. A emoção vem dos pontos da boca e das sobrancelhas, com regras comentadas na função `reconhecerEmocao()`.
- Os efeitos são desenhados num `<canvas>` sobre o vídeo.
- **Privacidade:** o processamento é 100% local, no seu navegador. Nenhuma imagem sai do aparelho.
- Tem uma prévia sem câmera para ver os efeitos antes de liberar a permissão.

> A câmera do navegador só funciona em página HTTPS (ou `localhost`). Por isso o link do GitHub Pages funciona, mas abrir o arquivo direto do disco pode bloquear a câmera em alguns navegadores.

## Rodar localmente

```bash
# qualquer servidor estático serve, por exemplo:
npx serve .
# ou
python -m http.server 8000
```

Depois abra `http://localhost:8000` (ou a porta indicada).

## Expandir a base

O código está comentado em português nos pontos principais. Para adicionar um gesto novo:

1. Crie a regra de reconhecimento a partir dos landmarks (perto das funções de gesto).
2. Desenhe o efeito correspondente no canvas (perto das funções de desenho do HUD e da pinça).
3. Atualize a legenda de gestos na tela.

Ideias para continuar: punho fechado, gesto "V", deslizar a mão (swipe), duas mãos, desenho livre com o dedo, controle de música por gestos.
