---
name: trilha-estudos-profissional
description: Regras de design, organização e segurança para evoluir profissionalmente a Trilha de estudos; use ao planejar funcionalidades, revisar mudanças ou preparar entregas.
---

# Trilha de estudos: padrão profissional

Use estas regras ao alterar este projeto. Preserve a experiência simples de uma aplicação estática em português (pt-BR) e adapte a profundidade da solução ao escopo real: hoje, a aplicação está em `index.html`, mantém dados no navegador e não possui backend, dependências ou infraestrutura de nuvem.

## Princípios do projeto

- Entregue mudanças pequenas, funcionais e coerentes com a trilha de estudos; não introduza frameworks, serviços ou dependências sem uma necessidade concreta.
- Mantenha a interface, as mensagens e a documentação voltadas a quem estuda em português (pt-BR).
- Preserve os dados locais e a compatibilidade dos backups. Mudanças no formato salvo ou exportado/importado devem ser compatíveis ou ter migração explícita.
- Não afirme que uma integração, teste, revisão ou validação foi executada sem realmente executá-la.

## Design e interface

- Prefira uma identidade visual intencional e consistente a componentes genéricos. Defina hierarquia, espaçamento, cores, tipografia e estados antes de adicionar elementos.
- Reutilize os tokens CSS existentes em `:root` e preserve os temas claro/escuro, o layout responsivo e os estados de foco visíveis.
- Considere teclado, leitores de tela, contraste e telas pequenas. Controles devem ter rótulos acessíveis e feedback claro para sucesso e erro.
- Não adicione artefatos visuais ou uma biblioteca de componentes apenas por estética; mantenha a aplicação leve.
- Skills de terceiros são referências opcionais, não dependências do projeto. Se estiverem instaladas e forem apropriadas, considere `frontend-design` para decisões de interface, `theme-factory` para explorar temas, `canvas-design` para arte em PNG/PDF e `web-artifacts-builder` para protótipos HTML complexos. Este app não usa React, Tailwind ou shadcn/ui; não introduza essa stack só para usar uma skill.
- Antes de ativar ou executar uma skill externa, leia seu conteúdo e confirme sua origem e ações. Não instale nem execute automaticamente código de listas comunitárias.

## Organização de estudos e comunicação

### Planejamento semanal

Ao montar um plano, use os tópicos e fases existentes em `index.html` como fonte de verdade. Considere progresso, tópicos em andamento, dúvidas pendentes e pré-requisitos; proponha um foco realista para a semana e inclua revisão de conteúdo anterior.

Formato sugerido:

1. **Foco da semana:** uma fase ou objetivo principal e a justificativa.
2. **Sessões:** tópicos específicos, em ordem, com entregáveis observáveis.
3. **Revisão:** conceitos anteriores e dúvidas a retomar.
4. **Conclusão:** critério simples para considerar o objetivo atingido.

Não invente progresso, disponibilidade de tempo ou pré-requisitos que não foram informados. Quando faltarem dados, declare a suposição ou faça um plano ajustável.

### Materiais e avaliações

- Associe cada tópico a referências específicas, priorizando documentação oficial e cursos diretamente relacionados. Confirme destinos e alegações antes de publicar links; diferencie badge de conclusão de uma certificação profissional.
- Simulados devem usar questões originais, situacionais e explicações de resposta. Identifique-os como prática não oficial e não copie nem afirme reproduzir exames proprietários.

### Pull requests, commits e changelog

- Commits devem descrever a mudança em poucas palavras, com verbo de ação e escopo claro. Exemplo: `Melhora importação de backup`.
- Descrições de PR devem registrar **contexto**, **o que mudou**, **como validar** e limitações relevantes; inclua capturas de tela quando a interface mudar e isso ajudar a revisão.
- Changelog deve destacar mudanças observáveis para a pessoa usuária, sem listar refatorações internas irrelevantes.
- Não invente convenções de versionamento ou categorias de release sem uma política existente.

### Resumo de reunião

Transforme anotações em:

- **Decisões** — o que foi acordado, sem misturar com sugestões.
- **Pendências** — ação, responsável e prazo, somente quando anotados.
- **Questões em aberto** — pontos sem decisão.

Preserve incertezas e não atribua responsáveis ou prazos por inferência.

## Segurança e privacidade

Ao modificar funcionalidades, verifique os riscos pertinentes ao código presente:

- Trate texto do usuário, links, imagens e arquivos de backup como entrada não confiável. Valide formato, tamanho e estrutura antes de salvar ou importar.
- Preserve a codificação/escape de conteúdo inserido no DOM. Não use `eval` nem interprete conteúdo importado como HTML ou código.
- Para links externos, aceite apenas esquemas esperados (como `https:`) e mantenha proteções apropriadas ao abrir nova aba.
- Trate falhas de armazenamento, IndexedDB e importação/exportação com mensagens claras; não indique sucesso quando a operação falhar.
- Não inclua segredos, tokens, dados pessoais ou conteúdo de backup em código, logs, commits ou serviços externos. Esta aplicação salva informações no navegador; deixe essa limitação clara quando relevante.
- Se forem adicionados backend ou dependências, avalie validação também no servidor, controle de acesso, atualização e origem das dependências, e exposição de dados. Não adicione uma dependência apenas para cumprir um checklist.

### Recursos com LLM

Se o projeto passar a enviar conteúdo a um LLM ou usar agentes/ferramentas, revise antes de lançar:

- prompt injection em conteúdo recuperado ou fornecido por usuários;
- minimização de dados enviados no contexto e risco de vazamento entre usuários;
- limites explícitos de ferramentas, permissões e ações com efeitos externos;
- limites de custo, tokens, latência e frequência, com tratamento de falhas;
- avaliação de qualidade e segurança com exemplos adversariais, além de observabilidade que não registre dados sensíveis.

Não presuma que esses controles já são necessários na aplicação estática atual.

### Infraestrutura em nuvem

Se forem introduzidos cloud, Terraform ou serviços gerenciados, confira menor privilégio em IAM, exposição pública de buckets e recursos, gestão de segredos fora do repositório, configuração de rede e custos. Revise políticas e planos antes de aplicar mudanças; não crie nem publique infraestrutura como parte de uma alteração sem autorização explícita.

## Antes de concluir uma mudança

1. Confira se a mudança preserva o comportamento existente e os dados salvos.
2. Teste o fluxo alterado e os casos de erro relevantes; para interface, confira teclado, responsividade e tema quando aplicável.
3. Revise o diff para remover alterações não relacionadas e conteúdo sensível.
4. Resuma o que mudou e informe validações executadas e limitações.
5. Ao concluir mudanças, sugira comandos `git add`, `git commit` e `git push` específicos para os arquivos e a branch da tarefa. Não os execute sem pedido explícito.

`internal-comms` pode servir de referência opcional para comunicados de status, desde que esteja disponível e sua origem e conteúdo tenham sido revisados.
