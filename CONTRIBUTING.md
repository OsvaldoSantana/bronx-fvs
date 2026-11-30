# Como contribuir — Bronx FVS

[← Voltar ao README](README.md) · [Arquitetura](docs/ARQUITETURA.md)

## Entenda o contexto primeiro

Leia o propósito, o estado e as limitações no README. Este projeto tem implementação existente, mas a manutenção e os próximos marcos ainda precisam de decisão do mantenedor. Uma proposta de funcionalidade não se torna compromisso de entrega por ser registrada.

Para localizar o trabalho, identifique se ele afeta **abertura de ficha, etapa, critério, revisão, revistoria ou histórico**.

## Relatar um problema

Use o template **Relatar problema** em Issues. Informe a etapa e o critério com dados fictícios, o estado da ficha e o resultado esperado. Separe comportamento esperado, comportamento observado e passos para reprodução.

Use capturas recortadas ou dados fictícios. Não exponha credenciais, dados empresariais, informações pessoais ou registros reais de clientes. Se o relato envolver acesso indevido ou segredo exposto, procure um canal privado já conhecido do mantenedor; não publique o conteúdo sensível em issue aberta.

## Propor uma mudança

Use o template **Propor melhoria** para explicar a dificuldade do usuário, a mudança desejada e como verificar o resultado. Informe o que já existe e qual decisão ainda falta. Não adicione datas, funcionalidades ou planos como aprovados sem evidência.

Mantenha alterações concentradas em uma finalidade. Evite misturar uma revisão documental com movimentação de código, mudança de banco ou reformulação de regras de negócio.

## Preparar um pull request

Um **pull request (PR)** apresenta uma alteração para revisão. Use uma branch própria, descreva o problema, a solução e o comportamento resultante. Cite os arquivos ou decisões que sustentam a mudança.

| Tipo de mudança | Evidência útil |
|---|---|
| Documentação | Links válidos, instruções conferidas e linguagem clara |
| Interface | Captura com dados fictícios e descrição do percurso |
| Regra de cálculo | Entradas, fórmula e resultados esperados |
| Integração | Ambiente usado, contrato e resposta observada sem dados sensíveis |

Para alterações funcionais, use ambiente Supabase separado e uma ficha fictícia. Confira as transições em andamento → revistoria/concluída e as gravações relacionadas afetadas. Tabelas, relações e políticas dependem de contrato externo; não presuma um schema a partir do nome das funções.

## Documentação e convenção visual

Explique do conceito geral ao detalhe. Defina siglas na primeira ocorrência, mantenha comandos coerentes com os arquivos e use diagramas apenas quando ajudarem a entender relações ou decisões.

> **Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. Cor e símbolo sempre vêm acompanhados de texto; “implementado” não significa homologado.

Não use apenas cor para transmitir significado. Preserve nomes de arquivos, evidências e trechos úteis existentes. Diferencie **implementado**, **verificado em execução** e **planejado**.

## Conduta

Trate as pessoas com respeito, critique o comportamento ou a proposta de forma objetiva e aceite correções sustentadas por evidências. Evite exposição de dados, ataques pessoais e discriminação. O mantenedor pode encerrar interações abusivas e solicitar ajustes antes de incorporar uma alteração.

## Cuidados específicos

Não crie fichas ou não conformidades fictícias na base real. O nome do responsável é um campo de preenchimento, não autenticação. Não inclua nomes de equipes, clientes ou cadastros reais no relato.

## Licença e autoria

Não há licença definida no repositório. Não introduza material de terceiros sem origem e autorização compatíveis. Propostas de licença, mudança de finalidade ou distribuição devem ser tratadas como decisões explícitas do titular dos direitos.

