# Rosas

Landing page de Natal feita só de código: uma rosa de zeros e uns desabrocha diante de uma cortina, vira um buquê, a cortina se abre e se desfaz, e um campo de rosas aparece sob a lua. No fim o campo some e surge **Feliz Natal** com um coração.

Tudo é desenhado ao vivo em WebGL2, em um único `index.html`, sem bibliotecas, imagens ou etapa de build.

## Abrir

A página está em <https://mmojena.github.io/rosas/>. Para ver no computador, abra o `index.html` em um navegador atual ou sirva a pasta:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

A história começa no botão "abrir presente" (os navegadores só liberam som depois de um toque) e dura 42 segundos. Rolar a página avança ou volta, e a música acompanha. Com "reduzir movimento" ativo no sistema, "abrir sem música" deixa a história andar só pela rolagem.

## Música

[I Walk With Ghosts](https://www.scottbuckley.com.au/library/i-walk-with-ghosts/), de Scott Buckley, lançada sob [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.pt-br). www.scottbuckley.com.au

O `musica.m4a` é um trecho dela, a partir do segundo 35, com entrada e saída suavizadas. O segundo 0 do arquivo é o segundo 0 da história, e a música cresce quando a cortina abre. O crédito na tela de abertura faz parte da licença: ao mexer na página, mantenha. Se a música não carregar, a história roda sem ela.

## Onde mexer

| O quê | Onde no `index.html` |
| --- | --- |
| Formato da cortina, pétala, papel e laço | `FORMAS` |
| Cores | `VS_SUP`, em "cor de cada matéria" |
| Movimento de câmera | `CAM` |
| Tempo de cada cena | função `quadro` |
| Música | arquivo `musica.m4a` e crédito em `#capa` |
| Mensagem final | `BITS` (cada bit aceso é um caractere) |
