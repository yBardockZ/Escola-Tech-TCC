# Documentação Técnica — Arquitetura Cloud Resiliente e Segura (Escola Tech)

## 1. Problema

O site institucional e a página de matrículas da Escola Tech operam em um servidor local com recursos limitados. Durante campanhas de marketing, picos de tráfego causam travamentos e indisponibilidade total, resultando em perda de matrículas e danos à reputação.

**Objetivos da migração para a AWS:**

- **Resiliência:** eliminar pontos únicos de falha.
- **Elasticidade:** capacidade que se ajusta automaticamente à demanda.
- **Eficiência de custo:** instâncias de baixo custo e redução de recursos em períodos ociosos.
- **Segurança:** isolamento de rede, menor privilégio e gestão segura de credenciais.

## 2. Visão geral

- **Região:** `us-east-1` (N. Virginia)
- **Rede:** uma VPC distribuída em **duas Zonas de Disponibilidade**, cada uma com:
  - subnet pública (ALB e NAT Gateway)
  - subnet privada de aplicação (EC2)
  - subnet privada de banco de dados (RDS)

**Fluxo de uma requisição:** Usuário → Route 53 → CloudFront (com WAF) → Internet Gateway → ALB → EC2 → RDS / Secrets Manager. O conteúdo estático é servido pelo CloudFront a partir do S3.

## 3. Camada de borda

| Serviço | Função |
| --- | --- |
| Amazon Route 53 | DNS do domínio da Escola Tech, com alta disponibilidade |
| Amazon CloudFront | CDN: entrega conteúdo estático do S3 e encaminha o conteúdo dinâmico ao ALB (custom origin) |
| AWS WAF | Associado ao CloudFront; bloqueia SQL Injection e IPs maliciosos |
| Amazon S3 | Armazena assets estáticos (imagens, CSS, scripts) |

## 4. Rede

- **Internet Gateway:** entrada e saída de tráfego público da VPC.
- **NAT Gateway** na subnet pública: permite que as instâncias em subnets privadas acessem a internet e serviços AWS (Secrets Manager, atualizações de pacotes) **sem ficarem expostas**.
  - *Produção:* um NAT Gateway por AZ, para evitar dependência entre zonas.
  - *Alternativa de menor custo:* VPC Endpoints (Interface) para Secrets Manager e CloudWatch, e Gateway Endpoint para o S3.

## 5. Processamento

- **Application Load Balancer:** um único ALB, distribuído pelas subnets públicas das duas AZs. Faz terminação SSL/TLS, distribuição de carga e health checks.
- **Amazon EC2:** instâncias **t4g.small** (AWS Graviton) em subnets privadas, executando a aplicação.
- **Auto Scaling Group** abrangendo as duas AZs:
  - mínimo de 2 instâncias (uma por AZ) e máximo definido conforme as campanhas;
  - scale-out em picos e scale-in em períodos ociosos, com políticas baseadas em métricas do CloudWatch;
  - self-healing: instâncias que falham no health check são substituídas automaticamente.
- **Armazenamento:** volumes EBS gp3 (baseline de 3.000 IOPS independente do tamanho).

## 6. Dados

- **Amazon RDS for MySQL** em **Multi-AZ**: instância primária em uma AZ e réplica síncrona em espera (standby) na outra, com failover automático.
- Instância `db.t4g.small`, em subnets privadas de banco, sem acesso público.

## 7. Segurança

**Security Groups encadeados:**

| Security Group | Entrada permitida |
| --- | --- |
| SG-ALB | Internet (`0.0.0.0/0`) nas portas 80 e 443 |
| SG-EC2 | Somente do SG-ALB, na porta da aplicação (8080) |
| SG-RDS | Somente do SG-EC2, na porta 3306 |

**Gestão de credenciais (Secrets Manager + IAM):**

1. As instâncias usam uma **IAM Role** com permissão apenas para ler o segredo do banco (menor privilégio).
2. A aplicação recupera a credencial **em runtime**, via API.
3. Nenhuma senha fica em variáveis de ambiente, código ou arquivos de configuração.
4. A **rotação automática** de senhas não exige novo deploy.

**Auditoria:** AWS CloudTrail registra as chamadas de API da conta.

## 8. Observabilidade

- **Amazon CloudWatch:** métricas de CPU (nativas) e de memória (via **CloudWatch Agent** instalado nas instâncias), alarmes e gatilhos do Auto Scaling.
- Health checks do ALB integrados ao Auto Scaling Group.

## 9. Custos

Estimativa feita na Calculadora de Preços da AWS (ver `estimativa-custos.pdf`). Principais itens: ALB, EC2 (t4g.small com Savings/Reserved de 3 anos), RDS Multi-AZ, CloudFront, WAF, Route 53, S3, **NAT Gateway** e **Secrets Manager**.

**Total estimado: US$ 263,46/mês (US$ 3.161,52 em 12 meses).** [Estimativa online](https://calculator.aws/#/estimate?id=eed90bfd3a9e7d464488b26635e45b0afa796e38).

*NAT Gateway estimado como 1 NAT Gateway regional ativo nas 2 AZs, equivalente aos dois NAT Gateways representados no diagrama.*

## 10. Conclusão

A arquitetura elimina os pontos únicos de falha do servidor local, absorve os picos das campanhas com escala automática, isola aplicação e banco em redes privadas e mantém o custo proporcional ao uso.
