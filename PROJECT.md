# Projeto GT-IDLE

## Objetivo
Desenvolver o GT-IDLE, um jogo idle inspirado na fantasia de mundo aberto e progressão de jogos de crime/rua, com foco em gameplay incremental, garagem, corridas, cidade, atividades, colecionáveis e interface responsiva.

## Repositório
- Código-fonte: https://github.com/felypebp/GT-IDLE
- Branch de trabalho: `feat/playable-gameplay-and-visual-fixes`
- Branch principal: `main`

## Estado confirmado em 20/12/2026
- O repositório remoto ainda contém apenas o README inicial na branch principal.
- A branch de trabalho existe, mas ainda não contém a implementação do jogo.
- A versão de desenvolvimento e os testes descritos no pacote local precisam ser importados para esta branch antes de considerar o jogo publicado no GitHub.
- Não há deploy de produção confirmado.

## Como executar a versão empacotada
1. Extraia o pacote de importação fornecido pelo responsável pelo projeto.
2. Use Node.js 22 ou superior.
3. Execute `npm test` para validar a suíte.
4. Execute `npm start` para iniciar o servidor local.
5. Não envie `.env`, banco de dados, dados de jogadores ou `node_modules` ao Git.

## Regras de contribuição
- Trabalhar na branch de funcionalidade, sem sobrescrever `main) diretamente.
- Rodar `npm test` e `node --check` nos arquivos JS/MJS alterados.
- Testar os fluxos de recompensa, retry e persistência para evitar duplicação de dinheiro/itens.
- Conferir layouts em desktop e mobile; não declarar validação visual se o navegador não tiver sido testado.
- Manter migrações compatíveis com bancos existentes.
- Registrar limitações e resultados no relatório de testes.

## Prioridades
1. Importar o código completo para a branch de trabalho.
2. Progressão: níveis, reputação, desbloqueios e equilíbrio da economia.
3. Corridas e combates: variedade, feedback, recompensas e recuperação após falhas de rede.
4. Garagem: veículos, peças, upgrades e efeitos reais no gameplay.
5. Cidade: atividades, locais desbloqueáveis e objetivos.
6. UI/UX: polimento visual, acessibilidade e responsividade.
7. Testes automatizados, QA exploratório e publicação.
