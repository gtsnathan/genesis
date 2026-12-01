# 🌍 Gênesis — Simulador de Mundo

Um simulador de deus no estilo WorldBox, feito em HTML5 Canvas, num único arquivo e sem dependências. O mapa tem resolução maior que a do WorldBox, e os personagens são desenhados em vetor, então continuam nítidos com qualquer zoom.

## Recursos
- **Mundo procedural** de 640×400 células com relevo sombreado e biomas (oceano, praia, savana, selva, deserto, tundra, montanhas, neve e gelo polar)
- **4 raças:** Humanos, Elfos, Anões e Orcs. Cada povo funda vilas, constrói casas e plantações, cresce e coloniza novas terras
- **6 eras, da Pedra aos dias de hoje:** Idade da Pedra → Bronze → Medieval → Pólvora → Industrial → Moderna. As casas viram cabanas, depois casas de tijolo, fábricas e arranha-céus. As armas evoluem de clubes e lanças para espadas, mosquetes e fuzis. Surgem estradas, carros e aviões. Cada era dura pelo menos um século no jogo, e o **ritmo da história** (Lento, Normal ou Rápido) pode ser escolhido no painel de reinos 👑
- **Reinos e diplomacia:** guerras, tratados de paz, conquista de vilas e rebeliões
- **Natureza viva:** florestas que crescem, fogo que se espalha, chuva, ovelhas e lobos
- **Poderes divinos:** moldar o terreno, fogo, raio, meteoro, bênção, fazer um reino (ou todos) avançar de era, forçar guerra ou paz
- Ciclo de dia e noite com luzes nas casas, nuvens e brilho na água
- Funciona no PC e no celular (toque, pinça para zoom)

## Jogar online
🎮 **https://genesis.nathanmacioscik12.workers.dev/**

Também dá para jogar sem internet: é só abrir o `public/index.html` no navegador.

## Publicação (Cloudflare Workers)
O jogo é um site estático servido pelo Cloudflare Workers (veja o `wrangler.toml`). Com o repositório conectado ao Cloudflare, cada `git push` na branch `main` publica a nova versão automaticamente.

Para rodar e publicar localmente:
```bash
npm install
npm run dev      # testa em http://localhost:8787
npm run deploy   # publica no Cloudflare
```

## Controles

| Ação | PC | Celular |
|---|---|---|
| Usar poder | Clique / arrastar | Toque / arrastar |
| Zoom | Roda do mouse, `+` / `-` | Pinça com dois dedos |
| Mover câmera | Botão direito, WASD ou ✋ | Dois dedos ou ✋ |
| Pausar | Espaço ou `P` | ⏸ |

Feito por [@gtsnathan](https://github.com/gtsnathan).
