# Rosas

Landing page de Natal feita só de código: uma rosa de zeros e uns desabrocha diante de uma cortina, vira um buquê, a cortina se abre e se desfaz, e um campo de rosas aparece sob a lua. No fim o campo some e surge **Feliz Natal** com um coração.

Tudo é desenhado ao vivo em WebGL2, em um único `index.html`, sem bibliotecas gráficas, imagens ou etapa de build.

## Abrir

A página está em <https://mmojena.github.io/rosas/>. Para rodar no computador, sirva a pasta (abrindo o arquivo direto, a história funciona, mas o YouTube não libera a música):

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

A história começa no botão "abrir presente" (os navegadores só liberam som depois de um toque) e dura 42 segundos. Rolar a página avança ou volta, e a música acompanha. Com "reduzir movimento" ativo no sistema, "abrir sem música" deixa a história andar só pela rolagem.

## Música

*Solace*, de Txmy, tocada pelo player oficial do YouTube: o arquivo não fica neste repositório. As regras do YouTube pedem o player visível, sem nada por cima e com pelo menos 200×200 px. O segundo 0 da história cai no segundo 20 da faixa. O YouTube pode passar um anúncio antes: a história espera e começa junto com a música. Se a música não carregar, a história roda sem ela.

## Onde mexer

| O quê | Onde no `index.html` |
| --- | --- |
| Formato da cortina, pétala, papel e laço | `FORMAS` |
| Cores | `VS_SUP`, em "cor de cada matéria" |
| Movimento de câmera | `CAM` |
| Tempo de cada cena | função `quadro` |
| Música e ponto em que ela entra | `MUSICA` e `INICIO` |
| Mensagem final | `BITS` (cada bit aceso é um caractere) |
