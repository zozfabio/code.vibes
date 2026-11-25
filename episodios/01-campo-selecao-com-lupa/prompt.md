# Campo de seleção múltipla com busca e lupa

> Prompt para um agente de IA de programação (Claude Code, Cursor, Copilot…). Cole tudo, ajuste a seção
> "Seu contexto" e deixe o agente trabalhar. Funciona em qualquer stack: o comportamento é o que importa.

---

## Seu contexto (ajuste antes de colar)

- Stack do projeto: **[ex.: React + Node, Angular + Spring, Vue + Laravel, Vaadin…]**. Se o projeto já
  existe, siga os padrões dele (componentes, estilos, camadas, testes).
- Entidade que o campo seleciona: **empresas** (troque por clientes, produtos, usuários…).
- Onde o campo aparece: num formulário de cadastro, por exemplo "Novo usuário → Empresas com acesso".

## O que construir

Um campo de formulário para escolher **um ou vários registros** de uma lista grande (centenas a milhares),
com busca no servidor e uma "lupa" que abre uma pesquisa completa em grade. Ele substitui a lista
suspensa comum, em que o usuário rola centenas de itens procurando o certo.

Crie também uma tela de demonstração com o campo dentro de um formulário simples e um "backend" com
**320 registros fictícios** gerados de forma determinística (semente fixa), cada um com:
`codigo` (inteiro, crescente a partir de 1001, com saltos), `nome` (ex.: "Distribuidora de Bebidas Serra
Azul Ltda"; combine ~20 ramos com ~20 nomes, sem repetir), `cnpj` (formato `00.000.000/0001-00`, com dígitos
verificadores válidos, gerado ao acaso: fictício) e `cidade` ("Curitiba/PR"…). Simule ~200 ms de latência
na busca, para o estado de carregando aparecer.

## Comportamento obrigatório

### 1. Busca enquanto digita, no servidor
- A busca acontece **no servidor**, nunca filtrando uma lista inteira carregada no navegador.
- Espere o usuário **parar de digitar** (debounce de ~300 ms) antes de consultar. Se o componente já tiver
  um debounce embutido, ajuste-o para esse valor em vez de somar outro.
- Respostas fora de ordem não podem sobrescrever a mais nova: cancele ou ignore requisições antigas.
- Mostre um indicador de **carregando** enquanto a consulta está em andamento.
- Paginação: traga ~50 por vez e carregue mais ao rolar (ou um "carregar mais").
- Estado vazio útil: "Nenhuma empresa encontrada para "xyz"". Se o componente simplesmente fechar a lista
  quando não há resultado, crie essa mensagem.

### 2. Busca por vários campos
- **Nome**: contém o termo, sem diferenciar maiúsculas nem **acentos** ("farmacia" acha "Farmácia").
- **Código**: quando o termo é numérico, o código **começa com** o termo ("115" acha 1150, 1152…).
- **CNPJ**: os dígitos do CNPJ **contêm** os dígitos do termo, ignorando pontuação, e **só a partir de
  5 dígitos** (com menos, quase todo CNPJ casaria e poluiria a busca por código).
- Cada opção da lista mostra **duas linhas**: o nome em destaque e, embaixo, menor e em cinza,
  `código · CNPJ`, para o usuário distinguir registros de nome parecido.

### 3. Seleção múltipla que não atrapalha
- Clicar numa opção marca/desmarca **sem fechar a lista**.
- O **texto digitado continua** no campo depois de marcar, para marcar várias em sequência
  (ex.: digitar "dist" e marcar três distribuidoras seguidas).
- As opções selecionadas mostram um **check** na lista.
- **Selecionados no topo:** com o campo de texto **vazio**, a lista mostra primeiro todos os selecionados
  (marcados, na ordem em que foram escolhidos) e depois os demais, sem repetir. Enquanto a lista está
  aberta, marcar ou desmarcar **não reordena** nada (a ordem é recalculada só ao reabrir ou ao apagar o
  texto), para a opção não "fugir" do mouse. Com texto digitado, a lista mostra só os resultados da
  busca, com os selecionados marcados no lugar onde aparecem.
- A lista suspensa tem altura máxima de ~6 opções, com rolagem interna, e **nunca sai da tela**:
  se não couber abaixo do campo (porque o campo cresceu), abre para cima ou encolhe, mostrando no
  mínimo 3 opções.
- Enter nunca envia o formulário enquanto o foco está no campo.
- Navegação completa por teclado: setas, Enter marca/desmarca, Esc fecha a lista **na primeira vez**,
  mesmo depois de navegar com as setas.

### 4. Etiquetas (chips) que crescem para baixo
- Cada selecionado vira uma **etiqueta** compacta dentro do campo, com um "x" para remover. Várias
  etiquetas por linha; o texto que o usuário digita ocupa o resto da última linha (mínimo ~120 px).
- Quando as etiquetas não cabem numa linha, o campo **cresce para baixo** (quebra de linha).
  **Nunca** use rolagem horizontal escondendo etiquetas, nem corte em "+N" sem necessidade.
- Um botão "limpar tudo" opcional no fim do campo.

### 5. A lupa: pesquisa completa em grade
- Um botão com ícone de lupa, colado à direita do campo.
- Ao clicar, abre uma **janela (modal)** com:
  - um campo de busca **já preenchido com o texto que o usuário tinha digitado** no campo. Atenção:
    muitos componentes apagam o texto quando a lista fecha (clique fora, Tab), e isso acontece antes do
    clique na lupa. Guarde o texto **antes** de a lista fechar (ao pressionar o botão ou quando o foco
    sai em direção a ele), não no evento de clique;
  - uma **grade** com colunas Código, Empresa, CNPJ e Cidade, com a mesma busca do campo
    (nome, código, CNPJ), paginada no servidor (paginação numerada ou rolagem infinita, tanto faz);
  - uma coluna de **checkbox** por linha e um **"selecionar tudo"** no cabeçalho;
  - os registros **já selecionados no campo vêm marcados**;
  - um rodapé com o **contador** ("6 empresas selecionadas") e os botões Cancelar e Adicionar.
- **"Selecionar tudo" vale para o filtro inteiro**, não só para a página visível: marca todos os
  registros que casam com a busca atual (o backend precisa de uma consulta que devolva os ids do
  filtro com o nome de cada um, porque as etiquetas precisam do nome, com um teto de segurança, por
  exemplo 500, avisando quando passar dele) e **nunca desmarca** o que já estava selecionado
  fora do filtro. Clicar de novo desmarca só os do filtro atual.
- A seleção da janela é uma **cópia de trabalho** da seleção do campo: o que o usuário desmarcar na
  janela sai do campo ao confirmar.
- **Adicionar** aplica a cópia de trabalho ao campo: o que continua marcado fica, o novo entra, e o
  texto que estava digitado no campo é limpo.
  **Cancelar** (ou Esc, ou o X da janela) descarta tudo e não muda o campo.
- Ao fechar a janela, o foco volta para o campo. Diálogos de biblioteca costumam devolver o foco ao botão
  que os abriu **depois** da animação de fechar; foque o campo quando o fechamento terminar.
- A lupa precisa funcionar **no primeiro clique, mesmo com a lista do campo aberta**. Muitas
  bibliotecas bloqueiam cliques fora da lista aberta e o primeiro clique só fecha a lista; corrija isso
  (por exemplo, há componentes que desligam os cliques da página inteira enquanto a lista está aberta:
  libere o botão da lupa). Confira que o clique chega ao botão **e** que o texto digitado ainda está lá.

### 6. Armadilhas que você precisa evitar
(As duas primeiras aparecem quando se usa um componente pronto de biblioteca; se você escrever o
componente do zero, só garanta o comportamento.)
- **Esc com a lista fechada não pode apagar a seleção.** Alguns componentes limpam o valor com Esc
  quando o botão de limpar está visível. Esc só fecha a lista. O mesmo vale para o campo de busca da
  janela: Esc nele fecha a janela, não apaga o texto.
- Backspace com o campo de texto vazio pode remover a última etiqueta (alguns componentes pedem dois
  toques: o primeiro destaca, o segundo remove); que seja só a última, nunca todas.
- O valor do campo é a lista de **registros** (ou ids), não os textos exibidos.
- Selecionar e buscar não podem "pular" a posição da lista nem roubar o foco do campo.

## Tela de demonstração
- Formulário "Novo usuário" com: Nome, E-mail e **Empresas com acesso** (o campo), mais os botões
  Cancelar e Salvar. Salvar só mostra o valor enviado (ids) numa notificação; não precisa persistir.

## Visual
- Discreto e moderno, parecido com sistemas de gestão atuais: fundo claro, bordas suaves, cantos de
  6 a 8 px, uma cor de destaque para foco, seleção e botão principal.
- Etiquetas com fundo de cor suave, texto escuro e "x" visível.
- Tudo legível em 1280×720.

## Critérios de aceite (confira cada um antes de dizer que terminou)
1. Digitar "dist" mostra só distribuidoras, depois de uma pequena pausa, com carregando visível.
   Digitar rápido "di", apagar e digitar "far" nunca mostra resultados de "di" no fim (resposta
   antiga descartada).
2. Marcar duas opções seguidas sem a lista fechar e sem o texto "dist" sumir.
3. Digitar "115" lista os códigos que começam com 115; digitar 5+ dígitos de um CNPJ acha a empresa.
4. "farmacia" (sem acento) acha "Farmácia…"; "xyzw" mostra a mensagem de nenhuma empresa encontrada.
5. Com 6+ selecionados, as etiquetas quebram em duas ou mais linhas, várias por linha; nenhuma fica
   escondida, e a lista suspensa continua inteira dentro da tela de 1280×720.
6. Abrir a lista com o campo vazio mostra os selecionados no topo, marcados.
7. Digitar "pet shop s" e clicar na lupa com a lista aberta: a modal abre no primeiro clique, com
   "pet shop s" na busca e o contador mostrando os já selecionados.
8. "Selecionar tudo" na modal soma os filtrados aos anteriores; Adicionar mantém os antigos.
9. Esc com a lista fechada não apaga nada.
10. Tudo funciona só com o teclado: digitar, setas, Enter marca/desmarca, Esc fecha, Tab chega à lupa,
    Enter abre a janela, Esc fecha a janela e devolve o foco ao campo.

Ao terminar, rode a aplicação, teste os 10 critérios no navegador e diga como subir o projeto.
