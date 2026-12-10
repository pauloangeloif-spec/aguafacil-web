# ÁguaFácil — Distribuidora de água mineral
Site acadêmico de um negócio fictício de distribuição de garrafões de 20 L em Penaforte e Salgueiro.

## Justificativa
O tema permite representar um negócio local e demonstrar como um catálogo digital simplifica a preparação de pedidos. Complementa o tema ÁguaFácil de Banco de Dados e POO, mas não possui integração com aquele sistema.

## Fluxo de desenvolvimento
Nesta versão, o planejamento definiu quatro páginas, identidade visual azul e recursos de catálogo e carrinho. A implementação foi gerada com auxílio do ChatGPT, separando HTML, CSS e JavaScript. A revisão pelo aluno, os testes no navegador e a publicação ainda precisam ser realizados. Atualize esta seção após executar essas etapas, registrando o que realmente fez.

## Ferramentas utilizadas
- HTML5: estrutura semântica das páginas.
- CSS3: identidade visual e ajustes responsivos.
- Bootstrap 5.3.3 via CDN: grid, menu, carrossel, cards, formulários e accordion.
- JavaScript: filtros, carrinho, cálculo, validação e resumo.
- LocalStorage: persistência do carrinho e tema.
- ChatGPT (OpenAI): planejamento, geração inicial dos códigos, ilustração SVG e documentação.
- GitHub e Vercel: ferramentas previstas para versionamento e hospedagem, ainda não publicadas.

## Executar
Abra index.html em um navegador ou use um servidor local (por exemplo, Live Server no VS Code). A conexão com internet é necessária para carregar o Bootstrap via CDN.

## Estrutura
- index.html: início
- produtos.html: catálogo e pedido
- sobre.html: informações da empresa
- contato.html: formulário de contato e FAQ
- css/style.css: estilos
- js/script.js: interações
- img/garrafao.svg: ilustração local

## Publicação
Crie um repositório público no GitHub e envie o conteúdo desta pasta. Na Vercel, importe o repositório, escolha Other como framework e faça Deploy sem comando de build.

## Links de entrega
- GitHub: preencher após publicação
- Vercel: preencher após publicação

## Testes a realizar
Verifique navegação, menu móvel, filtros, soma de quantidades, total, persistência após recarregar, tema, validação e cópia do resumo.

## Limitações
Preços fictícios. Registra pedidos e mensagens quando o banco está configurado. Não processa pagamentos nem controla vasilhames vazios. Utilize dados fictícios.

## Versão 2.0 — banco e identidade visual
O ChatGPT auxiliou na revisão do CSS, imagens locais PNG/SVG, persistência do tema, API JavaScript e SQL. O design usa como inspiração visual a referência Drops Water Tracker, de Aashifa Sheikh, fornecida pelo aluno; não reproduz as telas do aplicativo. O aluno deve revisar e registrar os testes e publicação que efetivamente realizar.

### Configuração na Vercel
1. Envie o conteúdo desta pasta ao GitHub, incluindo `api`, `lib`, `db` e `package.json`.
2. Importe o repositório na Vercel com preset Other, raiz do projeto e sem comando de build personalizado.
3. Crie um projeto separado no Supabase. No SQL Editor execute `db/schema.sql`. Em Connect, selecione Transaction pooler (porta 6543) e copie a URI PostgreSQL, substituindo o marcador de senha pela senha do banco (codificada para URL se necessário).
4. Em Settings > Environment Variables na Vercel, configure `DATABASE_URL` com a URI do Transaction pooler do Supabase. Não publique a senha no GitHub. Faça novo deploy.
5. Abra Produtos, adicione um item e registre um pedido fictício. Confira no SQL Editor: `SELECT * FROM pedidos;` e `SELECT * FROM itens_pedido;`. Teste também Contato e `SELECT * FROM mensagens;`.

A interface pode ser aberta com Live Server, mas a API só funciona em ambiente Vercel ou com `npx vercel dev` e DATABASE_URL configurada. O catálogo é fixo no código; preços são conferidos no servidor e armazenados em centavos. O banco é independente do MySQL do projeto Java. Não há cobrança, painel administrativo ou autenticação; use apenas dados fictícios. Antes de uso comercial, implemente proteção contra abuso, política de privacidade e controles de acesso. O deploy e os testes com banco real ainda precisam ser realizados.

## Versão 2.1 — Supabase
O ChatGPT adaptou o driver para postgres.js, desativou prepared statements para compatibilidade com o transaction pooler e adicionou RLS e revogação de acesso público às tabelas. A conexão privada é usada apenas pelas funções da Vercel. Não é necessário configurar chaves anon ou service_role. A conexão real e os testes de navegador ainda não foram executados.
