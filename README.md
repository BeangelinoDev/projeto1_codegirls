# Desafio de Projeto | Computação na Nuvem com EC2
Computação em nuvem é usar recursos de TI, como servidores e armazenamento, pela internet, sem precisar comprar hardware físico. É possível alugar apenas o que você precisa de provedores como a AWS.

# Amazon EC2 (Elastic Compute Cloud)
O EC2 é o serviço da AWS que fornece servidores virtuais, chamados instâncias.
* Escalabilidade: É possível aumentar ou diminuir a capacidade de computação conforme a necessidade da aplicação
* Economia e praticidade: Não há necessidade de comprar ou manter hardware físico. Você paga apenas pelo que utiliza, garantindo uma infraestrutura escalável e confiável.

# Armazenamento na Nuvem - Amazon S3
O Amazon S3 é um serviço de armazenamento de objetos em nuvem da AWS. É ideal para armazenar, organizar e recuperar grandes volumes de dados de forma segura e escalável.

# Amazon EBS
O Amazon EBS é um armazenamento de blocos que pode ser anexado a qualquer instância EC2. Ele funciona como um "HD externo" para a sua máquina virtual, permitindo expandir a capacidade de armazenamento de forma rápida e com poucos cliques.

#

## Na prática ✅:
Explorei uma arquitetura severless utilizando serviços da AWS para automatizar o processamento de arquivos:
### 1º Diagrama - Arquitetura com EC2

- **Actor:** envia arquivos para AWS.
- **EC2:** processa arquivos e conecta com EBS e RDS.
- **EBS:** armazenamento persistente (discos adicionais).
- **RDS:** banco relacional gerenciado.

<img width="637" height="528" alt="desafio_diagrama1" src="https://github.com/user-attachments/assets/de2da21a-e4e8-4504-b6f2-b8ccef5ea24e" />

# Ou seja,
Integração de serviços AWS: EC2 conversa com EBS e RDS.

Armazenamento em camadas:
* EBS guarda dados persistentes do sistema (arquivos, logs, aplicações).
* RDS armazena dados estruturados em banco relacional.

Fluxo de processamento de arquivos: o usuário envia 👉 EC2 processa 👉 dados vão para EBS ou RDS.

Arquitetura básica na nuvem: é um exemplo prático de como montar uma aplicação simples usando cálculo (EC2), armazenamento (EBS) e banco de dados (RDS).

#

### 2º Diagrama - Arquitetura Serverless

- **Usuário/Arquivo:** gera ou envia arquivos para a AWS.
- **S3:** armazena os arquivos e dispara uma trigger quando algo novo chega.
- **Lambda:** função que processa ou extrai dados do arquivo automaticamente.
- **DynamoDB:** banco NoSQL que recebe e armazena os dados processados, sem precisar de servidor EC2 dedicado.

<img width="753" height="413" alt="desafio_diagrama2" src="https://github.com/user-attachments/assets/2d3bc73c-005b-460d-abd8-4037148e9cc3" />

# Ou seja,

* O S3 não só armazena arquivos, mas também dispara eventos.
* A Lambda roda código apenas quando necessário, automatizando o fluxo até o DynamoDB.

Isso é útil para processar imagens, logs ou documentos, e ainda reduz custos, já que não precisa de servidores 24h.

## Aprendizados
- Entender como serviços AWS se integram.
- Diferença entre arquiteturas com EC2 vs serverless.
- Como reduzir custos automatizando processos.
