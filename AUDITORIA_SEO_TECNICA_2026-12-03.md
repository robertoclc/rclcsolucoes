# Auditoria técnica SEO — RCLC – Soluções

Data: 03/12/2026  
Base analisada: `rclcsolucoes (2).zip` enviado nesta conversa.  
Site público: https://rclcsolucoes.com.br/

## Resultado por item

| Nº | Verificação | Resultado | Observações |
|---:|---|---|---|
| 1 | Páginas renderizadas no servidor | Aprovado com ressalva | Astro gera HTML estático no build (SSG). O conteúdo não depende de renderização exclusiva no navegador; não é SSR dinâmico por requisição. |
| 2 | Links com `<a href>`, não botão | Aprovado | Não há elementos `<button>` nas páginas/componentes analisados. Navegação e CTAs são links. |
| 3 | Nenhuma URL com `#` | Corrigido | Foram removidos os fragmentos dos links internos encontrados. Não restaram `href` com `#` no código Astro. |
| 4 | Sitemap criado | Aprovado | `@astrojs/sitemap` gera `sitemap-index.xml` e `sitemap-0.xml`. O robots.txt aponta para o índice. Não existe arquivo com o nome literal `/sitemap.xml`; o índice é um formato válido. |
| 5 | robots.txt sem bloquear Google, CSS e JS | Aprovado | `User-agent: *` e `Allow: /`; sitemap declarado. |
| 6 | Nenhum noindex esquecido | Corrigido | As páginas normais usam `index, follow`; a página 404 usa `noindex, follow`, intencionalmente. |
| 7 | Sem redirecionamento em cadeia (301) | Pendente de validação externa | Não há regras de redirecionamento no código/repositório analisado. Regras do painel Cloudflare, domínio www, HTTP/HTTPS e regras antigas precisam ser conferidas no painel. Não inventei regras sem conhecer os destinos. |
| 8 | Página inexistente responde 404, não 200 | Aprovado no teste público | Uma URL aleatória inexistente foi consultada e respondeu HTTP 404. A configuração Cloudflare do projeto também define `not_found_handling = "404-page"`. |
| 9 | `<title>` único em cada página | Aprovado no código | 26 arquivos de páginas Astro, com 26 títulos distintos. A rota 404 tem título próprio. |
| 10 | rel=canonical em todas | Corrigido/validado no código | O layout compartilhado gera canonical para páginas normais. A página 404 foi excluída do canonical por não ser uma página indexável. |
| 11 | Schema Organization/LocalBusiness e sameAs | Aprovado com confirmação pendente | Schema `Organization` no layout, com Facebook, Instagram, LinkedIn, X e YouTube. Confirmar que os cinco endereços continuam sendo os perfis oficiais. |
| 12 | Nenhuma página órfã | Aprovado por inspeção da estrutura | Navegação global, componente de serviços, portfólio e listagem de artigos fazem ligações internas às páginas correspondentes. |
| 13 | Alt text descritivo | Corrigido/validado no código | Imagens de conteúdo têm texto alternativo; ícones sociais têm `alt=""` intencional porque o link pai já tem `aria-label`. Foram incluídas dimensões intrínsecas para evitar deslocamentos. |
| 14 | LCP até 2,5 s | Pendente de medição | Otimização de imagens aplicada, mas o valor real deve ser medido após publicação em PageSpeed Insights/CrUX. |
| 15 | INP até 200 ms | Pendente de medição | Não é possível certificar sem dados de campo ou teste de interação. |
| 16 | CLS até 0,1 | Pendente de medição | Dimensões foram acrescentadas às imagens estáticas; é necessário medir a página publicada. |
| 17 | Fatos dos textos conferidos | Pendente de revisão factual | A auditoria de código não comprova todas as afirmações comerciais e informativas. Não foram inventados dados para preencher lacunas. Conferir afirmações com documentação oficial e informações fornecidas pela RCLC. |
| 18 | Nada de página em massa | Aprovado por inspeção estrutural | 25 URLs no sitemap; páginas de serviço e projetos têm arquivos individuais. Há 10 páginas individuais de portfólio e um artigo publicado. Não foi encontrado gerador de páginas em massa. |
| 19 | Bio do autor nos artigos | Corrigido parcialmente | Foi incluída apresentação da equipe editorial da RCLC – Soluções, sem inventar nome, formação ou credenciais de uma pessoa. Se o autor for uma pessoa física, será necessária uma biografia fornecida/confirmada pela RCLC. |
| 20 | URLs para Inspeção de URL | Listadas abaixo | Relação extraída do sitemap público consultado. |

## Alterações aplicadas no código

- Links internos com fragmentos foram convertidos para páginas de destino completas.
- Página 404 configurada com `noindex, follow` e sem canonical.
- Identificação textual da marca atualizada para “RCLC – Soluções” nos componentes e textos alterados.
- Apresentação da equipe editorial acrescentada ao artigo.
- Título da listagem de artigos alinhado ao título real do artigo.
- 17 imagens convertidas de PNG para WebP, mantendo os arquivos originais no diretório público.
- Dimensões `width` e `height` adicionadas às imagens estáticas que não as possuíam.
- Componente de boas-vindas padrão do Astro, sem uso em nenhuma página, removido junto com os SVGs de demonstração.
- Requisito mínimo de Node atualizado para `>=22.23.4` em `package.json` e `package-lock.json`.

## O que ainda depende de validação/publicação

1. Executar `npm ci` e `npm run build` usando Node 22.23.4 ou superior.
2. Publicar as alterações e conferir se o deployment da Cloudflare concluiu sem erros.
3. Conferir as regras de redirect no painel Cloudflare e testar HTTP/HTTPS, www e URLs antigas. Aplicar 301 somente para destinos confirmados.
4. Enviar a nova versão do sitemap ao Search Console, se necessário, e testar as URLs abaixo.
5. Medir LCP, INP e CLS após a publicação, em mobile e desktop.
6. Revisar fatos do artigo e textos comerciais com fontes oficiais e dados confirmados pela RCLC.
7. Substituir os arquivos de logomarca: a imagem atualmente usada ainda contém visualmente a expressão antiga “Soluções Gerenciais”. O texto alternativo foi atualizado, mas a arte precisa ser fornecida pela RCLC.
8. Confirmar que Facebook, Instagram, LinkedIn, X e YouTube listados no schema continuam sendo os perfis oficiais.
9. Confirmar se a assinatura editorial será da equipe ou de uma pessoa física; se for pessoa física, fornecer nome e biografia.

## URLs do sitemap para Inspeção de URL

1. https://rclcsolucoes.com.br/
2. https://rclcsolucoes.com.br/artes-materiais-graficos
3. https://rclcsolucoes.com.br/artigos
4. https://rclcsolucoes.com.br/artigos/google-servicos
5. https://rclcsolucoes.com.br/cardapios-catalogos-apresentacoes
6. https://rclcsolucoes.com.br/contato
7. https://rclcsolucoes.com.br/conteudo-para-redes-sociais
8. https://rclcsolucoes.com.br/criacao-de-sites
9. https://rclcsolucoes.com.br/faq
10. https://rclcsolucoes.com.br/identidade-visual
11. https://rclcsolucoes.com.br/integracao-canais-atendimento
12. https://rclcsolucoes.com.br/perfil-da-empresa-no-google
13. https://rclcsolucoes.com.br/portfolio
14. https://rclcsolucoes.com.br/portfolio/bijucas-tour
15. https://rclcsolucoes.com.br/portfolio/bistro-dos-sabores
16. https://rclcsolucoes.com.br/portfolio/casa-jardim-piscina-360
17. https://rclcsolucoes.com.br/portfolio/cuide-me
18. https://rclcsolucoes.com.br/portfolio/dossie-da-eternidade
19. https://rclcsolucoes.com.br/portfolio/flashes-inteligentes
20. https://rclcsolucoes.com.br/portfolio/mamaeeo-intercambio
21. https://rclcsolucoes.com.br/portfolio/mr-d-crash-recovery
22. https://rclcsolucoes.com.br/portfolio/quiztimeplay
23. https://rclcsolucoes.com.br/portfolio/scientia-essencial
24. https://rclcsolucoes.com.br/servicos
25. https://rclcsolucoes.com.br/sobre

## Testes públicos feitos antes da publicação das correções

- Página inicial: HTTP 200; title, description, robots e canonical presentes.
- Artigo: HTTP 200; title e robots presentes.
- `robots.txt`: HTTP 200; permite rastreamento e aponta para `sitemap-index.xml`.
- `sitemap-index.xml`: HTTP 200; aponta para `sitemap-0.xml`.
- URL aleatória inexistente: HTTP 404.

Estes testes descrevem a versão pública consultada antes de publicar as alterações deste pacote. Não representam uma validação da nova versão.

## Build

A tentativa de build neste ambiente foi bloqueada antes da compilação porque o Node disponível é 22.16.0 e o Astro instalado exige Node >=22.23.4. A versão mínima declarada no projeto foi atualizada para refletir essa exigência. O build permanece não validado.
