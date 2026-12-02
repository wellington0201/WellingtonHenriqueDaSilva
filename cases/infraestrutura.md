# Infraestrutura e continuidade operacional

## Disponibilidade de serviços

**Desafio:** sustentar serviços corporativos e reduzir o impacto de interrupções de conectividade.

**Atuação:** diagnóstico de incidentes, planejamento de conectividade alternativa, acompanhamento de fornecedores, implantação de redundância e testes operacionais.

**Competências:** administração de redes, virtualização, sistemas operacionais, análise de incidentes e continuidade de negócio.

**Resultado qualitativo:** experiência prática na implantação de contingência e no restabelecimento de serviços. A disponibilidade depende de testes recorrentes e manutenção.

## Backup e recuperação

**Atuação:** acompanhamento de rotinas de backup, implantação de backup em nuvem e elaboração de propostas de melhoria da recuperação de ambientes virtualizados.

**Aprendizado:** distinguir execução de backup de capacidade comprovada de restauração, estabelecer critérios de recuperação e documentar evidências.

## Modelo conceitual de laboratório

```mermaid
flowchart LR
 A[Conectividade A] --> G[Gateway de teste]
 B[Conectividade B] --> G
 G --> S[Serviço fictício]
 S --> C[Cópia de segurança de teste]
```

Modelo exclusivamente ilustrativo. Não representa a topologia, controles ou configurações de um ambiente real.
