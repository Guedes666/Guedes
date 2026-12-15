# Arquitetura — GUEDES 1.2.0

## Visão geral
Aplicação estática de página única, implementada em HTML, CSS e JavaScript nativos. Sem backend, banco de dados, autenticação ou dependências externas obrigatórias.

## Camadas
- **Estrutura:** seções semânticas para início, laboratório, projetos, investigações, método, princípios, trajetória e contato.
- **Apresentação:** CSS interno, tokens visuais, layout responsivo e componentes de registro.
- **Interação:** filtros locais, diálogo de projeto, gestão de foco, fechamento por Escape/clique externo e revelação progressiva.
- **Conteúdo:** objeto `records`, com campos estruturados para contexto, objetivo, abordagem, tecnologias, execução, evidências, limitações e próximo passo.

## Registros de projeto
Cada cartão usa `data-project` para localizar um registro e `data-kind` para filtragem. O diálogo monta seções a partir dos campos estruturados. O conteúdo é editorial e não depende de serviço externo.

## Princípios de evolução
Manter o protótipo leve até que dados de uso e requisitos reais justifiquem modularização, backend ou persistência. Pesquisa externa deve distinguir referências visuais de evidência de comportamento. Não incorporar bibliotecas sem avaliar licença, manutenção, dependências, segurança e compatibilidade.
