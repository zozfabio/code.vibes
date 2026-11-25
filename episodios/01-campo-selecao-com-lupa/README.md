# 01 · O campo de seleção que todo sistema tem (e quase todo mundo faz errado)

Todo sistema de gestão tem um campo para escolher uma ou várias empresas, clientes ou produtos numa lista
enorme. Este episódio mostra como alguns detalhes transformam esse campo:

- **Busca enquanto digita, no servidor**, por nome (sem acento), código ou pedaço do CNPJ.
- **Seleção múltipla sem atrapalhar**: a lista continua aberta e o texto continua no campo.
- **Etiquetas que crescem para baixo**, sem rolagem lateral escondendo o que foi escolhido.
- **Selecionados no topo** ao abrir a lista.
- **Lupa**: pesquisa completa em grade que já abre com o que foi digitado e respeita o que já estava marcado.

**Vídeo:** _link do YouTube em breve_

## Como usar

1. Abra [`prompt.md`](prompt.md) e copie tudo.
2. Ajuste a seção **"Seu contexto"** (stack, entidade, tela).
3. Cole no seu agente de IA e deixe ele trabalhar.
4. Confira o resultado com o [`checklist.md`](checklist.md).

## Como o prompt foi testado

Um agente de IA construiu a funcionalidade do zero, só com o prompt, e verificou os 10 critérios de aceite no
navegador. A cada rodada, o que ficou ambíguo voltou para o prompt.

| Versão | Stack | Resultado |
|---|---|---|
| v1 | React + Node/Express | 10/10 |
| v2 | Vue 3 + Node/Fastify | 10/10 (40 checagens automáticas) |
| v3 | Vaadin Flow (Java), componentes prontos | 10/10 (40 checagens); revelou armadilhas de componentes de biblioteca |
| v4 | — | versão atual, com as lições do v3 |

Todo o código da demonstração do vídeo foi escrito pelo Claude Code a partir deste prompt.
