# HANDOFF — Sistema de RPG (C.R.I.S.) & Livros de Campanha

Última atualização: 2026-12-20
Repositório: `https://github.com/Buguinha0202/Rpg-sistema.git`
Branches sincronizadas: `main` e `master` em `628b526` (antes deste handoff).

## Estado Atual do App Web

- **Servidor**: `server.js` (Express + Socket.io na porta `3000`).
  - `package.json` configurado com `"main": "server.js"` e `"start": "node server.js"`.
  - Responde `tv_solicitar_mapa_ativo` enviando mapa ativo, tokens, câmera e estado de standby.
- **Telas**:
  - `public/mestre.html` / `public/js/mestre.js`: controle do mestre (pensado para celular). Tem botão `Transmitir Mansão 2.5D` no topo do cockpit e aba **Cenários & Cômodos** + **Bestiário & Ameaças**.
  - `public/tv.html`: tela dos jogadores (tablet/TV), com overlay cinematográfico, banner de cena e *standees* com sombra no chão.
  - `public/jogador.html`: ficha do agente.
  - `index.html`: redirecionamento na raiz para `public/mestre.html`.
- **Banco de dados**: `campanhas.json` e `public/campanhas.json` (mantidos sincronizados).
- **Deploy**: GitHub Pages não suporta `server.js` + Socket.io em tempo real. Opções recomendadas: Render.com / Railway (nuvem) ou `node server.js` no Wi-Fi local.

## Material de Livros / PDFs já existente no repo

- Scripts geradores de PDF/HTML:
  - `build_sample_pdf.js`
  - `build_calibrated_pdf.js`
  - `build_ordem2_pdf.js`
- Amostra já gerada:
  - `Natal_Macabro_Amostra_Profissional.html`
  - `Natal_Macabro_Amostra_Profissional.pdf`
- Pasta de referências e materiais brutos: `Inspirações/` (contém livros de referência, além de fichas, handouts, mapas, tokens e músicas de *Ordem 2*).
- Script de integração PDF → sistema: `scripts/atualizar_campanha_pdf.js`.

## Assets gerados para "Natal Macabro — Ato II: A Casa Juno"

- `/uploads/casa_juno_salao.jpg` — Salão Principal & Lareira
- `/uploads/casa_juno_cozinha.jpg` — Cozinha dos Fundos (Ponto de Fuga)
- `/uploads/park_jae_yoon.jpg` — Ameaça: Park Jae-Yoon ("X")
- `/uploads/mansao_tipora.webp` — Mapa da mansão (substituiu URL antiga de cozinha do Unsplash)

Todos já estão registrados em `campanhas.json` e `public/campanhas.json` com cômodos, narrações, pins/evidências e ficha da ameaça no bestiário.

## Próximos Passos Sugeridos (Novo Chat — Livros de RPG)

1. Definir o escopo do livro/módulo (ex.: *Natal Macabro* completo ou *Ordem 2 / Ídolo da Pedra*) antes de gerar novas páginas.
2. Reaproveitar a estrutura visual de `Natal_Macabro_Amostra_Profissional.html` e os scripts `build_*.js` existentes.
3. Quando finalizar um ato/capítulo, rodar ou adaptar `scripts/atualizar_campanha_pdf.js` para injetar cenários, pistas e ameaças direto no app (`campanhas.json` + `public/campanhas.json`).
