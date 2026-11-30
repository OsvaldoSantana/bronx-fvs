# ✅ Bronx FVS — verificação de serviços

![HTML e JavaScript](https://img.shields.io/badge/linguagens-HTML_%2B_JavaScript-e34f26?labelColor=30363d)
![Supabase](https://img.shields.io/badge/dados-Supabase-3ecf8e?labelColor=30363d)
![Manutenção a definir](https://img.shields.io/badge/manuten%C3%A7%C3%A3o-a_definir-facc15?labelColor=30363d)

**Acompanhe um serviço de obra desde o checklist inicial até a revisão das não conformidades.** FVS significa **Ficha de Verificação de Serviço**: um registro que organiza o que foi inspecionado, o resultado de cada critério e o que precisa ser revisto.

| Público | Uso principal | Estado |
|---|---|---|
| Pessoas responsáveis pela verificação de qualidade em obra | Abrir uma ficha, verificar etapas, registrar observações e acompanhar revistorias | 🟢 Fluxos implementados no cliente; 🟡 manutenção e banco reproduzível a definir |

**Encontre seu caminho:** [Começar](#-começar) · [Usar a FVS](#-usar-a-fvs) · [Como funciona](#-como-funciona) · [Planejamento](#planejamento) · [Arquitetura](docs/ARQUITETURA.md)

> **Legenda:** 🟢 Implementado/evidenciado · 🔵 Em andamento documentado · 🟡 Pendente/a definir · 🟣 Experimental · 🔴 Bloqueio/cuidado concreto. Cor e símbolo sempre vêm acompanhados de texto; “implementado” não significa homologado.

## 🎯 Propósito e direção

A interface reúne verificações **em andamento**, fichas em **revistoria** e o **histórico** concluído. O objetivo demonstrado no código é tornar explícitos os critérios, as respostas e as correções de cada serviço. Novas famílias de serviços, prazos de evolução e política de manutenção estão **a definir**; este repositório não contém um plano de produto aprovado.

> [!IMPORTANT]
> Este repositório contém a interface e referências de cadastro. O banco Supabase usado pela aplicação, suas tabelas, relações e políticas não estão versionados. Clonar os arquivos permite examinar o cliente, mas não reproduz sozinho a operação completa.

## 🚀 Começar

### Para quem vai operar

Peça ao responsável pelo ambiente o endereço autorizado e confirme qual base será usada. A aplicação não contém um fluxo de login. Abrir uma cópia local com a configuração atual pode acessar o mesmo serviço remoto.

### Para quem vai desenvolver

Você precisa de Git, navegador moderno, conexão para as bibliotecas CDN e um servidor HTTP local. Python 3 é uma opção simples para servir os arquivos:

```bash
git clone https://github.com/OsvaldoSantana/bronx-fvs.git
cd bronx-fvs
python -m http.server 8000 --bind 127.0.0.1
```

Acesse [localhost:8000](http://localhost:8000). Em sistemas nos quais o comando é `python3`, substitua `python` por ele.

| Item | Onde conferir | Resultado |
|---|---|---|
| Página inicial | [index.html](index.html) | Interface carregada pelo servidor local |
| Referências | [ref_fvs.json](ref_fvs.json) | Obras, pavimentos, equipes e checklists disponíveis |
| Bibliotecas | Tags `script` em `index.html` | Tailwind e cliente Supabase carregados |
| Ambiente de dados | Constantes `SB_URL` e `SB_KEY` | Projeto autorizado de desenvolvimento |
| Contrato do banco | [Arquitetura](docs/ARQUITETURA.md) | Tabelas e relações confirmadas pelo responsável |

> [!WARNING]
> A configuração Supabase está embutida no HTML. Antes de criar, editar ou excluir fichas em uma cópia de desenvolvimento, use um ambiente de testes definido pelo responsável. Não publique chaves secretas nem dados de pessoas em exemplos.

Não há etapa de build, manifesto npm ou suíte de testes versionada. Abrir por `file://` pode impedir o carregamento do JSON; use HTTP local.

## 🧭 Usar a FVS

| Etapa | Ação na interface | O que registrar |
|---|---|---|
| 1. Abrir | **Nova Verificação (FVS)** | Serviço, obra, localização, responsável e profissionais |
| 2. Verificar | Navegar pelas etapas do checklist | Resultado de cada critério e observações |
| 3. Revisar | **Revisão Final** | Conferência do conjunto antes de finalizar |
| 4. Encaminhar | **Finalizar e Salvar** | Com reprovação, a ficha segue para revistoria; sem reprovação, para concluída |
| 5. Corrigir | Aba **Revistoria** | Correções e condições ainda reprovadas |
| 6. Consultar | Aba **Histórico** | Detalhes das fichas concluídas |

```mermaid
flowchart TD
  A["Nova FVS"] --> B["Em andamento"]
  B --> C{"Há critério reprovado?"}
  C -->|Sim| D["Revistoria"]
  C -->|Não| E["Concluída"]
  D --> F{"Persistem reprovações?"}
  F -->|Sim| D
  F -->|Não| E
```

**Não conformidade (NC)** é um critério reprovado que precisa de tratamento. **N/A** representa “não aplicável”. Essas marcações precisam refletir a inspeção realizada; não são inferidas automaticamente pelo sistema.

## 🧩 Como funciona

| Arquivo | Papel | Como ler |
|---|---|---|
| [index.html](index.html) | Interface, estilos, regras e comunicação Supabase | Comece pelas funções `createFVS`, `finalizeFVS` e `finalizeRevistoria` |
| [ref_fvs.json](ref_fvs.json) | Referências carregadas pelo cliente | Estruturas `obras`, `pavimentos`, `encarregados`, `colaboradores`, `checklists` |
| [dados_fvs.json](dados_fvs.json) | Outro conjunto de critérios por serviço | Sua função atual no projeto está a confirmar; o cliente observado carrega `ref_fvs.json` |
| [docs/ARQUITETURA.md](docs/ARQUITETURA.md) | Estados, dados e limites da integração | Roteiro para manutenção |

As respostas são persistidas remotamente. O `localStorage` guarda o nome preenchido pelo responsável para facilitar a próxima utilização; ele não é um backup das fichas.

<a id="planejamento"></a>

## 🗺️ Planejamento
| Estado | Capacidade ou decisão | Evidência / definição necessária |
|---|---|---|
| 🟢 Implementado | Checklist por etapas e revisão final | `renderCK`, `renderEtapaItems`, `goReview` em `index.html` |
| 🟢 Implementado | Revistoria e histórico | `renderRevistoria`, `finalizeRevistoria`, `verDetalhe` |
| 🟡 A definir | Schema, relações e regras de acesso reproduzíveis | Tabelas referenciadas pelo cliente, sem migrações no repositório |
| 🟡 A definir | Papel de `dados_fvs.json` | Confirmar se será mantido como referência ou utilizado pelo cliente |
| 🟡 A definir | Continuidade, prioridades e critérios de aceite | Decisão do mantenedor; sem prazo aprovado |
| 🟡 A definir | Licença de código e conteúdo | Escolha do titular dos direitos |

## 🤝 Contribuição e licença

Leia [CONTRIBUTING.md](CONTRIBUTING.md). Problemas devem indicar o serviço, a etapa e o comportamento esperado com dados fictícios. Propostas entram como propostas; a abertura de uma issue não aprova automaticamente uma funcionalidade.

**Licença a definir.** Não há `LICENSE` versionado. Código, critérios, marca e cadastros podem ter direitos distintos; não presuma permissão de redistribuição.

