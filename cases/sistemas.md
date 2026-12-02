# Sistemas corporativos e transformação digital

[Voltar ao portfólio](../README.md)

Relatos de soluções elaboradas para necessidades empresariais. Os projetos operacionais e os materiais públicos são distintos: este documento descreve experiência e competências, sem distribuir a implementação corporativa.

## Gestão de licitações e oportunidades

**Status:** experiência em produção.

**Desafio de negócio:** estruturar oportunidades comerciais, acompanhar cotações e reduzir o trabalho manual na organização de informações.

**Minha contribuição:** elaboração e evolução de fluxo digital, automação de etapas, estruturação dos dados e integração com ferramentas de acompanhamento de atividades.

**Tecnologias e conhecimentos:** planilhas estruturadas, automação com Google Apps Script, integração de ferramentas de produtividade e indicadores.

**Valor para o negócio:** visibilidade das oportunidades e maior rastreabilidade do processo. Não são divulgadas métricas internas de desempenho.

### Fluxo conceitual

```mermaid
flowchart LR
 A[Oportunidades] --> B[Triagem e registro]
 B --> C[Acompanhamento de cotações]
 C --> D[Gestão de atividades]
 D --> E[Indicadores]
```

**Aplicações possíveis:** empresas que precisam organizar oportunidades comerciais, prazos, responsabilidades e informações de propostas. Uma nova implementação exige levantamento próprio de requisitos e desenvolvimento independente.

## Gestão de transportes e fretes (TMS)

**Status:** experiência em produção.

**Desafio de negócio:** organizar informações de transporte e apoiar o acompanhamento operacional e gerencial de fretes.

**Minha contribuição:** elaboração de solução digital, evolução de funcionalidades conforme necessidades do processo e estruturação de informações para acompanhamento.

**Competências:** análise de requisitos, regras de negócio, gestão logística, organização de dados e melhoria contínua.

**Valor para o negócio:** centralização de informações e apoio à gestão de transportes.

```mermaid
flowchart LR
 A[Demanda de transporte] --> B[Registro operacional]
 B --> C[Acompanhamento]
 C --> D[Consolidação de informações]
 D --> E[Visão gerencial]
```

**Aplicações possíveis:** distribuidores, empresas de logística e organizações que precisam acompanhar fretes e operações de transporte.

## Identificação técnica e consulta de produtos

**Status:** experiência com soluções utilizadas operacionalmente.

- **Identificação técnica:** elaboração de solução para estruturar informações e padronizar consultas de itens.
- **Consulta de produtos:** elaboração de solução de apoio à identificação e organização de informações de produtos.

**Competências:** requisitos, organização do conhecimento técnico, digitalização de processos e aplicação de conhecimento comercial.

**Valor para o negócio:** apoio à consistência das informações e à execução dos processos técnicos e comerciais.

A proposta de estruturação organizacional relacionada é descrita separadamente no [case de gestão](gestao.md#estruturação-de-processos-e-liderança).

## Migração de ERP

**Status:** implantação validada operacionalmente.

**Desafio:** conduzir a transição de plataforma de um sistema empresarial, preservando a continuidade dos processos.

**Minha contribuição:** inventário e documentação, levantamento de dependências, planejamento da homologação, coordenação com fornecedor especializado, testes funcionais, planejamento de mudança e reversão, validação pós-implantação e acompanhamento das rotinas de backup.

**Divisão de responsabilidades:** configuração especializada da aplicação e do banco de dados conduzida com fornecedor técnico. Minha atuação abrangeu planejamento, coordenação, validação e acompanhamento da entrega.

**Competências:** gestão de mudanças, Linux, virtualização, bancos de dados, homologação, comunicação com usuários e fornecedores.

```mermaid
flowchart LR
 A[Planejamento] --> B[Homologação]
 B --> C[Testes funcionais]
 C --> D{Aceite}
 D -->|Aprovado| E[Mudança]
 D -->|Revisão| B
 E --> F[Validação]
 F --> G[Acompanhamento]
```

**Resultado:** migração implementada e validada, com colaboração do fornecedor especializado.

---

Os fluxos são modelos explicativos, não reproduções dos processos internos. Não são publicados código original, bases de dados, integrações privadas, regras comerciais ou documentos corporativos.
