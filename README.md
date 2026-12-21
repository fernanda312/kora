# KORA — Malas e acessórios

Loja pronta a vender na SITIDY. O site fica na raiz deste repositório.

- `index.html` — loja: hero, categorias, coleção com filtros, saco, encomendas, contacto e chat
- `admin.html` — painel do comprador: marca, barra do topo, WhatsApp, taxa de entrega, textos, categorias, produtos, cartões e imagens por ficheiro, pedidos, clientes e chat
- `assets/` — imagens reais do site (12)
- `api/checkout-stk.js` — pagamento no site por M-Pesa via Zumbo (função de servidor)
- `supabase/migrations/0001_kora.sql` — tabelas de conteúdo, pedidos, clientes, chat e pagamentos

## Pagamento

Definir no servidor (nunca neste repositório): `ZUMBO_API_KEY`, `ZUMBO_MERCHANT_ID`, `ZUMBO_WALLET_MPESA` e `ZUMBO_WEBHOOK_SECRET`. Sem estas variáveis, o pagamento no site mostra que ainda não está ligado.

## Notas

- Até o Supabase estar ligado, o painel guarda edições, pedidos, clientes e chat no aparelho.
- Produtos, preços, taxa, contactos e WhatsApp são editáveis no painel.
