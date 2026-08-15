# Desafio de Infraestrutura Local: LocalStack Desktop e Terraform

Este projeto contém a automação de provisionamento de 3 buckets S3 no LocalStack para hospedagem dos 3 front-ends (`app-frontend-vendas`, `app-frontend-admin`, `app-frontend-cliente`).

## Estrutura do Projeto
```
desafio_terraform_vscode/
├── terraform/
│   └── main.tf               # Código Terraform HCL para criar os buckets e website configuration
├── app-frontend-vendas/      # Front-end da aplicação de Vendas (Desafio 1)
│   ├── index.html
│   ├── style.css
│   └── script.js
├── app-frontend-admin/       # Front-end da aplicação Admin (Desafio 2)
│   ├── index.html
│   └── style.css
├── app-frontend-cliente/     # Front-end da aplicação do Cliente (Desafio 3)
│   ├── index.html
│   ├── style.css
│   └── script.js
└── README.md
```

## Como Rodar no VS Code

### 1. Pré-requisitos
- **LocalStack Desktop**: Aberto e com a instância local iniciada (verifique se o serviço **S3** está com status `Running` na porta `4566`).
- **Terraform**: Instalado e acessível no terminal (`terraform -version`).

### 2. Abrir o Projeto no VS Code
1. Abra o **VS Code**.
2. Vá no menu **Arquivo > Abrir Pasta...** (ou `File > Open Folder...`).
3. Selecione a pasta `desafio_terraform_vscode`.

### 3. Abrir o Terminal Integrado
- Pressione `Ctrl + '` (ou vá no menu superior em **Terminal > Novo Terminal**).

### 4. Executar os Comandos do Terraform
No terminal do VS Code, navegue até a pasta `terraform` e execute os comandos:

```bash
cd terraform
terraform init
terraform plan
terraform apply -auto-approve
```

### 5. Validar no LocalStack Desktop
1. Abra a janela do **LocalStack Desktop**.
2. Vá em **Resources > S3**.
3. Veja os 3 buckets criados com sucesso:
   - `app-frontend-vendas`
   - `app-frontend-admin`
   - `app-frontend-cliente`
