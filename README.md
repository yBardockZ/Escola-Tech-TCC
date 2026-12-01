# Escola Tech — Arquitetura Cloud Resiliente e Segura na AWS

> **Projeto de arquitetura (não implementado)** criado como Trabalho de Conclusão do programa **AWS re/Start — Escola da Nuvem**. O trabalho original foi feito em equipe; fui responsável pelo planejamento da arquitetura e pela documentação, e esta versão revisada (diagrama, documentação e estimativa de custos) foi refeita por mim.
> Este repositório contém o desenho da solução, a documentação técnica e a estimativa de custos. A implementação com Terraform está no [roadmap](#roadmap).

![Diagrama de arquitetura](diagrams/arquitetura.png)

## O problema

A Escola Tech (cenário fictício) hospedava o site institucional e a página de matrículas em um **servidor local com capacidade fixa**. Durante campanhas de marketing, picos de tráfego derrubavam o site, causando perda de matrículas e danos à reputação.

## A solução

Migração para a AWS com uma arquitetura **multi-AZ, elástica e segura**, na região `us-east-1`:

| Camada | Serviços | Papel |
| --- | --- | --- |
| Borda | Route 53, CloudFront, AWS WAF, S3 | DNS, CDN, proteção contra ataques (SQLi, IPs maliciosos) e conteúdo estático |
| Rede | VPC, subnets públicas/privadas em 2 AZs, Internet Gateway, NAT Gateway | Isolamento da aplicação e do banco; saída controlada para a internet |
| Processamento | Application Load Balancer, EC2 (t4g.small, Graviton) em Auto Scaling Group | Distribuição de carga, escala automática e self-healing |
| Dados | RDS MySQL Multi-AZ | Banco gerenciado com réplica síncrona e failover automático |
| Segurança | IAM (menor privilégio), Secrets Manager, Security Groups encadeados | Credenciais em runtime com rotação automática, sem senhas em código |
| Observabilidade e auditoria | CloudWatch (+ CloudWatch Agent), CloudTrail | Métricas, alarmes, gatilhos de escala e trilha de auditoria |

## Principais decisões

- **Multi-AZ em todas as camadas** para eliminar pontos únicos de falha.
- **Auto Scaling** com scale-out nas campanhas e scale-in na madrugada para reduzir custo.
- **Instâncias Graviton (t4g)**, com melhor custo-benefício que as equivalentes x86.
- **Security Groups encadeados**: internet → ALB → EC2 → RDS. Cada camada só aceita tráfego da anterior.
- **Secrets Manager + IAM Role**: a aplicação busca a credencial do banco em runtime e a senha pode ser rotacionada sem novo deploy.

Detalhes completos em [docs/arquitetura.md](docs/arquitetura.md).

## Custo estimado

Estimativa na Calculadora de Preços da AWS ([PDF](docs/estimativa-custos.pdf) · [estimativa online](https://calculator.aws/#/estimate?id=eed90bfd3a9e7d464488b26635e45b0afa796e38)): **US$ 263,46/mês** (US$ 3.161,52 em 12 meses).

| Serviço | US$/mês |
| --- | ---: |
| Amazon RDS for MySQL (db.t4g.small, Multi-AZ) | 88,70 |
| NAT Gateway (VPC) | 66,60 |
| Amazon EC2 (3× t4g.small, Savings Plans 3 anos) | 40,59 |
| Application Load Balancer | 39,79 |
| Amazon CloudFront | 15,00 |
| AWS WAF | 11,60 |
| Amazon Route 53 | 0,50 |
| AWS Secrets Manager | 0,45 |
| Amazon S3 | 0,23 |
| **Total** | **263,46** |

*NAT Gateway estimado como 1 NAT Gateway regional ativo nas 2 AZs, equivalente aos dois NAT Gateways representados no diagrama.*

## Revisão pós-entrega

Ao revisar o projeto depois da entrega, identifiquei e corrigi estes pontos na versão atual:

1. **ALB único:** o diagrama original mostrava um ALB por AZ. Um Application Load Balancer é um único recurso que se estende pelas subnets públicas de várias AZs.
2. **Saída das subnets privadas:** as instâncias EC2 precisam acessar o Secrets Manager e baixar atualizações. Foi adicionado um **NAT Gateway** (alternativa mais barata: VPC Endpoints para os serviços AWS usados).
3. **Tipo de instância padronizado** em t4g.small entre a documentação e a estimativa de custos.
4. **Métrica de memória** exige o **CloudWatch Agent** nas instâncias, já que não é coletada por padrão.
5. **Custos omitidos** (NAT Gateway e Secrets Manager) incluídos na estimativa.

## Arquivos

```
├── README.md
├── diagrams/
│   ├── arquitetura.drawio      # fonte editável
│   └── arquitetura.png         # imagem exibida acima
└── docs/
    ├── arquitetura.md          # documentação técnica
    └── estimativa-custos.pdf   # Calculadora de Preços da AWS
```
