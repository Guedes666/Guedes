# GUEDES — Documento-base de identidade, capacidades, projetos e evidências

**Versão:** 1.0  
**Finalidade:** fonte central de conteúdo para o site GUEDES.  
**Princípio editorial:** demonstrar capacidade com contexto e evidências, sem transformar intenção em realização.

---

## 1. Identidade e posicionamento

**GUEDES** é a identidade profissional e autoral do laboratório. O posicionamento combina três dimensões:

- profissional multidisciplinar que investiga e resolve problemas complexos;
- laboratório independente de tecnologia, pesquisa e experimentação;
- engenheiro conceitual que transforma ideias em hipóteses, experimentos, protótipos e sistemas.

A apresentação deve transmitir curiosidade intelectual, autonomia, capacidade de integração e pensamento crítico. Não deve parecer um currículo convencional nem uma lista inflada de ferramentas.

**Frase orientadora:** “Não basta saber usar a tecnologia. É preciso entender o que ela pode fazer.”

**Direção visual:** minimalista, tecnológica e misteriosa. A simplicidade deve convidar; a profundidade da exploração deve surpreender.

## 2. Como apresentar o trabalho

O site deve deixar claro o estágio de cada item:

- **Executado / funcional:** existe evidência concreta de execução ou comportamento observado.
- **Protótipo:** existe uma implementação parcial ou demonstrável, mas não necessariamente pronta para produção.
- **Experimento:** houve tentativa prática, teste ou exploração técnica, com resultados e limitações descritos.
- **Pesquisa / investigação:** houve leitura de código, documentação, análise ou formulação de testes, sem alegar validação que não ocorreu.
- **Hipótese:** explicação ou possível falha ainda não confirmada por reprodução/testes suficientes.
- **Conceito / planejamento:** ideia, arquitetura ou plano ainda não implementado.

Nunca inventar métricas, volume de usuários, ganhos percentuais, transações por segundo, certificações, prêmios, recompensas de bug bounty ou vulnerabilidades confirmadas. Quando não houver evidência disponível, declarar a lacuna.

## 3. Desenvolvimento de software e automação

Áreas e tecnologias exploradas:

- Python, JavaScript, TypeScript, Node.js, Express, SQL/SQLite e shell scripting.
- Fundamentos de C e programação geral.
- Integração com APIs REST/RPC, requisições HTTP, persistência de dados, scripts, monitoramento e automação.
- Bibliotecas e recursos Python já explorados incluem `requests`, `sqlite3`, `asyncio`, `csv` e `json`.
- Ambientes de desenvolvimento em Linux, Android (Pydroid 3 e Termux) e ferramentas web.

**Evidência concreta registrada:** em ambiente recente, Node.js 22.14 e Python 3.13 estavam disponíveis; uma aplicação Express/TypeScript respondeu com HTTP 200 no endpoint `/transactions`.

**Limitações registradas:** algumas experiências de instalação de SDKs Solana em Android/Linux foram bloqueadas por dependências nativas, Rust, `solders` e `maturin`. Essas tentativas devem ser descritas como experimentos e obstáculos de ambiente, não como integrações concluídas.

## 4. VickyAutoLabs

Projeto de plataforma de automação e assistência ao desenvolvimento, concebida para receber instruções em linguagem natural, analisar código, propor ou realizar alterações, executar verificações e iterar sobre correções.

Fluxo conceitual/técnico discutido:

1. receber uma tarefa no terminal;
2. interpretar a instrução com apoio de um modelo de IA;
3. gerar ou alterar arquivos de código;
4. executar testes ou verificações (por exemplo, pytest, conforme a linguagem/projeto);
5. analisar erros e tentar correções;
6. preservar versões e histórico, com possibilidade de integração ao Git.

O projeto foi descrito como plataforma em construção/prototipagem. Não declarar todas as etapas como automatizadas ou confiáveis sem evidência atualizada. Houve exploração da autenticação da API da OpenAI via `curl`, Bearer token, organização/projeto e variável `OPENAI_API_KEY`.

## 5. Inteligência artificial, agentes e sistemas assistidos

Experiências e linhas de investigação:

- execução local de modelos com Ollama;
- testes com TinyLlama, que chegou a funcionar no ambiente disponível;
- tentativa com Mistral que não coube na memória disponível (aproximadamente 2,6 GiB livres frente a uma necessidade estimada de 4,8 GiB);
- exploração de Qwen e comparação entre execução local e serviços externos;
- arquitetura modular de agentes, roteamento de fontes/ferramentas, classificação de tarefas, auditoria, execução controlada e ciclos de edição/teste/correção;
- comparação entre respostas de modelos e uso de IA como ferramenta de apoio, não como autoridade automática.

### Eleonor

Projeto de agente/assistente com inspiração em arquiteturas de agentes e memória contextual. O conceito inclui módulos de roteamento, execução, persistência, relações, missões, diário e interação com serviços locais/remotos.

Uma inspeção estática anterior de um APK (não uma auditoria funcional) identificou nomes/estruturas como:

- `EleonorAgent`, `SourceRouter`, `TaskComplexityClassifier`, `TrustCalibration`, `ConflictArbiter`, `LocalGeminiNano` e `EleonorBackendClient`;
- `EleonorPersistenceManager`, com operações relacionadas a contexto, relações, missões, diário e arquivamento;
- componentes de notificação, acessibilidade, preparação de SMS e tratamento de anexos;
- recursos associados a OCR/ML Kit e arquivos como imagens, PDFs e texto;
- componentes de modo fábrica, proposta/interpretação de scripts e execução de ações;
- comunicação backend com rota `/api/v1/chat`, pareamento e credenciais.

**Limite de evidência:** a presença de classes e componentes em um APK não comprova funcionamento em execução, segurança, qualidade ou integração operacional. A inspeção anterior foi estática; não deve ser apresentada como teste de ponta a ponta ou auditoria de segurança.

## 6. Blockchain e Web3

Experiências e estudos abrangem:

- Solana, geração e derivação de carteiras, consultas de saldo e chamadas RPC;
- redes de teste/Devnet, ferramentas de carteira e monitoramento;
- acompanhamento on-chain, rastreamento de tokens/migrações e conceitos de monitoramento de mercado e arbitragem;
- estudos de integração entre redes e arquitetura de aplicações Web3.

### Experimentos Solana documentados

- Em fevereiro de 2025, foi executado em Pydroid 3 um script Python de geração de frases-semente BIP39, com laço e verificação de palavras repetidas. Isso demonstra um experimento de geração, não quebra de carteiras ou recuperação de fundos.
- Em março de 2025, foi confirmado o uso de um script Node.js para geração/derivação de carteiras Solana com frase mnemônica, ed25519, `@solana/web3.js`, nacl, bs58 e axios.
- Consultas POST ao RPC Solana para verificar saldos foram executadas com sucesso; os endereços testados retornaram 0 SOL.
- Houve experiências com transferências patrocinadas, consultas de saldo e Devnet; algumas instalações de SDK falharam por limitações de dependências/ambiente.

### Projetos e marcas relacionados

- **VickyLabs:** laboratório/ecossistema de desenvolvimento Web3 e experimentação tecnológica.
- **VickyChain** e **VickyCoin:** conceitos/projetos de ecossistema; não apresentar como redes ou ativos em produção sem evidência.
- Ideias de integração com múltiplas redes, incluindo Pi Network, foram discutidas como planejamento.
- Interfaces com carteira, USDT, monitoramento de preços e arbitragem foram exploradas como direção de produto; diferenciar protótipo, conceito e operação real.

## 7. Pesquisa de segurança e investigação de código

Atuação exploratória em pesquisa de vulnerabilidades, análise de contratos e protocolos, leitura de código-fonte, formulação de hipóteses e desenho de testes reproduzíveis.

Contextos mencionados:

- plataformas e programas de bug bounty, incluindo HackerOne, Bugcrowd e Immunefi;
- tópicos de aplicações web, autenticação/autorização, LDAP injection e análise de contratos inteligentes;
- pesquisa sobre Chainlink, Scroll e Berachain/BeaconKit.

### Scroll

Houve clonagem e investigação do repositório `scroll-tech/scroll`, com atenção a mensageria cross-domain, gateways L1/L2, contratos como `ScrollChain.sol`, componentes derivados de go-ethereum, ZKTrie/verificadores, contabilização de USDC, nonces, hashes, replay, finalização/reorgs, taxas e invalidação de batches.

**Classificação correta:** investigação de código e modelagem de ameaças; perguntas e hipóteses que exigiriam testes reproduzíveis. Não afirmar vulnerabilidade confirmada, impacto demonstrado ou relatório aceito sem evidência correspondente.

### Berachain / BeaconKit

Foi levantada uma hipótese envolvendo withdrawals sintéticos, `math.MaxUint64` e possível incompatibilidade com a monotonicidade do índice de withdrawals EIP-4895. Deve permanecer classificada como hipótese de pesquisa não validada, salvo surgimento de testes conclusivos.

### Chainlink

Houve pesquisa e triagem de escopo em contexto de bug bounty, com investigação de componentes de contratos/nós e possíveis questões de pagamento/gas. Não declarar recompensa, achado confirmado ou submissão aceita sem documentação.

**Princípio de comunicação:** destacar método de investigação, leitura técnica, formulação de hipóteses e busca por reprodução. Não publicar detalhes operacionais sensíveis nem transformar suspeitas em descobertas comprovadas.

## 8. Linux, infraestrutura e ambientes

- Uso de Fedora, Debian e Ubuntu, terminal e ferramentas de linha de comando.
- Uso de `cat`, `curl`, scripts e configuração de serviços locais.
- Experimentação com ambientes locais e restrições de memória/armazenamento.
- Planejamento de clusters locais com múltiplas máquinas, armazenamento externo e UPS; classificar como planejamento, salvo comprovação de montagem e operação.
- Interesse em arquiteturas local-first e soluções de baixo custo, condicionado ao hardware disponível.

## 9. Hardware, eletrônica e engenharia prática

Experiências de investigação, desmontagem, diagnóstico, manutenção e reaproveitamento de equipamentos:

- TV boxes e chipsets como H616/H313;
- terminais POS, placas embarcadas e componentes eletrônicos;
- painéis LCD, transformadores e periféricos;
- estudo de contatos elétricos, conectores, recuperação de contatos metálicos e soldagem;
- manutenção de equipamentos e mecanismos, incluindo relógios mecânicos/quartz, limpeza, polimento e ajustes;
- estudo de soldagem MIG com arame tubular e fluxos relacionados.

Esses itens devem ser descritos como experiências práticas e estudos em diferentes níveis, sem sugerir certificação ou domínio profissional não comprovado.

## 10. Cyberdeck e computação portátil

Conceito de estação portátil/cyberdeck voltada a ferramentas técnicas, diagnóstico, experimentação e segurança computacional. Tratar como projeto conceitual ou em planejamento até haver evidência de construção e funcionamento.

## 11. Projetos criativos e experimentais

- **CyberRift: HACK ou FUGA:** conceito de jogo temático hacker para Telegram.
- **VickyLabs / VickyLabs0x:** identidade de laboratório e presença digital experimental.
- Ideias de automação, monitoramento, integração de modelos e ferramentas.

O endereço `https://hpovwdaq.manus.space/` foi compartilhado como página do VickyLabs0x. A funcionalidade integrada de navegador foi relatada pelo usuário; não foi validada independentemente neste documento.

## 12. Análise quantitativa e raciocínio

Interesse e prática em:

- estatística, probabilidade e análise de cenários;
- avaliação de riscos, incerteza e hipóteses;
- análise de dados e interpretação de sinais;
- aplicação de raciocínio quantitativo a mercados, tecnologia e situações operacionais.

Evitar declarar desempenho preditivo, acurácia ou resultados estatísticos sem datasets, método e validação apresentados.

## 13. Operações, gestão e experiência profissional

Experiência profissional em operações de bares e restaurantes por mais de 15 anos, incluindo:

- administração/propriedade do Lucky’s Bar entre 2020 e 2023;
- supervisão de entrevistadores/recenseadores no IBGE;
- organização de equipes, rotinas, atendimento, custos, precificação, negociação, propostas e operação de eventos.

Apresentar esta dimensão como experiência operacional e de gestão, complementar à atuação técnica — não como experiência de engenharia de software.

## 14. Escrita, pesquisa e síntese interdisciplinar

Experiência de elaboração e discussão de textos argumentativos, relatórios, propostas, discursos e materiais de pesquisa. Interesses que cruzam tecnologia, filosofia, comportamento, política, ciência, literatura e questões sociais.

O diferencial a demonstrar é a capacidade de investigar assuntos, questionar premissas, conectar disciplinas e comunicar ideias complexas de maneira compreensível.

## 15. Formação e estudos

- Engenharia Civil — Estácio de Sá, curso não concluído (aproximadamente 50% informado).
- Ciência de Dados — Pitágoras, curso não concluído (aproximadamente 30% informado).
- Experiência de estudos em fundamentos de programação, incluindo referência a Programação 101/ICEx-UFMG.

Não apresentar graduações como concluídas nem atribuir certificações não informadas.

## 16. Método de trabalho e diferenciais

O perfil deve evidenciar um modo de trabalhar:

1. observar um problema e questionar as premissas;
2. investigar como o sistema funciona internamente;
3. decompor o problema em partes e dependências;
4. formular hipóteses e procurar evidências;
5. experimentar com ferramentas e ambientes disponíveis;
6. testar, observar falhas e revisar a abordagem;
7. integrar tecnologias quando isso resolve um problema real;
8. documentar limites, incertezas e próximos passos.

Características importantes: curiosidade técnica, autonomia de aprendizagem, pensamento crítico, integração interdisciplinar, adaptação a restrições de recursos e preferência por compreender mecanismos em vez de apenas repetir procedimentos.

## 17. Organização recomendada do site

1. **Início:** apresentação curta, frase central e acesso à exploração.
2. **Laboratório:** áreas de atuação e visão geral das capacidades.
3. **Projetos:** fichas navegáveis de VickyLabs, VickyAutoLabs, Eleonor, experiências Solana/Web3, CyberRift e demais trabalhos relevantes.
4. **Investigações:** estudos de código, hipóteses e método de pesquisa, sempre com limites de evidência claros.
5. **Método:** como uma ideia passa por investigação, hipótese, experimento, implementação e validação.
6. **Experiência:** formação, atuação operacional e competências complementares.
7. **Contato:** canal profissional a definir pelo usuário; não inventar e-mail ou dados pessoais.

## 18. Regras editoriais e de manutenção

- Usar **GUEDES** como identidade pessoal; não usar “Vicky” como nome pessoal no perfil. Nomes de projetos que contenham Vicky permanecem inalterados.
- Não incluir cultivo de plantas no perfil atual.
- Não publicar dados sensíveis ou pessoais sem necessidade e autorização específica.
- Não divulgar segredos, chaves, frases-semente, credenciais, tokens ou informações privadas de infraestrutura.
- Não afirmar que um projeto está em produção apenas porque há código, APK ou interface.
- Para cada projeto, registrar: problema, objetivo, arquitetura, tecnologias, o que foi realmente feito, evidências, limitações, estágio atual e próximo passo.
- Quando possível, incluir demonstração, captura, teste, trecho de código ou repositório que sustente a afirmação.
- Revisar este documento à medida que novas evidências forem fornecidas. Ele é uma base editorial consolidada, não uma auditoria integral de todos os chats, arquivos ou repositórios.

---

**Nota de proveniência:** este documento consolida informações recuperadas de conversas e descrições anteriores do usuário. Alguns detalhes são relatos de execução; outros são projetos, estudos, experimentos ou hipóteses. A classificação em cada seção deve ser mantida e atualizada quando surgirem evidências mais fortes.
