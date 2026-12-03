# TMS — Gestão de transportes e fretes

[Voltar ao portfólio](../README.md) · [Outros sistemas corporativos](sistemas.md) · [Gestão e governança](gestao.md)

**Status:** sistema corporativo em produção, com evolução publicada em dezembro de 2026.

**Área:** transformação digital, sistemas empresariais, logística, automação, dados e governança.

## 1. Contexto e desafio de negócio

A operação de fretes envolvia consultas individuais a transportadoras, registros distribuídos em diferentes ferramentas e recuperação manual das informações para conferência posterior. O desafio era conectar essas etapas em um fluxo rastreável, reduzir a duplicação de trabalho e apoiar decisões de contratação de transporte.

A solução evoluiu de um apoio à cotação para uma aplicação operacional que acompanha o ciclo da solicitação até a confirmação da entrega. A centralização definitiva dos registros e a conferência dedicada de documentos de transporte permanecem no plano de evolução.

## 2. Minha responsabilidade

Responsável técnico e funcional pela solução, com atuação na evolução das funcionalidades, manutenção, integrações, regras de negócio, estruturação dos dados, publicação de versões e documentação. A responsabilidade inclui traduzir necessidades operacionais em recursos de sistema e organizar controles que respeitem as responsabilidades das áreas envolvidas.

A atuação é apresentada como experiência profissional em sistemas e processos, não como atribuição de cargo gerencial formal ou autoria exclusiva de toda a implementação.

## 3. Funcionalidades em produção

| Frente | Capacidade entregue |
| --- | --- |
| Entrada de solicitações | Integração com comunicação corporativa, interpretação de informações de pedidos e prevenção de importações duplicadas |
| Cotação de fretes | Motor de cálculo por tabelas tarifárias, integração com API oficial de transportadora, registro manual de alternativas e comparação de valores e prazos |
| Contingência de integração | Estimativas identificadas quando a cotação externa não retorna preço, permitindo validação operacional |
| Controle de decisão | Seleção de transportadora, aprovação por alçadas, devolução para revisão e registro de liberações excepcionais |
| Operação logística | Gestão de urgências, cancelamentos justificados, coletas, despachos, entregas e previsão em dias úteis |
| Integração de informações | Enriquecimento de registros com dados de expedição e referências fiscais provenientes de plataforma de gestão de atividades |
| Histórico | Consolidação de registros históricos e operacionais, pesquisa, filtros, detalhes de cotações e exportação para Excel |
| Indicadores | Frete acumulado, relação frete/valor da nota fiscal, evolução por período e análise de transportadoras |
| Controle de acesso | Autenticação, perfis de usuário, validação de permissões e alçadas no servidor e registros de auditoria |

## 4. Fluxo operacional conceitual

```mermaid
flowchart TD
 A[Solicitação de frete] --> B[Registro e validação de dados]
 B --> C[Comparação de cotações]
 C --> D[Seleção de alternativa]
 D --> E{Aprovação por alçada}
 E -->|Revisar| C
 E -->|Aprovar| F[Gestão de coleta]
 F --> G[Despacho e previsão de entrega]
 G --> H[Confirmação da entrega]
 H --> I[Histórico e indicadores]
 J[Integração de expedição] -.-> G
 J -.-> I
```

Representação conceitual para explicar as capacidades, sem reproduzir configurações, parâmetros ou fluxos internos detalhados.

## 5. Arquitetura e conhecimentos aplicados

| Camada | Tecnologias e conceitos |
| --- | --- |
| Interface web | HTML, CSS, JavaScript |
| Aplicação | Google Apps Script, processamento de regras de negócio e validação de operações |
| Persistência | Google Sheets com dados estruturados, separação de dados operacionais e referências |
| Integrações | APIs REST, tratamento de respostas, sincronização e contingência |
| Dados | Chaves de relacionamento, consolidação de histórico, deduplicação e consultas |
| Segurança e operação | Controle de acesso, auditoria, proteção de credenciais, controle de concorrência e gestão de mudanças |

A arquitetura utiliza serviços em nuvem e ferramentas de produtividade como base para uma solução web. A seleção tecnológica favorece a implantação incremental; crescimento de volume, concorrência e requisitos de segurança exigem avaliação contínua da arquitetura.

## 6. Governança e qualidade operacional

O diferencial do projeto não está apenas no cálculo de fretes, mas na incorporação de regras de decisão ao processo digital:

- Aprovação condicionada ao perfil e à alçada do usuário, validada no servidor.
- Registro de decisões e exceções para apoiar a rastreabilidade.
- Controle de alterações e atualização de versões, com testes fora da produção, backup pré-implantação e procedimento de reversão.
- Documentação funcional orientada às responsabilidades dos usuários e documentação técnica voltada à sustentação.
- Separação entre dados históricos, dados operacionais e referências tarifárias.
- Tratamento explícito de situações que exigem confirmação humana.

Esses controles são descritos funcionalmente; não constituem certificação de segurança, auditoria independente ou garantia de ausência de falhas.

## 7. Valor para o negócio e mensuração

A solução entrega recursos para padronizar a cotação, acompanhar o ciclo de transporte, controlar decisões e dar visibilidade gerencial aos custos e prazos.

| Dimensão | Indicadores úteis para avaliação |
| --- | --- |
| Produtividade | Tempo de cotação e horas de trabalho manual |
| Adoção | Proporção de pedidos registrados exclusivamente no sistema |
| Custos | Frete contratado e relação entre frete e valor da nota fiscal |
| Nível de serviço | Entregas no prazo e atrasos |
| Controle financeiro | Divergências entre frete aprovado e documento de transporte, após implantação da conferência dedicada |

Os indicadores acima são critérios de mensuração, não resultados financeiros comprovados. Dados operacionais, valores e métricas internas não são publicados.

## 8. Evolução planejada

- Consolidar a fonte operacional de registros e aprimorar a base histórica de cobertura das transportadoras.
- Ampliar integrações e otimizar a sincronização de dados.
- Implementar consulta dedicada e conferência de CT-e para faturamento.
- Relacionar frete, custo, venda e margem por operação.
- Evoluir análises gerenciais para apoiar negociação de tabelas, rentabilidade e decisões de transporte.

Esses itens são planejamento, não funcionalidades já entregues.

## 9. Aplicabilidade profissional e comercial

A experiência é relevante para empresas que precisam conectar processos, integrar ferramentas, reduzir retrabalho e estruturar indicadores. Competências transferíveis incluem análise de requisitos, automação, integração de sistemas, governança de processos, gestão de dados e implantação de soluções empresariais.

Uma solução para outra organização requer diagnóstico, requisitos, regras de negócio, arquitetura e desenvolvimento próprios.

**Contato profissional:** [LinkedIn](https://www.linkedin.com/in/wellington-henrique-247116232/).

---

*Case profissional público e conceitual. Não contém código corporativo, dados de clientes, credenciais, identificadores de infraestrutura, parâmetros de aprovação, documentos internos ou detalhes de segurança sensíveis. Não representa oferta de licenciamento da aplicação corporativa.*
