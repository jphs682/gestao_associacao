# Regras de negócio

| Código | Regra | Origem |
|---|---|---|
| RN01 | O CPF é único dentro de cada associação. Novo cadastro com CPF já registrado na mesma associação é impedido. | B2, B3 |
| RN02 | Se o cadastro existente estiver ativo, informar que já existe. Se estiver desligado, oferecer reativação. | B3 |
| RN03 | A mensagem de duplicidade nunca revela cadastros de outras associações. | B12 |
| RN04 | O desligamento não apaga o cadastro nem o histórico. | B3 |
| RN05 | A reativação cria novo período de filiação e preserva os anteriores. | B3, B5 |
| RN06 | Não pode haver dois períodos abertos para o mesmo associado. | DAS |
| RN07 | A situação do associado é derivada dos períodos de filiação; a representação de ausência sob acompanhamento permanece pendente. | B4 |
| RN08 | Todo pagamento pertence a um associado e a uma associação. | B10, B12 |
| RN09 | Um pagamento pode quitar várias competências, e a distribuição do valor é registrada. | B10.1 |
| RN10 | É permitido registrar posteriormente pagamento de competência em que o associado estava filiado. | B10.2 |
| RN11 | Não são geradas cobranças de competências posteriores ao desligamento. | B10.2 |
| RN12 | Cada competência preserva o valor vigente na época, sem alteração retroativa. | B10.3 |
| RN13 | Inadimplente é o associado com competência vencida e não paga; a situação muda com a baixa do pagamento. | B10.4 |
| RN14 | Editar ou cancelar pagamento exige auditoria com usuário, data/hora, dados anteriores e posteriores e identificação do lançamento. | B10.5 |
| RN15 | Ausência de até 2 meses não gera alerta; a partir de 3 meses gera alerta à secretaria; aos 6 meses sem justificativa gera pendência. | B11 |
| RN16 | O desligamento nunca é automático: a secretaria confere o caso e registra data, motivo e responsável. | B11 |
| RN17 | Justificativas de ausência são registradas e consideradas na análise. | B11 |
| RN18 | Nenhum usuário acessa dados de outra associação em consultas, relatórios, exportações ou auditoria. | B12 |
| RN19 | As permissões de cada perfil são verificadas no backend. | B9, B12 |
| RN20 | A aprovação digital de documentos não existe na v1. | B8 |

## Observação de levantamento

A supervisão da presidência na emissão de documentos foi observada em uma associação; confirmar com o questionário (pergunta 6). Os procedimentos podem variar entre associações e não devem ser generalizados antes da validação.

## Fonte de decisões

As decisões consolidadas e as pendências estão em [pendencias.md](pendencias.md).
