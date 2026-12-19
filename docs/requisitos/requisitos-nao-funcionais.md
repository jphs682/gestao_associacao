# Requisitos não funcionais

Os requisitos não funcionais orientam qualidade, segurança, operação e manutenção da plataforma. Os detalhes arquiteturais estão no [DAS](../arquitetura/DAS.md), especialmente na seção 15.

- **RNF01 — Usabilidade:** interface web simples, responsiva e acessível por navegadores suportados.
- **RNF02 — Isolamento multi-tenant:** dados de uma associação não podem ser acessados por outra em consultas, relatórios, exportações, arquivos ou auditoria.
- **RNF03 — Autorização no servidor:** toda operação deve validar autenticação, associação ativa e permissão no backend; ocultar botões na interface não é controle suficiente.
- **RNF04 — Comunicação segura:** ambientes de produção devem utilizar HTTPS.
- **RNF05 — Credenciais:** senhas devem ser armazenadas com algoritmo de hash apropriado; nunca em texto puro.
- **RNF06 — Proteção contra abuso:** limitar tentativas de autenticação e aplicar controles de sessão.
- **RNF07 — Auditoria:** registrar operações relevantes e acessos administrativos privilegiados, sem expor dados pessoais desnecessários nos logs.
- **RNF08 — Backup e restauração:** manter backups periódicos, testar restaurações e permitir recuperar uma associação sem afetar as demais.
- **RNF09 — Integridade:** aplicar validações no backend e restrições no banco de dados para preservar consistência.
- **RNF10 — Manutenibilidade:** manter separação de responsabilidades, migrations versionadas e testes automatizados.
- **RNF11 — Portabilidade:** aplicação preparada para implantação em VPS por meio de ambiente reproduzível (Docker/Compose, conforme arquitetura).
- **RNF12 — Navegadores:** definir e documentar a matriz de navegadores suportados antes da homologação.

> **Pendência S11:** disponibilidade, frequência de backup, RPO, RTO, tempos de resposta e níveis de suporte ainda precisam ser definidos.
