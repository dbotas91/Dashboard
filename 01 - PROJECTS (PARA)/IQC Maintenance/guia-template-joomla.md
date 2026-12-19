# Template Joomla `iqcblog`

Template do site (frontend) da Igreja em Quinta do Conde. Feito para Joomla 5/6, mobile first, sem fontes externas nem CDNs. Todos os estilos e scripts são locais.

- **Nome:** `iqcblog`
- **Tipo:** template de site (client `site`)
- **Versão do template:** 1.0.0 (`templateDetails.xml`)
- **Autor:** Igreja em Quinta do Conde
- **Licença:** GNU/GPL v2 ou posterior

---

## 1. O que foi criado

### Ficheiros principais

| Ficheiro | Função |
| --- | --- |
| `templateDetails.xml` | Manifesto do template. Declara ficheiros, posições de módulos, línguas e parâmetros. |
| `index.php` | Estrutura da página: cabeçalho, menu, hero, conteúdo, barra lateral, rodapé e botão voltar ao topo. |
| `component.php` | Página limpa usada por janelas modais e `tmpl=component`. |
| `error.php` | Página de erro 404 e erro genérico. |
| `offline.php` | Página de site em manutenção com formulário de login. |
| `joomla.asset.json` | Registo dos assets (`iqcblog.style`, `iqcblog.script`, preset `template.iqcblog`). |
| `css/template.css` | Todos os estilos do site, organizados em 13 secções. |
| `css/offline.css` | Estilos adicionais da página offline. |
| `js/template.js` | Interações: menu, botão voltar ao topo, barra de progresso de leitura e ano automático. |
| `images/favicon.svg` | Favicon do site. |
| `language/` | Traduções `pt-PT` e `en-GB` (interface do template e parâmetros). |

### Overrides em `html/`

- `com_content/article/default.php` — página de artigo, com tempo de leitura e barra de progresso.
- `com_content/category/blog.php` e `blog_item.php` — listagem de artigos em grelha.
- `com_content/featured/default.php` e `default_item.php` — artigos em destaque.
- `layouts/joomla/pagination/link.php` — links de paginação.
- `mod_breadcrumbs/default.php` — breadcrumbs sem entradas duplicadas.
- `mod_finder/default.php` — caixa de pesquisa personalizada em `.site-search`, com:
  - placeholder e rótulo traduzidos;
  - botão de submeter com ícone SVG;
  - sugestões automáticas via Awesomplete (opção do módulo `mod_finder`).

### Parâmetros do template

Definidos em `templateDetails.xml` e lidos em `index.php`:

| Parâmetro | Efeito |
| --- | --- |
| `logoFile` | Imagem do logótipo. Vazio mostra o nome do site em texto. |
| `siteTitle` | Substitui o nome global do site ao lado do logótipo. |
| `tagline` | Frase curta usada no hero da página inicial e no rodapé. |
| `showHero` | Mostra o hero na página inicial. |
| `stickyHeader` | Cabeçalho fixo no topo. |
| `backTop` | Botão "voltar ao topo". |
| `showReadingTime` | Tempo estimado de leitura nos cartões e nos artigos. |
| `colorScheme` | Paleta: `warm`, `forest` ou `ocean`. |
| `fluidContainer` | Largura fixa (1180px) ou fluida (1440px). |
| `footerNote` | Texto curto na barra inferior do rodapé. |

### Posições de módulos

`nav`, `search`, `breadcrumbs`, `hero`, `sidebar`, `main-top`, `main-bottom`, `footer`, `bottom-a`, `bottom-b`, `debug`.

### Secções de `css/template.css`

1. Design tokens (`:root`)
2. Base
3. Header e navegação
4. Breadcrumbs
5. Home hero
6. Layout principal e barra lateral
7. Listagem do blog
8. Paginação
9. Artigo único
10. Formulários e UI do Joomla
11. Rodapé e voltar ao topo
12. Páginas de erro e offline
13. Responsivo

### Comportamento mobile first

- O botão hambúrguer está **sempre** visível, em telemóvel e desktop.
- O menu abre em **ecrã inteiro** (overlay `position: fixed; inset: 0`) e substitui a navegação visível.
- Dentro do menu, a **pesquisa aparece primeiro**, no topo, seguida dos itens de navegação.
- A pesquisa ocupa 100% da largura. A regra `.search-box .awesomplete` estica o wrapper criado pelo Awesomplete; sem ela o input encolhia ao conteúdo.
- Submenus funcionam em acordeão. Dependem do JS do `mod_menu` do Joomla (atributos `aria-expanded` no botão e `aria-hidden` na lista).
- `body.nav-open` bloqueia o scroll enquanto o menu está aberto.
- O menu fecha ao clicar num link, ao premir `Escape` ou ao clicar novamente no botão.
- O CSS não tem regras de navegação dentro de `@media`: o comportamento é igual em todos os ecrãs.

### JavaScript (`js/template.js`)

- Abrir/fechar o menu (`aria-expanded`, `.is-open`, `body.nav-open`).
- Fechar com `Escape` e devolver o foco ao botão.
- Fechar ao escolher um link dentro do menu.
- Mostrar o botão voltar ao topo depois de 600px de scroll.
- Atualizar a barra de progresso de leitura nos artigos.
- Atualizar o ano no rodapé (`[data-current-year]`).

Não há handler de `resize` para o menu: o layout é o mesmo em todos os tamanhos.

---

## 2. Guia de manutenção

### Alterar cores ou medidas

Edita as variáveis em `:root`, no início de `css/template.css` (`--bg`, `--surface`, `--brand`, `--max-width`, etc.). As paletas alternativas (`palette-warm`, `palette-forest`, `palette-ocean`) estão na mesma secção. Não é necessário mexer no HTML.

### Alterar textos da interface

Os textos do template estão em:

- `language/pt-PT/tpl_iqcblog.ini`
- `language/en-GB/tpl_iqcblog.ini`

Usa sempre `Text::_('TPL_IQCBLOG_...')` no PHP. Os textos dos parâmetros estão em `language/*/tpl_iqcblog.sys.ini`.

### Alterar o HTML base

O `index.php` concentra a estrutura. Pontos úteis:

- Cabeçalho e menu: bloco `<header class="site-header ...">`.
- Ordem dentro do menu: `.header__search` antes de `.primary-nav`. Se precisares de mudar a ordem, move os blocos no PHP.
- Hero da página inicial: aparece quando `$isHome && $showHero` e mostra até 4 filhos diretos do item de menu ativo.
- Rodapé: usa a posição `footer`. Se estiver vazia, mostra o logótipo e a tagline.

### Página inicial: número de artigos

A página inicial é um item de menu com **Blog Layout**. O template não decide quantos artigos aparecem; isso vem do item de menu.

Configuração usada hoje (home, item de menu `Portão`):

| Opção | Valor |
| --- | --- |
| Leading Articles | 1 (o artigo do dia) |
| Intro Articles | 3 |
| Columns | 3 |
| Links | 0 |
| Pagination | 2 (mostrar) |

Resultado: 1 artigo em destaque, 3 artigos em grelha de 3 colunas, e no fim a navegação para artigos anteriores.

Para mudar o número de artigos:

1. **Menus → Main Menu → Portão**.
2. Aba **Blog Layout**.
3. Muda **Intro Articles** (e **Columns**, se quiseres menos colunas).
4. Grava.

Se alterares só na base de dados, é a coluna `num_intro_articles` da tabela `#__menu` (prefixo `fzvai_`), no registo do item de menu.

### Barra lateral: ordem dos módulos

Os módulos laterais ficam todos na posição `sidebar`. A ordem de cima para baixo segue o campo `ordering` de cada módulo.

Ordem atual na página inicial:

1. **Últimos Artigos** (`mod_articles_latest`, id 107)
2. **Eventos** (`mod_custom`, id 113)

Para trocar a ordem:

1. **Conteúdo → Módulos**.
2. Filtra por posição `sidebar`.
3. Usa as setas de ordem na coluna **Ordem**.

Equivalente em base de dados: trocar os valores de `ordering` dos dois módulos na tabela `#__modules`. Depois, limpa o cache do Joomla.

### Alterar estilos

Segue a ordem das secções do CSS. Evita adicionar regras fora da secção correspondente. Usa as variáveis de `:root` em vez de cores fixas.

### Cache do browser

Sempre que alterares `css/template.css` ou `js/template.js`, sobe a `"version"` do asset em `joomla.asset.json` (por exemplo de `1.1.1` para `1.1.2`). Assim o Joomla muda o `?versão=` no URL e o browser carrega a versão nova.

Se alterares apenas PHP, limpa o cache do Joomla em **Sistema → Limpar cache** (ou **Global Check-in**, se aplicável).

### Atualizar overrides

Os overrides em `html/` copiam layouts do Joomla. Depois de uma atualização grande do Joomla, compara-os com os originais em `components/` e `modules/` para não perder correções de segurança.

### Testar depois de alterações

1. Abre a página inicial em telemóvel e em desktop.
2. Confirma que só o hambúrguer está visível.
3. Abre o menu: pesquisa no topo, itens na ordem original, submenus a abrir/fechar.
4. Confirma que a pesquisa ocupa toda a largura do menu.
5. Fecha o menu com `Escape` e ao clicar num link.
6. Na página inicial, confirma 1 artigo em destaque, 3 artigos em grelha e a paginação no fim.
7. Na barra lateral, confirma que `Últimos Artigos` aparece acima de `Eventos`.
8. Testa um artigo: barra de progresso e tempo de leitura.

---

## 3. Guia de instalação no servidor Joomla

### Requisitos

- Joomla 5 ou 6.
- PHP compatível com a versão do Joomla.
- Acesso de super utilizador ao administrador.
- Escrita em `templates/` (ou instalação por zip).

### Opção A — Instalar por pacote ZIP (recomendado)

No servidor ou na tua máquina, cria o zip com a pasta do template:

```bash
zip -r iqcblog.zip iqcblog -x '*.DS_Store' -x '*README.md'
```

Usa o ficheiro gerado (na pasta `templates/` do projecto, o zip deve conter a pasta `iqcblog/`).

1. Entra no administrador do Joomla.
2. Vai a **Sistema → Instalar → Extensões** (ou **Extensions → Install**).
3. Em **Enviar ficheiro do pacote**, escolhe `iqcblog.zip`.
4. Confirma a mensagem de instalação com sucesso.

### Opção B — Copiar a pasta para o servidor

1. Copia `templates/iqcblog` para `<raiz-do-joomla>/templates/iqcblog`.
2. Verifica que o dono e as permissões permitem leitura pelo Apache/PHP.
3. No administrador, vai a **Sistema → Descobrir** e clica em **Descobrir**.
4. Seleciona `iqcblog` e instala.

### Ativar o template

1. Vai a **Sistema → Estilos de template** (Site).
2. Seleciona `iqcblog - Default` (o estilo criado na instalação).
3. Clica em **Definir como predefinido**.
4. Ajusta os parâmetros do template (logótipo, título, tagline, paleta, etc.) e grava.

### Módulos necessários

O template só mostra os blocos cujas posições tenham módulos publicados.

| Posição | Módulo aconselhado | Notas |
| --- | --- | --- |
| `nav` | `mod_menu` | Menu principal. O layout acordeão usa o JS do `mod_menu`. |
| `search` | `mod_finder` | Pesquisa. Pode ativar sugestões automáticas (Awesomplete). |
| `breadcrumbs` | `mod_breadcrumbs` | Opcional. |
| `footer` | Módulos de rodapé | Opcional. Sem módulos, o rodapé mostra o logótipo e a tagline. |
| `sidebar` | Módulos laterais | Opcional. Ativa o layout com barra lateral. A ordem dos módulos segue o `ordering`. No site: `Últimos Artigos` e depois `Eventos`. |
| `hero` | Módulos do hero | Opcional. |
| `main-top`, `main-bottom` | Módulos de conteúdo | Opcional. |
| `bottom-a`, `bottom-b` | Módulos extra do rodapé | Opcional. |

Passos para o menu:

1. **Conteúdo → Módulos do site → Novo → Menu**.
2. Escolhe o menu (por exemplo `Main Menu`).
3. Posição: `nav`.
4. Layout: `Default` (o submenu abre com o botão acordeão do `mod_menu`).
5. Publica e testa os submenus.

Passos para a pesquisa:

1. **Conteúdo → Módulos do site → Novo → Pesquisar** (`mod_finder`).
2. Posição: `search`.
3. Publica.

### Verificação final

1. Abre o site em `https://o-teu-dominio/`.
2. Faz refresh forçado (`Ctrl+F5`) para ignorar cache antiga.
3. Confirma menu hambúrguer, menu em ecrã inteiro, pesquisa no topo em largura total e submenus a funcionar.
4. Confirma o logótipo e o favicon carregam.

### Se algo não aparecer

- **CSS antigo:** sobe a `"version"` em `joomla.asset.json` e limpa o cache do Joomla.
- **Menu sem estilos:** confirma que ativaste o template e que o módulo está em `nav`.
- **Submenus não abrem:** confirma que o módulo `mod_menu` usa o layout adequado e que o JS do Joomla carrega.
- **Pesquisa não ocupa a largura toda:** confirma que estás a servir a versão do CSS com `.search-box .awesomplete`. Faz refresh forçado.
- **Erro 500 depois de copiar:** verifica permissões de leitura dos ficheiros e se todos os ficheiros de `templateDetails.xml` estão presentes.
