# Rosas

Landing page de Natal feita só de código: uma rosa de zeros e uns desabrocha diante de uma cortina, vira um buquê, a cortina se abre e se desfaz, e um campo de rosas aparece sob a lua. No fim o campo some e surge **Feliz Natal** com um coração.

Tudo é desenhado ao vivo em WebGL2, em um único `index.html`, sem bibliotecas, imagens ou etapa de build.

## Abrir

Abra o `index.html` em um navegador atual, ou sirva a pasta:

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

A história avança sozinha (42 segundos). Rolar a página avança ou volta. Com "reduzir movimento" ativo no sistema, ela só anda pela rolagem.

## Onde mexer

| O quê | Onde no `index.html` |
| --- | --- |
| Formato da cortina, pétala, papel e laço | `FORMAS` |
| Cores | `VS_SUP`, em "cor de cada matéria" |
| Movimento de câmera | `CAM` |
| Tempo de cada cena | função `quadro` |
| Mensagem final | `BITS` (cada bit aceso é um caractere) |
