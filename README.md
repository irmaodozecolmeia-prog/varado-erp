# Varado ERP

Gestão de vendas, etiquetas e lucro do Mercado Livre, Shopee e TikTok Shop.

**Versão 0.1 — modo demonstração.** Os pedidos são de exemplo. Custos, impostos e etiquetas impressas ficam salvos no navegador de cada aparelho.

## Telas

- **Painel**: faturamento, pedidos, lucro, margem, lucro por dia, por marketplace, o que falta enviar e produtos que mais lucram.
- **Vendas**: todos os pedidos, com filtro por marketplace e status, busca e o custo de cada venda aberto na hora.
- **Etiquetas**: seleção em lote agrupada por tipo de envio, impressão em térmica 10x15 ou A4 (4 por folha), lista de separação e desfazer.
- **Lucro**: seus custos (comissões, tarifas, Flex, imposto, embalagem, fixos e Ads), conta do mês, lucro por marketplace e por produto, com aviso de prejuízo.
- **Contas**: nome e endereço da loja para a etiqueta. A conexão com os marketplaces entra na próxima versão.

## Arquivos

- `index.html`: o aplicativo inteiro
- `manifest.webmanifest`, `icon-192.png`, `icon-512.png`: permitem instalar no celular ("Adicionar à tela inicial")

## Publicar no GitHub Pages

1. Envie estes arquivos para a raiz do repositório.
2. Abra Settings › Pages, em "Source" escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e clique em Save.
3. Em 1 ou 2 minutos o site fica em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
