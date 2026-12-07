# Animal World 3.1 — Vite

Jogo educativo de plataforma para praticar nomes de animais em inglês. Projeto feito com Vite + JavaScript puro.

## Publicar pelo navegador (sem VS Code)

1. Extraia este ZIP no computador.
2. No GitHub, abra o repositório do Animal World.
3. Envie os arquivos e pastas que estão dentro de `animal-world-vite`, substituindo os antigos. A estrutura deve manter `index.html`, `package.json` e a pasta `src`.
4. O Vercel fará um novo deploy automaticamente. Se precisar configurar manualmente:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`

Você não precisa executar `npm install` nem `npm run dev` para publicar pelo GitHub + Vercel. Esses comandos são apenas para testar localmente no computador com Node.js instalado.

## Controles

- Andar: `←` / `→` ou `A` / `D`
- Pular: `Espaço`, `W` ou `↑`
- Pausar: botão PAUSAR ou `Esc`
- Celular/tablet: botões na tela

## O que inclui

- 20 fases em quatro mundos: floresta, fazenda, oceano e safári.
- Letras para formar o nome do animal na ordem correta e letras distratoras nas fases mais avançadas.
- Barra superior mostrando o progresso das letras.
- Cronômetro de 20 segundos por fase.
- Obstáculos baixos para pular e inimigos que patrulham o caminho.
- Moedas, vidas, chave e porta de saída.
- Personagem desenhado continuamente; o desenho de cantos arredondados tem alternativa compatível para navegadores sem `CanvasRenderingContext2D.roundRect`.
