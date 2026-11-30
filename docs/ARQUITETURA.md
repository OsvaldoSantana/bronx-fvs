# Arquitetura — Bronx FVS

[← Voltar ao README](../README.md)

## 1. Visão do conjunto

O projeto é um cliente web estático: HTML, CSS e JavaScript no mesmo [index.html](../index.html). Ele busca cadastros em [ref_fvs.json](../ref_fvs.json) e acessa o Supabase pelo SDK carregado de CDN.

```mermaid
flowchart TD
  R["Referências e checklists JSON"] --> C["Cliente no navegador"]
  C --> F["fvs: cabeçalho e estado"]
  C --> I["fvs_itens: respostas"]
  C --> N["fvs_ncs: não conformidades"]
  F --> H["Consulta de fichas e histórico"]
  I --> H
  N --> H
```

As tabelas acima são **contratos referenciados pelo cliente**, não um schema confirmado a partir do banco. As definições SQL, constraints, políticas e configurações de ambiente não estão no repositório.

## 2. Fluxos principais

| Função | Responsabilidade observada |
|---|---|
| `createFVS` | Cria a ficha com estado `em_andamento` e dados de abertura |
| `renderCK` e `renderEtapaItems` | Montam navegação e critérios das etapas |
| `setRes` e `setObs` | Gravam individualmente respostas e observações |
| `saveCurrentEtapa` | Atualiza `etapa_atual` e `updated_at` da ficha |
| `finalizeFVS` | Define `revistoria` quando encontra reprovações; caso contrário, `concluida` |
| `renderRevistoria` e `setRevRes` | Apresentam a revistoria e atualizam a correção na interface; `setRevRes` monta uma chamada de gravação sem aguardar nem conferir sua resposta |
| `finalizeRevistoria` | Verifica reprovações remanescentes antes de concluir |
| `verDetalhe` | Carrega cabeçalho, itens e não conformidades para consulta |

As gravações de cabeçalho, itens e não conformidades usam operações distintas. Não há transação de negócio única versionada no cliente. Ao investigar divergências, verifique os resultados de cada chamada, sem assumir que uma mensagem da interface comprova todas as gravações relacionadas.

## 3. Dados locais e remotos

| Informação | Local | Limite |
|---|---|---|
| Opções de obras, equipes e checklists | `ref_fvs.json` | Alterações dependem de atualização do arquivo |
| Cabeçalho, estado e respostas | Supabase | Dependem das relações e permissões do banco remoto |
| Nome do responsável preenchido | `localStorage` | Conveniência no navegador, sem autenticação de identidade |
| Critérios em `dados_fvs.json` | Arquivo adicional | Não carregado pelo fluxo observado; finalidade a definir |

Não inclua cadastros reais em issues ou fixtures. A presença de um campo com nome do responsável não equivale a comprovação de autoria.

## 4. Decisões observadas e limites

O formato de página única reduz a quantidade de etapas para hospedar, mas concentra interface, integração e regras em um arquivo. Tailwind e Supabase vêm de CDNs; acesso à internet faz parte do funcionamento.

O cliente não apresenta login. A proteção do serviço depende do banco e de suas regras; a chave pública identifica o projeto, não substitui autorização. Consulte a [documentação Supabase](https://supabase.com/docs/guides/api/securing-your-api) ao definir grants e RLS.

## 5. Roteiro de manutenção

1. Localize a função correspondente ao comportamento.
2. Confira o formato dos cadastros em `ref_fvs.json`.
3. Confirme com o responsável o contrato real das tabelas e as regras de acesso.
4. Valide o fluxo afetado em um ambiente separado com ficha fictícia.
5. Registre resultado esperado, resultado observado e limitações no pull request.

As prioridades e decisões futuras estão no [planejamento](../README.md#planejamento); este guia descreve a arquitetura observada, sem inventar o funcionamento do servidor.

