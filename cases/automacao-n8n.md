# Plataforma corporativa de automação de processos — n8n self-hosted

**Data:** 07/12/2026  
**Papel:** responsável técnico de ponta a ponta  
**Status:** infraestrutura operacional para homologação; uso de dados financeiros reais condicionado à validação final.

## Contexto e objetivo

Estruturar uma plataforma interna de automação de processos, inicialmente direcionada ao faturamento e financeiro, com possibilidade de expansão a outras áreas. O escopo foi a infraestrutura de execução e seus controles operacionais, não a entrega de workflows financeiros em produção.

## Contribuições

- Provisionamento de máquina virtual dedicada em Proxmox VE, instalação e configuração de Ubuntu Server.
- Implantação do n8n Community self-hosted e PostgreSQL em Docker Compose, com armazenamento persistente e proteção de segredos.
- Integração com DNS corporativo, firewall de borda e Nginx Proxy Manager, com HTTPS e restrição de acesso.
- Aplicação de controles de entrada e saída com nftables, restrição de funcionalidades sensíveis e autenticação administrativa por chave SSH.
- Configuração de backup lógico com Bash, serviços e timers systemd, verificação de arquivos de backup e início de backup da VM.
- Testes de conectividade, disponibilidade, reinicialização e persistência de controles de firewall.
- Preparação de acesso de usuário com privilégio reduzido e documentação técnica e de implantação, totalizando 16 páginas.

## Arquitetura conceitual

```mermaid
flowchart TD
    U[Usuários autorizados] --> P[Proxy reverso HTTPS]
    D[DNS corporativo] -. Resolução .-> P
    P --> F[Controles de rede]
    F --> N[n8n em Docker]
    N --> B[(PostgreSQL)]
    N -.-> K[Backup lógico automatizado]
    B -.-> K
```

Ambiente dedicado em máquina virtual Linux sobre Proxmox. Diagrama ilustrativo, sem detalhes reais de endereçamento ou configurações corporativas.

## Resultados e limites

Ambiente acessível para homologação, com testes de disponibilidade, persistência de firewall após reinicialização e execução bem-sucedida de backups lógicos. A plataforma oferece base para futuras integrações e automações, sem alegação de economia, produtividade ou workflows financeiros já entregues.

A liberação produtiva depende de concluir a homologação de segurança e acesso, validar recuperação em ambiente isolado, assegurar cópia independente de backup e obter aceite funcional. A revisão de versões e o monitoramento integram a evolução operacional.

## Competências

Virtualização, administração Linux, Docker Compose, PostgreSQL, DNS, redes, proxy reverso, TLS, hardening, controle de acesso, Bash, systemd, backup, troubleshooting, documentação, gestão de riscos e implantação de soluções alinhadas ao negócio.

---

*Case profissional generalizado. Não contém documentos internos, credenciais, endereços de infraestrutura, configurações reais, dados financeiros ou código proprietário.*
