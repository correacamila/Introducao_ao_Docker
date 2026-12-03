# 🐳 Aplicação Flask com Docker e Docker Compose

> Projeto desenvolvido para praticar virtualização, containerização e integração de serviços utilizando Docker e Docker Compose.

---

## 🎯 Objetivo

Desenvolver uma aplicação web com **Python e Flask**, integrada ao banco de dados **MySQL** e ao servidor **Apache**, utilizando Docker para executar e gerenciar os serviços.

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| 🐍 Python | Linguagem de programação |
| 🌐 Flask | Desenvolvimento web |
| 🐳 Docker | Containerização |
| ⚙️ Docker Compose | Orquestração dos serviços |
| 🗄️ MySQL | Banco de dados |
| 🌍 Apache | Servidor web e proxy reverso |
| 🐧 Lubuntu | Sistema operacional |
| 💻 VirtualBox | Máquina virtual |
| 🔐 SSH | Acesso remoto |

---

## 📁 Estrutura do projeto

```text
projeto-flask/
├── app.py
├── compose.yaml
├── Dockerfile
├── .env
├── .gitignore
├── httpd.conf
└── requirements.txt
```

---

# 🚀 Desenvolvimento — Passo a passo

## 1️⃣ Preparação da máquina virtual

- Criação de uma máquina virtual no VirtualBox com Lubuntu.
- Configuração da rede no modo Bridge.
- Instalação do Docker, Docker Compose, Tree e SSH.

Comandos utilizados:

```bash
sudo apt update
sudo apt install docker.io docker-compose-v2 tree openssh-server -y
sudo systemctl enable --now docker
sudo systemctl enable --now ssh
```

Para identificar o IP:

```bash
hostname -I
```

Acesso remoto:

```bash
ssh USUARIO@IP_DA_VM
```

---

## 2️⃣ Verificação do Docker

Foram verificadas as versões instaladas:

```bash
docker --version
docker compose version
```

Teste de funcionamento:

```bash
sudo docker run hello-world
```

---

## 3️⃣ Criação da aplicação Flask

Foi criado o diretório do projeto:

```bash
mkdir ~/projeto-flask
cd ~/projeto-flask
```

Em seguida, foi desenvolvido o arquivo `app.py`, contendo a aplicação Flask e sua página inicial.

---

## 4️⃣ Configuração das dependências

Foi criado o arquivo `requirements.txt`:

```txt
Flask==3.1.2
mysql-connector-python
```

As bibliotecas permitem executar a aplicação e realizar a conexão com o MySQL.

---

## 5️⃣ Criação do Dockerfile

Foi criado o arquivo `Dockerfile` utilizando a imagem base `python:3.14-slim`.

Ele é responsável por configurar o ambiente, instalar as dependências, copiar os arquivos e iniciar a aplicação na porta 5000.

---

## 6️⃣ Construção e execução do container

Construção da imagem:

```bash
sudo docker build -t flask-app .
```

Execução:

```bash
sudo docker run -d -p 5000:5000 --name meu-flask flask-app
```

Teste pelo navegador:

```text
http://IP_DA_VM:5000
```

---

## 7️⃣ Integração com MySQL

A aplicação foi atualizada com as seguintes rotas:

| Rota | Função |
|---|---|
| `/` | Página inicial |
| `/sobre` | Informações do projeto |
| `/contato` | Contato |
| `/alunos` | Consulta aos alunos cadastrados |

Também foi implementada a conexão com o banco de dados MySQL.

---

## 8️⃣ Configuração do ambiente

Foi criado o arquivo `.env` para armazenar as credenciais do banco de dados.

O arquivo foi incluído no `.gitignore` para evitar o envio das informações ao GitHub.

---

## 9️⃣ Configuração do Docker Compose

Foi criado o arquivo `compose.yaml`, organizando três serviços:

- **db:** executa o MySQL 8.0.
- **flask:** executa a aplicação Python.
- **server:** executa o Apache 2.4.

Também foi configurado o volume `mysql_data` para armazenar os dados do banco.

---

## 🔟 Configuração do Apache

Foi criado o arquivo `httpd.conf`, configurando o Apache como proxy reverso.

Assim, as requisições recebidas pela porta 80 são encaminhadas para o Flask, utilizando o endereço interno `flask:5000`.

---

## 1️⃣1️⃣ Inicialização dos serviços

Para construir as imagens e iniciar os três serviços:

```bash
sudo docker compose up -d --build
```

Para verificar os containers:

```bash
sudo docker compose ps
```

---

## 1️⃣2️⃣ Testes da aplicação

Foram testadas as seguintes páginas pelo navegador:

```text
http://IP_DA_VM/
http://IP_DA_VM/sobre
http://IP_DA_VM/contato
http://IP_DA_VM/alunos
```

Os testes verificaram o funcionamento das páginas e a integração entre Flask e MySQL.

---

## 1️⃣3️⃣ Teste de persistência

Para verificar se os dados continuavam armazenados após o encerramento dos serviços:

**1.** Encerramento:

```bash
sudo docker compose down
```

**2.** Reinicialização:

```bash
sudo docker compose up -d
```

**3.** Verificação:

```bash
sudo docker compose ps
```

**4.** Acesso novamente à rota:

```text
http://IP_DA_VM/alunos
```

Os registros permaneceram disponíveis graças ao volume `mysql_data`.

---

# 📂 Principais arquivos

| Arquivo | Função |
|---|---|
| `app.py` | Aplicação Flask |
| `requirements.txt` | Dependências |
| `Dockerfile` | Construção da imagem |
| `compose.yaml` | Gerenciamento dos serviços |
| `.env` | Variáveis de ambiente |
| `httpd.conf` | Configuração do Apache |
| `.gitignore` | Arquivos ignorados pelo Git |

---

# 🎯 Resultado final

Ao final da atividade, foi desenvolvida uma aplicação integrada utilizando três serviços:

- 🐍 Flask para executar a aplicação.
- 🗄️ MySQL para armazenar os dados.
- 🌍 Apache para receber e encaminhar as requisições.

A atividade permitiu compreender a criação de imagens, execução de containers, comunicação entre serviços e persistência de dados com Docker.

---


# 👥 Integrantes

### Camila Corrêa dos Santos e Arthur Campos de Oliveira Barbosa

🎓 **Turma:** 2° Informática

---
