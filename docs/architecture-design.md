# Design de Arquitetura — Moodle Docker AWS Challenge

---

## Visão Geral

Esta solução implanta o Moodle 4.1 na AWS utilizando Infrastructure as Code com Terraform. A infraestrutura é provisionada na região `us-east-1` do AWS Learn Lab e consiste em uma instância EC2 `t3.medium` executando o Moodle em contêiner Docker, conectada a um banco de dados gerenciado RDS PostgreSQL 15 (`db.t3.micro`) em subnet privada.

O Moodle é executado na EC2 via Docker, usando uma imagem customizada construída a partir de `php:8.1-apache` com todas as extensões PHP obrigatórias do Moodle 4.x. O script `user_data.sh`, renderizado pelo Terraform via `templatefile()`, automatiza a instalação do Docker, o build da imagem e a inicialização dos contêineres no primeiro boot da instância. As credenciais de conexão ao RDS são injetadas pelo Terraform e gravadas em `/opt/moodle/.env` com permissão `600`.

A topologia de rede separa os recursos em camadas: a EC2 fica em subnet pública com IP público automático, acessível via HTTP na porta 80; o RDS fica em subnets privadas sem acesso à Internet, acessível apenas pela EC2 através do Security Group. Esta separação aplica o princípio de defesa em profundidade — mesmo que um atacante descubra o endpoint do RDS, não consegue conectar diretamente sem comprometer a EC2.

As restrições do AWS Learn Lab (sem criação de IAM roles, Route 53, ACM ou CloudFront) moldaram as decisões de design: o acesso IAM da EC2 usa o `LabInstanceProfile` pré-existente via data source, o DNS público automático da EC2 substitui o Route 53, e o acesso ao Moodle ocorre por HTTP na porta 80 sem TLS.

---

## Diagrama de Arquitetura

```
┌─────────────────────────────────────────────────────────────────┐
│  AWS us-east-1                                                  │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  VPC — vpc-044dd42413c13f43b (10.0.0.0/16)              │   │
│  │                                                          │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │  Subnet Pública — 10.0.1.0/24 (us-east-1a)     │    │   │
│  │  │                                                 │    │   │
│  │  │  ┌──────────────────────────────────────────┐  │    │   │
│  │  │  │  Security Group EC2                      │  │    │   │
│  │  │  │  Ingresso: TCP 80 (0.0.0.0/0)           │  │    │   │
│  │  │  │  Ingresso: TCP 22 (IP restrito)          │  │    │   │
│  │  │  │                                          │  │    │   │
│  │  │  │  EC2 t3.medium (i-0f4558c94544cf62f)    │  │    │   │
│  │  │  │  Amazon Linux 2023                       │  │    │   │
│  │  │  │  Docker + Moodle 4.1 (porta 80)          │  │    │   │
│  │  │  └──────────────────────────────────────────┘  │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  │             │ PostgreSQL :5432                           │   │
│  │             ▼                                            │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │  Subnet Privada A — 10.0.2.0/24 (us-east-1a)   │    │   │
│  │  │                                                 │    │   │
│  │  │  ┌──────────────────────────────────────────┐  │    │   │
│  │  │  │  Security Group RDS                      │  │    │   │
│  │  │  │  Ingresso: TCP 5432 (origem: SG EC2)     │  │    │   │
│  │  │  │                                          │  │    │   │
│  │  │  │  RDS PostgreSQL 15 — db.t3.micro         │  │    │   │
│  │  │  │  publicly_accessible = false             │  │    │   │
│  │  │  └──────────────────────────────────────────┘  │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  │                                                          │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │  Subnet Privada B — 10.0.3.0/24 (us-east-1b)   │    │   │
│  │  │  (reservada para o aws_db_subnet_group)         │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  │                                                          │   │
│  │  Internet Gateway → Route Table Pública                 │   │
│  │  0.0.0.0/0 → IGW                                        │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
         ▲
         │ HTTP :80
         │
    🌐 Internet
```

**Fluxo de acesso:**
`Internet → Internet Gateway → Route Table Pública → EC2 (SG: TCP 80) → Docker Moodle → RDS (SG: TCP 5432, origem: SG EC2)`

---

## Decisões de Design

| Componente | Escolha | Justificativa |
|---|---|---|
| Tipo de instância EC2 | `t3.medium` | 2 vCPUs e 4 GB RAM são suficientes para o Moodle em carga educacional. O tipo `t3` está disponível no AWS Learn Lab e tem custo compatível com os créditos da conta Academy. |
| Engine do banco de dados | RDS PostgreSQL 15 | Mantém paridade com o ambiente Docker local (`postgres:15`), eliminando diferenças de comportamento entre desenvolvimento e produção. O PostgreSQL é o banco recomendado para Moodle 4.x. |
| Classe da instância RDS | `db.t3.micro` | Menor classe disponível no Learn Lab, minimizando o consumo de créditos. Suficiente para a carga de um ambiente de estudo. |
| AMI da EC2 | Amazon Linux 2023 | AMI mantida pela AWS com suporte a longo prazo, kernel atualizado e Docker disponível via `dnf` sem repositórios adicionais. |
| Volume EBS | 20 GB gp3 | O volume padrão de 8 GB é insuficiente para o build da imagem Moodle (PHP + extensões + código Moodle ~60 MB). 20 GB garante margem para logs e dados. |
| Topologia de rede | 1 subnet pública + 2 privadas | EC2 em subnet pública para acesso HTTP/SSH; RDS em subnet privada por segurança. Duas AZs distintas são exigidas pelo `aws_db_subnet_group`. |
| Acesso IAM na EC2 | `LabInstanceProfile` via data source | O AWS Learn Lab proíbe criação de recursos IAM. O instance profile `LabInstanceProfile` pré-existente é referenciado via `data "aws_iam_instance_profile"` sem criar nenhum recurso IAM. |
| Imagem Docker | Build local (`php:8.1-apache`) | A imagem Bitnami foi removida do Docker Hub. O build local usa o mesmo Dockerfile do ambiente local do projeto, garantindo consistência entre os ambientes. |
| Sem HTTPS | HTTP porta 80 | ACM e CloudFront não estão disponíveis no AWS Learn Lab. O DNS público automático da EC2 é suficiente para o ambiente educacional. |

---

## Componentes

### VPC

| Atributo | Valor |
|---|---|
| ID | `vpc-044dd42413c13f43b` |
| CIDR | `10.0.0.0/16` |
| Região | `us-east-1` |
| DNS Hostnames | habilitado (`enable_dns_hostnames = true`) |
| DNS Support | habilitado (`enable_dns_support = true`) |

Contém toda a infraestrutura do projeto. O DNS habilitado permite que a EC2 receba um hostname público automático.

### Subnets

| Nome | Tipo | CIDR | AZ | Recurso hospedado |
|---|---|---|---|---|
| `moodle-challenge-public-subnet` | Pública | `10.0.1.0/24` | us-east-1a | EC2 t3.medium |
| `moodle-challenge-private-subnet-a` | Privada | `10.0.2.0/24` | us-east-1a | RDS PostgreSQL |
| `moodle-challenge-private-subnet-b` | Privada | `10.0.3.0/24` | us-east-1b | Subnet group RDS (AZ-B obrigatória) |

A subnet pública tem `map_public_ip_on_launch = true`, garantindo IP público automático para a EC2. As subnets privadas não têm rota para o Internet Gateway.

### Internet Gateway e Route Table

O Internet Gateway `moodle-challenge-igw` está associado à VPC e permite tráfego entre a subnet pública e a Internet. A Route Table pública `moodle-challenge-public-rt` tem a rota `0.0.0.0/0 → IGW` e está associada à subnet pública. As subnets privadas usam a route table padrão da VPC, sem rota para o IGW.

### Security Group — EC2

**Nome:** `moodle-challenge-ec2-sg`

| Direção | Protocolo | Porta | Origem | Propósito |
|---|---|---|---|---|
| Ingresso | TCP | 80 | `0.0.0.0/0` | Acesso HTTP público ao Moodle |
| Ingresso | TCP | 22 | IP restrito (`/32`) | Acesso SSH administrativo |
| Egresso | Todos | Todos | `0.0.0.0/0` | Download de pacotes, conexão ao RDS |

### Security Group — RDS

**Nome:** `moodle-challenge-rds-sg`

| Direção | Protocolo | Porta | Origem | Propósito |
|---|---|---|---|---|
| Ingresso | TCP | 5432 | SG da EC2 (`sg-id`) | PostgreSQL exclusivamente da aplicação |
| Egresso | Todos | Todos | `0.0.0.0/0` | Comunicação de retorno |

A origem do ingresso é o ID do Security Group da EC2 — não um bloco CIDR — garantindo que apenas instâncias associadas àquele SG possam conectar ao banco.

### Instância EC2

| Atributo | Valor |
|---|---|
| ID | `i-0f4558c94544cf62f` |
| Tipo | `t3.medium` (2 vCPUs, 4 GB RAM) |
| AMI | Amazon Linux 2023 (`ami-0d5270c32e114c291`) |
| Subnet | `moodle-challenge-public-subnet` (us-east-1a) |
| IP público | Automático (`map_public_ip_on_launch = true`) |
| DNS público | `ec2-3-210-205-216.compute-1.amazonaws.com` |
| Key pair | `moodle-challenge-key` (RSA 4096) |
| IAM profile | `LabInstanceProfile` (via data source) |
| Volume EBS | 20 GB gp3 |

No boot, o `user_data.sh` executa automaticamente: atualização de pacotes, instalação do Docker 25, instalação do Docker Compose v2, build da imagem Moodle (`php:8.1-apache` + extensões PHP + Moodle 4.1) e `docker compose up -d`.

### RDS PostgreSQL

| Atributo | Valor |
|---|---|
| Identificador | `moodle-challenge-db` |
| Engine | PostgreSQL 15 |
| Classe | `db.t3.micro` |
| Armazenamento | 20 GB gp2 |
| Endpoint | `moodle-challenge-db.cdw6ssu44b12.us-east-1.rds.amazonaws.com` |
| Porta | 5432 |
| Multi-AZ | Não (ambiente educacional) |
| `publicly_accessible` | `false` |
| Subnet group | `moodle-challenge-db-subnet-group` (us-east-1a + us-east-1b) |

---

## Segurança

**Isolamento de rede:** O RDS está em subnets privadas sem rota para o Internet Gateway. Mesmo que o Security Group fosse aberto (o que não é o caso), o RDS não teria IP público acessível externamente. A combinação de subnet privada + `publicly_accessible = false` + Security Group restrito ao SG da EC2 forma três camadas independentes de isolamento.

**Princípio do menor privilégio nos Security Groups:** A porta 5432 do RDS aceita conexões exclusivamente do Security Group da EC2 — não de um bloco CIDR. Qualquer nova instância fora desse SG não consegue conectar ao banco, mesmo dentro da mesma VPC. A porta 22 da EC2 está restrita ao IP `/32` do operador.

**Gerenciamento de credenciais:** As variáveis sensíveis `db_password`, `db_username` e `ec2_public_key` são declaradas com `sensitive = true` no Terraform e fornecidas via `terraform.tfvars` (ignorado pelo `.gitignore`). O arquivo `/opt/moodle/.env` na EC2 tem permissão `600` (apenas root lê). Nenhuma credencial aparece em texto literal em arquivos versionados.

**IAM sem criação de roles:** O `LabInstanceProfile` pré-existente é referenciado via `data "aws_iam_instance_profile"`. Nenhum bloco `resource "aws_iam_*"` existe no código Terraform, respeitando as restrições do Learn Lab e seguindo o princípio do menor privilégio.

**Estado do Terraform:** O `terraform.tfstate` é ignorado pelo `.gitignore` e não foi versionado, evitando que senhas gravadas em texto no estado fiquem expostas no repositório.

---

## Escalabilidade

**Limitações atuais do ambiente educacional:**
- EC2 em AZ única — sem redundância de compute
- RDS sem Multi-AZ — sem failover automático de banco
- Sem Load Balancer — tráfego direto para a EC2
- Sem Auto Scaling — capacidade fixa (`t3.medium`)
- Sem HTTPS — ACM e CloudFront indisponíveis no Learn Lab
- Credenciais temporárias (~4h) — inviabilizam automação contínua de CI/CD

**Caminhos para produção:**

| Melhoria | Mudança no Terraform |
|---|---|
| Alta disponibilidade de compute | Substituir `aws_instance` por `aws_autoscaling_group` + `aws_launch_template` |
| Balanceamento de carga + HTTPS | Adicionar `aws_lb`, `aws_lb_listener` e `aws_acm_certificate` |
| Banco com failover | Habilitar `multi_az = true` na `aws_db_instance` |
| DNS próprio | Adicionar `aws_route53_zone` e `aws_route53_record` |
| Cache de sessão | Adicionar `aws_elasticache_cluster` (Redis) |
| Estado remoto | Configurar `backend "s3"` com `aws_s3_bucket` e `aws_dynamodb_table` para lock |

---

## Custo Estimado

Estimativa para uso contínuo (730 horas/mês) na região `us-east-1`, instâncias On-Demand.

| Serviço | Tipo/Configuração | Custo estimado (USD/mês) |
|---|---|---|
| EC2 | `t3.medium`, On-Demand, 730h | ~$30,37 |
| RDS PostgreSQL | `db.t3.micro`, 20 GB gp2, 730h | ~$25,92 |
| Armazenamento EBS (EC2) | 20 GB gp3 | ~$1,60 |
| Transferência de dados | 10 GB saída estimada | ~$0,90 |
| **Total estimado** | | **~$58,79** |

> Valores obtidos via [AWS Pricing Calculator](https://calculator.aws/) para a região `us-east-1`, novembro de 2026. No AWS Learn Lab os recursos são cobertos pelos créditos da conta Academy e não geram custo direto ao aluno, mas devem ser destruídos com `terraform destroy` ao final de cada sessão para preservar o crédito disponível.
