# Decisões do Grupo B — Pendências e regras de negócio

Este documento consolida as decisões tomadas durante a revisão do projeto Gestão de Associação. As decisões abaixo orientam a documentação, os requisitos e o desenho técnico da V1.

## B1 — Licença do projeto

**Decisão:** manter a licença MIT, condicionada à confirmação com a instituição/coordenador de que a licença é compatível com as regras institucionais e acadêmicas.

**Pendência:** obter essa confirmação antes de considerar a licença definitivamente validada.

## B2 — Identificação do associado

**Decisão:**
- id_associado será a chave primária técnica da tabela de associados.
- CPF será o identificador único da pessoa no cadastro, com restrição UNIQUE.

O CPF não será a chave primária técnica.

## B3 — Tratamento de cadastro duplicado

**Decisão:**
- O sistema impedirá novo cadastro quando o CPF já estiver registrado.
- Se o cadastro existente estiver ativo, o sistema informará que o associado já possui cadastro.
- Se estiver desligado, o sistema oferecerá a possibilidade de reativação, preservando o histórico e os períodos anteriores de filiação.

## B4 — Situação do associado

**Decisão:** não manter um campo independente situacao para duplicar informação derivável. A situação será determinada pelos períodos de filiação e pelas regras de negócio correspondentes.

**Observação técnica:** o modelo deverá definir como representar situações intermediárias, como ausência sob acompanhamento, sem confundi-las com o encerramento do vínculo.

## B5 — Data de entrada

**Decisão:** remover data_entrada da entidade/tabela de associados. A data de início será registrada em cada período de filiação por meio de data_inicio, permitindo múltiplos períodos para o mesmo associado.

## B6 — Dados pessoais adicionais

**Decisão:** manter no escopo de levantamento os campos utilizados pelo processo atual de emissão de carteirinhas em Python e LaTeX, incluindo:
- RG e CTPS;
- estado civil;
- profissão;
- nome do cônjuge;
- quantidade de filhos;
- foto;
- número de matrícula.

Esses campos deverão ser avaliados individualmente quanto à finalidade e necessidade. Não significa que todos devam ser obrigatórios no cadastro.

**Diretriz:** aplicar minimização de dados, controle de acesso e proteção adequada, especialmente para dados de terceiros e informações de crianças/adolescentes.

## Diretriz transversal — Segurança e proteção de dados

**Decisão:** segurança e proteção de dados serão requisitos obrigatórios desde a V1.

O projeto deverá prever, conforme aplicável:
- autenticação individual;
- controle de acesso por perfil e princípio do menor privilégio;
- armazenamento seguro de senhas com algoritmo de hash apropriado;
- proteção de dados pessoais e documentos;
- registro de operações relevantes (auditoria);
- backups periódicos e testes de restauração;
- controle de acesso e exportação de arquivos;
- proteção das comunicações e das sessões;
- procedimentos para retenção, descarte e resposta a incidentes.

## B7 — Ficha de inscrição e carteirinha

**Decisão:**
- A ficha de inscrição fará parte da V1.
- A emissão de carteirinhas continuará sendo realizada pelo programa existente em Python e LaTeX.
- A integração/exportação dos dados do novo sistema para alimentar o programa de carteirinhas será planejada posteriormente.

## B8 — Aprovação de documentos pela presidência

**Decisão:** a aprovação digital de documentos não fará parte da V1. O procedimento continuará sendo realizado fora do sistema. A funcionalidade poderá ser reavaliada em versão futura.

## B9 — Perfis de acesso

**Decisão:** a V1 deverá contemplar os seguintes perfis:
- **Administrador:** administração técnica do sistema, usuários, permissões e configurações.
- **Secretário:** cadastro e manutenção dos associados e gestão dos períodos de filiação.
- **Tesoureiro:** registro e consulta de contribuições e informações financeiras.
- **Presidência:** acesso de consulta e acompanhamento, sem aprovação digital de documentos na V1.

As permissões efetivas de cada perfil deverão ser detalhadas em matriz de autorização.

## B10 — Regras das contribuições financeiras

### B10.1 — Pagamento de várias competências

**Decisão:** permitir que um único recebimento seja associado a várias competências. O sistema deverá manter a distribuição do valor entre as competências quitadas.

### B10.2 — Pagamento após desligamento

**Decisão:** permitir o registro posterior de pagamento referente a uma competência em que o associado ainda estava filiado. Não deverão ser geradas cobranças de competências posteriores ao desligamento.

### B10.3 — Valor da contribuição

**Decisão:** o valor poderá mudar por período. Cada competência deverá preservar o valor aplicável à época, sem alteração retroativa quando houver reajuste.

### B10.4 — Inadimplência

**Decisão:** o sistema deverá identificar competências vencidas e não pagas e disponibilizar consulta dos associados em situação de inadimplência. A situação deverá ser atualizada após a baixa do pagamento.

### B10.5 — Correção e cancelamento de pagamentos

**Decisão:** permitir edição ou cancelamento de lançamentos.

**Controle de auditoria obrigatório:** mesmo com a possibilidade de edição/cancelamento, registrar usuário responsável, data e hora, dados anteriores e posteriores e identificação do lançamento afetado. O acesso à operação deverá respeitar as permissões do perfil.

## B11 — Ausência e desligamento

**Decisão de regra de negócio:**
- Até 2 meses de ausência: manter o associado ativo, sem alerta.
- A partir de 3 meses: gerar alerta para a secretaria.
- Ao completar 6 meses sem justificativa: gerar pendência para análise da secretaria.
- O desligamento não será automático. A secretaria deverá conferir o caso e efetivar o encerramento, registrando data, motivo e responsável.
- Justificativas apresentadas deverão ser registradas e consideradas na análise.

**Pontos a detalhar na especificação:**
- Como o sistema identificará o comparecimento/participação (registro de presença, atividade ou outro mecanismo).
- Como será calculado o período de ausência (meses consecutivos e marco inicial).
- Quais justificativas serão aceitas e como serão registradas.
- Se a secretaria poderá efetivar o desligamento diretamente ou se haverá outro procedimento interno de autorização.

## B12 — Atendimento a múltiplas associações

**Decisão:** desenvolver a plataforma para atender várias associações simultaneamente, hospedada centralmente em VPS, com modelo multi-tenant e possibilidade de comercialização como serviço (SaaS).

**Requisitos arquiteturais decorrentes:**
- Cada associação terá seus próprios associados, usuários, documentos e dados financeiros.
- O acesso aos dados deverá ser isolado por associação em todas as consultas, operações, relatórios e exportações.
- Usuários deverão atuar no contexto da associação à qual possuem acesso.
- A administração geral da plataforma deverá ser separada dos perfis administrativos de cada associação.
- A arquitetura deverá permitir evolução para planos, assinaturas e cobrança do serviço, sem presumir que o módulo financeiro das associações seja o mesmo que o faturamento da plataforma.

**Ponto técnico a decidir na modelagem:** estratégia de isolamento multi-tenant no banco de dados e mecanismo de validação do contexto da associação em cada operação.

---

## Pendências que permanecem abertas

1. Confirmar com a instituição/coordenador a manutenção da licença MIT.
2. Validar com a associação a necessidade e a obrigatoriedade de cada dado pessoal adicional.
3. Definir o formato e os campos de exportação para o programa de carteirinhas em Python/LaTeX.
4. Detalhar a matriz de permissões dos quatro perfis.
5. Especificar os critérios de vencimento, baixa, estorno e auditoria das contribuições.
6. Definir como serão registrados os comparecimentos e calculados os períodos de ausência.
7. Definir a estratégia técnica de isolamento multi-tenant e a administração geral da plataforma.
