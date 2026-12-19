# Modelo de dados

> **Status:** proposta conceitual. A estratégia de isolamento multi-tenant foi aprovada na decisão S01. O fluxo de presença e ausência ainda depende de S09.

## Princípios

- Toda entidade de negócio pertencente a uma associação carrega `associacao_id`, conforme a estratégia multi-tenant aprovada em S01.
- A chave primária técnica de cada entidade é um identificador interno.
- CPF é único dentro da associação, não globalmente: `UNIQUE (associacao_id, cpf)`.
- A situação do associado é calculada pelos períodos de filiação (B4); não manter `situacao` ou `ativo` duplicados.
- Não armazenar `data_entrada` no associado; cada período possui sua própria `data_inicio` (B5).

## Entidades propostas

| Entidade | Campos principais | Restrições e observações |
|---|---|---|
| Associacao | id, nome, identificador_acesso, configurações | Representa o tenant. |
| Associado | id, associacao_id, nome, cpf, data_nascimento, telefone, endereco, matricula | `UNIQUE (associacao_id, cpf)`; `UNIQUE (associacao_id, matricula)`. Dados adicionais B6 só após validação de finalidade e necessidade. |
| PeriodoFiliacao | id, associacao_id, associado_id, data_inicio, data_fim, motivo_saida, responsavel | No máximo um período aberto por associado; `CHECK (data_fim >= data_inicio)`. |
| ValorContribuicao | id, associacao_id, valor, vigencia_inicio, vigencia_fim | Valor vigente por período; não altera competências já geradas. |
| Cobranca | id, associacao_id, associado_id, competencia, valor_devido, vencimento, status | Uma cobrança por associado e competência, conforme configuração. Não gerar após desligamento. |
| Pagamento | id, associacao_id, associado_id, valor_total, data_pagamento, forma_pagamento, status, registrado_por | Valor monetário em `NUMERIC(12,2)`; `valor_total > 0`. |
| PagamentoCobranca | pagamento_id, cobranca_id, valor_alocado | Registra distribuição do pagamento entre cobranças; soma alocada igual ao valor do pagamento. |
| Usuario | id, nome, email, senha_hash | Conta de autenticação; senha nunca armazenada em texto puro. |
| VinculoUsuario | id, usuario_id, associacao_id, perfil | Associa usuário a uma associação e perfil. Administrador da plataforma possui vínculo administrativo separado. |
| Auditoria | id, associacao_id, usuario_id, operacao, entidade, registro_id, dados_antes, dados_depois, data_hora | Obrigatória para alterações/cancelamentos financeiros e ações administrativas privilegiadas. |
| RegistroPresenca | id, associacao_id, associado_id, data, atividade | Forma de registro e periodicidade aguardam S09. |
| JustificativaAusencia | id, associacao_id, associado_id, periodo_inicio, periodo_fim, motivo, registrada_por | Critérios de aceitação e efeitos aguardam S09. |

## Relacionamentos principais

- Associação 1:N Associados, usuários vinculados, cobranças, pagamentos e registros de presença.
- Associado 1:N Períodos de filiação.
- Associado 1:N Cobranças e pagamentos.
- Pagamento N:N Cobrança por meio de PagamentoCobranca.
- Associado 1:N Registros de presença e justificativas.

## Regras de integridade propostas

- Chaves estrangeiras devem impedir referências entre associações diferentes.
- Índices únicos compostos devem incluir `associacao_id` quando a unicidade for local à associação.
- O banco deverá impedir mais de um período aberto por associado (por índice único parcial, se suportado).
- A soma das alocações de um pagamento deve ser igual ao valor recebido, validada transacionalmente.
- Competência deve ser representada de forma consistente (por exemplo, primeiro dia do mês); decisão final pendente de detalhamento.
- A estratégia aprovada é banco compartilhado com `associacao_id` e PostgreSQL Row Level Security (RLS).
- As políticas RLS devem restringir leitura e escrita ao contexto da associação definido de forma segura em cada transação.
- O usuário de banco utilizado pela aplicação não poderá ser proprietário das tabelas nem possuir `BYPASSRLS`; avaliar `FORCE ROW LEVEL SECURITY`.
- Testes automatizados deverão comprovar que uma associação não consulta, altera, exclui ou referencia dados de outra associação.

## Situação do associado

A situação é calculada pelos períodos de filiação (B4). A representação de “ausência sob acompanhamento” ainda precisa ser definida para não confundir ausência com desligamento.

## Dados pessoais adicionais

RG, CTPS, estado civil, profissão, nome do cônjuge, quantidade de filhos, foto e matrícula foram mencionados por serem utilizados no processo atual de carteirinhas. Cada campo deverá ter finalidade, acesso e retenção avaliados. Não tornar todos obrigatórios por padrão.

## Diagrama conceitual

O diagrama ER definitivo será elaborado após a decisão S09 e o detalhamento técnico das entidades. A estratégia de isolamento multi-tenant descrita neste documento já foi aprovada em S01; os detalhes físicos e as migrations ainda deverão ser implementados e testados.
