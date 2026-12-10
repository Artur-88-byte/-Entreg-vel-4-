# Taskflow — Gerenciador de Tarefas

Aplicação de gerenciamento de tarefas criada com React, Vite e Tailwind CSS. O projeto demonstra lifting state up, comunicação entre componentes, useEffect e limpeza de efeitos colaterais.

## Como executar

```bash
npm install
npm run dev
```

Para validar a versão de produção: `npm run build`.

## Funcionalidades

- **Estado compartilhado (lifting state up):** o componente pai `App` mantém a lista de tarefas. O formulário recebe a função de adicionar por props e a lista recebe os dados e callbacks para concluir e excluir.
- **Título dinâmico:** um `useEffect` atualiza o título da aba conforme a quantidade de tarefas pendentes.
- **Timer com cleanup:** outro `useEffect` usa `setInterval` para contar o tempo de permanência na página e chama `clearInterval` no retorno para limpar o timer quando o componente é desmontado.
- **Persistência local:** as tarefas são guardadas no `localStorage`, para continuarem disponíveis ao recarregar a página.
- **Filtros e indicadores:** visualizar todas, pendentes ou concluídas, além de acompanhar os totais.

## Estrutura

```
src/
  components/
    Formulario.jsx
    Lista.jsx
  App.jsx
  main.jsx
  index.css
```

## Reflexão — useEffect e lifting state up

Se omitirmos o array de dependências do `useEffect`, o efeito será executado depois de toda renderização do componente. Isso pode causar trabalho desnecessário e, dependendo do que o efeito faz, até ciclos de renderização repetidos. Com um array vazio (`[]`), o efeito roda na montagem; com dependências (`[pendentes]`), roda na montagem e quando esse valor muda. Efeitos que criam timers ou listeners devem retornar uma função de limpeza.

O lifting state up consiste em mover o estado compartilhado dos componentes filhos para o ancestral comum mais próximo. Nesse projeto, o `App` guarda a lista de tarefas e passa os dados para `Lista` e a função de inclusão para `Formulario` por meio de props. Os filhos comunicam ações ao pai chamando essas funções. Assim, os dados fluem de cima para baixo (props) e os eventos sobem por callbacks, mantendo uma única fonte de verdade.

## Tecnologias

- React e Hooks (`useState`, `useEffect`)
- Vite
- Tailwind CSS
- Lucide React
