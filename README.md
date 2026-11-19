# Sismografia · NBR 9653 · US Vale Verde

Dashboard interativo de sismografia do desmonte com explosivos — vibração (PPV),
frequência dominante, sobrepressão acústica (airblast) e distância escalonada,
com conformidade avaliada conforme **NBR 9653:2018** (curva única PPV×frequência)
e referências internacionais (DIN 4150-3 e USBM RI 8507).

## Online
https://silvathiagoferreira.github.io/sismografia-us-vale-verde/

## Como funciona
- Site estático (HTML/CSS/JS + Chart.js via CDN), hospedado no GitHub Pages.
- Lê em tempo real a planilha de sismografia da US Vale Verde (Google Sheets, API gviz)
  — atualiza a cada acesso, sem servidor nem build.

## Fonte de dados
Base **ENX-BD-SISMO** (Google Sheets, aba "Sismografia") da US Vale Verde:
3025 eventos após deduplicação, jul/2020–nov/2026.
A planilha é substituída no Drive (mesmo ID); o site não lê arquivos locais.
"Exportar base de dados" gera `ENX-BD-SISMO_base_AAAAMMDD.csv`.
