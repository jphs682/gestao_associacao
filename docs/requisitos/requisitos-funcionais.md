# Requisitos funcionais

Os requisitos abaixo descrevem o comportamento esperado da plataforma. Prioridade e versão são referências iniciais; itens dependentes de decisão permanecem identificados como “a definir”.

| Código | Módulo | Requisito | Prioridade | Versão | Critério de aceite |
|---|---|---|---|---|---|
| RF01 | Associados | Cadastrar associado | Alta | v1 | Cadastro válido é persistido na associação autenticada. |
| RF02 | Associados | Consultar associado | Alta | v1 | Usuário autorizado consulta apenas registros da própria associação. |
| RF03 | Associados | Atualizar dados do associado | Alta | v1 | Alteração autorizada é persistida e auditada quando aplicável. |
| RF04 | Filiação | Consultar situação derivada do associado | Alta | v1 | Situação é calculada pelos períodos; desligamento é registrado pelo RF19. |
| RF05 | Associados | Impedir novo cadastro com CPF já registrado na associação e, se o cadastro for de associado desligado, oferecer a reativação | Alta | v1 | CPF duplicado na mesma associação é barrado; cadastro desligado oferece reativação. |
| RF06 | Filiação | Consultar histórico do associado | Alta | v1 | Todos os períodos anteriores são apresentados. |
| RF07 | Financeiro | Registrar recebimento | Alta | v1 | Recebimento válido é associado ao associado e à associação. |
| RF08 | Financeiro | Associar recebimento a um associado | Alta | v1 | Associação do lançamento é validada no backend. |
| RF09 | Financeiro | Consultar recebimentos | Alta | v1 | Usuário autorizado consulta os lançamentos da própria associação. |
| RF10 | Financeiro | Visualizar histórico financeiro | Alta | v1 | Histórico é exibido por associado e período. |
| RF11 | Filiação | Reativar associado sem recadastro | Alta | v1 | Reativação cria novo período e preserva os anteriores. |
| RF12 | Filiação | Registrar períodos de filiação (entrada, saída e retorno) | Alta | v1 | Cada retorno cria novo período; sobrepõe o RF06. |
| RF13 | Filiação | Consultar histórico da vida associativa | Média | v1 | Eventos e períodos anteriores podem ser consultados; sobrepõe o RF06. |
| RF14 | Associados | Emitir ficha de inscrição | Alta | v1 | Ficha apresenta os dados definidos pela associação. |
| RF15 | Documentos | Gerar carteirinha | Baixa | Futuro | Fora do sistema na v1; exportação para o programa Python/LaTeX será planejada depois. |
| RF16 | Plataforma | Cadastrar e configurar uma associação | Alta | v1 | Associação é criada com identificador próprio e contexto isolado. |
| RF17 | Plataforma | Gerenciar usuários e perfis de cada associação | Alta | v1 | Usuários e vínculos respeitam a associação e o perfil. |
| RF18 | Segurança | Autenticar usuários e aplicar permissões por perfil | Alta | v1 | Backend valida identidade, associação e permissão em cada operação. |
| RF19 | Filiação | Registrar desligamento com data, motivo e responsável | Alta | v1 | Secretaria confirma e registra o encerramento; nunca é automático. |
| RF20 | Financeiro | Gerar cobranças por competência com o valor vigente | Alta | v1 | Cobrança preserva o valor aplicável à competência. |
| RF21 | Financeiro | Registrar pagamento e distribuí-lo entre competências | Alta | v1 | Soma das alocações corresponde ao valor recebido. |
| RF22 | Financeiro | Editar ou cancelar pagamento com auditoria | Alta | v1 | Operação registra responsável, data/hora e dados anteriores/posteriores. |
| RF23 | Financeiro | Consultar associados inadimplentes | Alta | v1 | Consulta lista competências vencidas e não pagas. |
| RF24 | Financeiro | Configurar valor da contribuição por período | Alta | v1 | Novos valores não alteram cobranças anteriores. |
| RF25 | Ausência | Registrar comparecimento | Média | v1 | Forma de registro aguarda definição S09. |
| RF26 | Ausência | Registrar justificativa de ausência | Média | v1 | Justificativa fica vinculada ao associado e ao período correspondente. |
| RF27 | Ausência | Alertar a secretaria aos 3 meses e gerar pendência aos 6 meses | Alta | v1 | Alerta e pendência seguem B11; desligamento depende de ação humana. |
| RF28 | Associados | Pesquisar por nome, matrícula, CPF e situação | Média | v1 | Resultados respeitam o contexto da associação. |
| RF29 | Segurança | Registrar operações relevantes em auditoria | Alta | v1 | Eventos definidos são registrados com usuário, data/hora e contexto. |
| RF30 | Associados | Emitir ficha de inscrição com dados da associação | Alta | v1 | Documento identifica a associação e os dados do associado. |

## Observações

- RF15 não inclui geração de carteirinha na v1; o processo atual em Python e LaTeX será mantido.
- Aprovação digital de documentos não integra a v1 (B8).
- Os detalhes de permissões estão em `docs/requisitos/matriz-de-permissoes.md`.
- As decisões ainda abertas estão em `docs/requisitos/pendencias.md`.
