# ByMartaAtelier

## Visão geral e estado atual

Montra de bordados, croché e lembranças artesanais personalizadas; apresenta catálogo, história da criadora e fluxo de pedido de orçamento.

## Arquitetura e decisões de desenvolvimento

HTML/CSS/JS sem build. Filtros por categoria, seleção automática da peça, deslocamento ao formulário e geração de mensagem mailto. O fluxo prioriza contacto personalizado em vez de checkout e inventário.

## Evolução e versões verificáveis

Homepage 5ce042b → CSS 083f567 → interatividade 7ca9fc0 → imagens 89176e4. Sem versão formal identificada.

Os identificadores acima correspondem a marcos no histórico Git, não necessariamente a releases publicadas. Consulte [o histórico completo](../../commits) para a sequência de alterações.

## Utilização, manutenção e limites

Abrir index.html ou servir com python -m http.server 8000. O envio depende do cliente de email; não confirma encomendas nem pagamentos. Validar imagens e contactos.

A disponibilidade do alojamento deve ser confirmada após mudanças de visibilidade do repositório. Esta revisão documental não constitui uma nova release nem uma execução de testes.
