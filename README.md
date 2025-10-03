# ☁️ Desafio AWS – Implementando sua Primeira Stack com CloudFormation

Este repositório contém a documentação do **laboratório prático de AWS Cloud Foundations**, com foco em **Infraestrutura como Código (IaC)** usando **AWS CloudFormation**.  
O objetivo é praticar a criação e execução de templates YAML para provisionar recursos na nuvem.

---

## 🎯 Objetivos de Aprendizagem

- Criar e executar templates com o **CloudFormation**.
- Provisionar instâncias EC2 e grupos de segurança de forma automatizada.
- Aplicar conceitos de IaC (versionamento, reuso, automação).
- Documentar processos técnicos de forma clara.

---

## 🚀 Etapas Realizadas

1. Criação de um **template YAML** contendo uma instância EC2 e um Security Group.
2. Upload do template no **AWS CloudFormation**.
3. Deploy da stack `laboratorio`.
4. Validação: instância EC2 criada e acessível.
5. Limpeza: stack removida para evitar custos.




---


# ☁️ Desafio AWS CloudFormation – Infraestrutura Automatizada

## 📌 Descrição
Este projeto faz parte dos desafios da DIO e tem como objetivo **implementar uma infraestrutura automatizada usando AWS CloudFormation**.  
A stack criada provisiona os seguintes recursos:
- Instância EC2
- Security Group (liberando portas SSH e HTTP)
- Bucket S3

---

## 🚀 Passos Realizados
1. Criação do template `infra-automatizada.yaml`.  
2. Upload do template no **AWS CloudFormation**.  
3. Deploy da stack passando como parâmetro o **KeyPairName**.  
4. Validação dos recursos criados (EC2 rodando, Bucket S3 criado).  



