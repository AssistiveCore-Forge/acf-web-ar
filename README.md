# acf-web-ar

Página web que abre a câmera do celular e mostra uma mensagem natalina flutuando
em realidade aumentada logo acima do chaveiro. Feita com A-Frame 1.5 + MindAR 1.2.5
(rastreamento por imagem), sem instalar nada: é só HTML estático.

## 1. Gerar o alvo do chaveiro (uma vez)

O MindAR reconhece o chaveiro a partir de uma foto dele.

1. Tire uma foto do chaveiro de frente, bem iluminado, com fundo liso, e recorte
   deixando só o chaveiro (formato quadrado ou próximo disso funciona melhor).
2. Abra o compilador oficial: https://hiukim.github.io/mind-ar-js-doc/tools/compile
3. Envie a foto, clique em **Start** e depois em **Download compiled**.
4. Salve o arquivo baixado como `targets/chaveiro.mind` nesta pasta.

Dica: o rastreamento depende de detalhes visuais (cantos, texturas, contraste).
Um chaveiro liso de uma cor só é difícil de reconhecer. Relevo com sombra,
duas cores ou um adesivo/estampa melhoram muito.

## 2. Editar a mensagem

No topo de `index.html`, altere o objeto `MENSAGEM` (título, subtítulo, assinatura).
Para mudar a altura da mensagem acima do chaveiro, ajuste `position="0 0.75 0.1"`
(1 unidade = largura da foto do alvo).

## 3. Testar

A câmera só funciona em `https://` (ou `localhost`). Opções:

- **No PC:** `npx serve .` e abra `http://localhost:3000` (use a webcam).
- **No celular:** publique em um host HTTPS (GitHub Pages, Netlify, Vercel) e abra a URL.

## Arquivos

- `index.html` — a página AR
- `targets/chaveiro.mind` — alvo compilado (você gera no passo 1)
