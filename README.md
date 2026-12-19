# Mapa Interativo da Austrália — Death Stranding 2

Mapa interativo em alta resolução (**7.874 × 7.593 px** no desktop, com versões otimizadas para tablets e celulares) com os **297 marcadores** (16 categorias), tabela de coordenadas exatas em pixels e checklist salvo automaticamente no navegador (`localStorage`).

## Arquivos incluídos

- `index.html` — Aplicação interativa completa (zero dependências externas; funciona no GitHub Pages e também aberto localmente no navegador), com seleção automática da resolução ideal para desktop, tablets e celulares.
- `map.jpg` — Mapa da Austrália em alta resolução para desktop (`7874 × 7593 px`, JPEG progressivo).
- `map-tablet.jpg` — Mapa otimizado para tablets (`3600 × 3472 px`, JPEG progressivo).
- `map-mobile.jpg` — Mapa leve para celulares (`2400 × 2314 px`, JPEG progressivo).
- `atlas.png` — Atlas de ícones dos marcadores (`654 × 656 px`, RGBA).
- `markers-data.js` — Dados dos 297 marcadores + metadados das categorias carregados pelo `index.html`.
- `markers.csv` — Tabela completa em CSV (UTF-8 com BOM, compatível com Excel e Google Sheets) com `id`, `indicador`, `nome`, `categoria`, `categoria_en`, `grupo`, `x_px`, `y_px`, `x_pct`, `y_pct` e `descricao`.
- `markers.json` — Mesma tabela em formato JSON estruturado.

## Como publicar no GitHub Pages

1. Crie um novo repositório no GitHub (por exemplo, `ds2-mapa-australia`) — pode ser **Público** (GitHub Pages gratuito).
2. Faça o upload de **todos os arquivos desta pasta** diretamente na raiz do repositório (`index.html`, `map.jpg`, `map-tablet.jpg`, `map-mobile.jpg`, `atlas.png`, `markers-data.js`, `markers.csv`, `markers.json`, `README.md`).
   - Pelo navegador: clique em **Add file → Upload files**, arraste todos os arquivos descompactados e clique em **Commit changes**.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
5. Em **Branch**, escolha `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde cerca de 1 minuto e recarregue a página de **Settings → Pages** — o link publicado aparecerá no topo (no formato `https://seu-usuario.github.io/nome-do-repositorio/`).

## Recursos do mapa

- **Navegação fluida em qualquer tela:** zoom com a rodinha do mouse, arrastar para mover, pinça com dois dedos em celulares e tablets (iOS Safari, iPadOS Safari, Android Chrome e Firefox) e atalhos de teclado (`+`, `-`, `0` para resetar e `Esc` para fechar).
- **Sincronização nos dois sentidos:** clicar ou tocar em um marcador no mapa abre o balão de detalhes ao lado do ícone para marcar/desmarcar como concluído; tocar em um item na lista centraliza e dá zoom automático no marcador.
- **Checklist salvo no navegador:** cada check é gravado automaticamente em `localStorage` (`ds2_australia_completed_v1`), com botões para **Exportar** e **Importar** seu progresso em `.json` (útil para levar para outro navegador ou aparelho). Um indicador no canto inferior direito do mapa mostra quando foi o último salvamento.
- **Tabela de Coordenadas:** modal pesquisável e ordenável com os 297 marcadores, botão **Ver no mapa** e botão **Baixar CSV**.
