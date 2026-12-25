# Portfólio Flávio Eduardo Rufatto
## Guia de edição e publicação — Visual Studio Code

Versão: 25/12/2026 | Projeto PBL Portfólio — UNINTER

### 1. Abrir o projeto no Windows

1. Clique com o botão direito no arquivo ZIP e escolha **Extrair tudo**.
2. Abra o Visual Studio Code.
3. Selecione **Arquivo > Abrir Pasta** (File > Open Folder).
4. Escolha a pasta extraída que contém o arquivo index.html.
5. No painel Explorador, clique em index.html para editar seu conteúdo.

### 2. Visualizar no navegador

O site funciona sem instalação de dependências: clique duas vezes em index.html
para abrir no navegador.

Para visualização com atualização automática:
1. No VS Code, abra Extensões (Ctrl+Shift+X).
2. Procure a extensão **Live Server**, de Ritwick Dey, e instale-a.
3. Clique com o botão direito em index.html e escolha **Open with Live Server**.
4. Salve as alterações com Ctrl+S. A página será atualizada automaticamente.

O pacote recomenda essa extensão na configuração .vscode/extensions.json.
Não precisa instalar Node.js, PHP, banco de dados nem WordPress.

### 3. Estrutura dos arquivos

index.html       Página inicial, galeria dos projetos, apresentação e contato
ofertas.html     Sacolão — Ofertas de carnes
matriculas.html  Centro de Artes Coppélia — Matrículas
ar-puro.html     Releitura publicitária — Respirar ar puro
crossroads.html  Projeto de design vetorial
natal.html       Sacolão — Premia seu Natal
coppelia.html    Centro de Artes Coppélia — Arte e conquistas
fox.html         FOX Agência Criativa — Ideias que iluminam
elaboracao.html  Justificativa acadêmica da escolha das peças e plataforma
style.css        Identidade visual, tipografia, cores, layout responsivo
script.js        Menu e filtros por categoria
assets/          Artes e retrato em WebP
.vscode/         Recomendações de extensão do editor
LEIA-ME.md        Este guia

### 4. Edição dos conteúdos

- Apresentação pessoal: abra index.html, localize a seção id="sobre".
- Projetos: abra cada página HTML correspondente para editar seu texto.
- Justificativa: abra elaboracao.html.
- Cores: abra style.css e localize o bloco :root.
- Imagens: substitua o arquivo correspondente em assets/ por outro com o
  mesmo nome e extensão ou atualize o caminho do atributo src nos HTML.
- Caso adicione projetos, atualize a grade de index.html, as categorias
  e os links de navegação entre páginas.

### 5. Atualizações incluídas nesta versão

- Encarte de carnes do Sacolão com mapa de 21 cortes, destacando em vermelho
  os cinco cortes em oferta e numeração correspondente aos cartões.
- Arte institucional da FOX com a assinatura circular de referência.
- Remoção dos blocos provisórios de créditos nas páginas de projetos.
- Preservação dos sete projetos, das categorias, das descrições e da
  justificativa acadêmica. A autoria e eventual participação de outros
  profissionais devem ser verificadas e identificadas conforme a UNINTER.
- O encarte é uma peça de portfólio: confirmar valores e condições antes
  de qualquer novo uso comercial.

### 6. Hospedar o site

O site pode ser publicado em uma hospedagem estática própria. Envie os nove
arquivos HTML, style.css, script.js e a pasta assets para a raiz pública
do domínio ou subdomínio. Não precisa publicar a pasta .vscode ou este guia.
O arquivo index.html deve estar na raiz pública. Ative HTTPS.

O endereço atualmente hospedado no ChatGPT é:
https://flavio-rufatto-portfolio.miniatureparrot6.chatgpt.site
Ele continua privado, até que seja autorizada a publicação pública.
Alterações feitas no Visual Studio Code não sincronizam automaticamente
com essa hospedagem. É preciso enviar ou publicar a nova versão.

### 7. Entrega acadêmica

Antes de postar: conferência de autoria, revisão dos textos, teste dos links,
publicação em endereço público e teste de acesso sem autenticação.
O link deve ser inserido em um documento Word e no campo de comentários
da atividade, conforme a orientação de PBL Portfólio da UNINTER.
