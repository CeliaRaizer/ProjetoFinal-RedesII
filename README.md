# 🖧 Laboratório de Serviços de Rede

Laboratório prático de infraestrutura e serviços de rede desenvolvido com **Docker Compose**, simulando um ambiente de rede corporativa com servidores DNS, Web, FTP, FTPS, SFTP e ferramentas de gerenciamento e diagnóstico.

O projeto tem como objetivo aplicar conceitos de redes de computadores, administração de serviços, resolução de nomes, transferência segura de arquivos, hospedagem web e comunicação entre containers.

## 📌 Tecnologias utilizadas

- **Docker:** conteinerização dos serviços.
- **Docker Compose:** orquestração e gerenciamento dos containers.
- **BIND9:** servidor DNS.
- **Nginx:** servidor web e proxy reverso.
- **vsftpd:** servidor FTP/FTPS.
- **OpenSSH:** servidor SFTP/SCP.
- **Portainer CE:** gerenciamento visual dos containers.
- **Netshoot:** ferramentas para diagnóstico e análise de rede.

## 🏗️ Arquitetura do projeto

O ambiente utiliza uma rede Docker do tipo bridge, chamada `labnet`, com endereçamento IPv4 definido manualmente.

| Serviço | Endereço IP interno | Porta no host |
|---|---|---|
| DNS (BIND9) | 172.30.0.10 | 5354 TCP/UDP |
| Web (Nginx) | 172.30.0.20 | 8080, 8443, 8081 |
| API (Nginx) | 172.30.0.21 | Interna |
| FTP/FTPS | 172.30.0.30 | 2121 |
| SFTP/SCP | 172.30.0.31 | 2222 |
| Portainer | 172.30.0.50 | 9000, 9443 |
| Cliente (Netshoot) | 172.30.0.100 | Acesso interno |

**Rede Docker:** `172.30.0.0/24`

**Gateway:** `172.30.0.1`

## 📂 Estrutura de diretórios

```text
lab-servicos/
│
├── cliente/
│   └── Dockerfile
│
├── dns/
│   ├── named.conf
│   ├── db.172.30.0
│   └── db.angelcorp.com.br
│
├── ftp/
│   ├── Dockerfile.sftp
│   ├── Dockerfile.vsftpd
│   ├── sshd_config
│   ├── vsftpd.conf
│   ├── certs/
│   └── data/
│       └── uploads/
│
├── web/
│   ├── api/
│   ├── certs/
│   ├── conf.d/
│   └── html/
│       ├── srvintra1/
│       ├── srvintra2/
│       └── www/
│
├── docker-compose.yml
└── .gitignore
```

## ⚙️ Serviços implementados

### 1. Servidor DNS – BIND9

Responsável pela resolução de nomes dentro do ambiente de rede.

- Configuração de zonas DNS.
- Resolução direta de nomes.
- Resolução reversa de endereços IP.
- Domínio de laboratório `angelcorp.com.br`.

### 2. Servidor Web – Nginx

Responsável pela hospedagem das páginas e pelo encaminhamento de requisições.

- Hospedagem de páginas HTML e CSS.
- Configuração de múltiplos hosts virtuais.
- Proxy reverso para o serviço interno de API.
- Configuração de HTTPS com certificados.
- Área interna com autenticação HTTP Basic.

### 3. Servidor FTP/FTPS – vsftpd

Responsável pela transferência de arquivos utilizando FTP e sua modalidade protegida.

- Configuração do servidor vsftpd.
- Transferência de arquivos.
- Configuração de conexões passivas.
- Suporte a FTPS com certificados TLS.

### 4. Servidor SFTP/SCP – OpenSSH

Disponibiliza transferência segura de arquivos por meio do protocolo SSH.

- Acesso utilizando SFTP.
- Transferência de arquivos com SCP.
- Configuração do serviço SSH.

### 5. API – Nginx

Serviço interno utilizado como backend para demonstrar o funcionamento do proxy reverso configurado no servidor Web.

### 6. Portainer CE

Interface gráfica para gerenciamento da infraestrutura Docker.

- Visualização dos containers.
- Monitoramento dos serviços.
- Gerenciamento de imagens e volumes.
- Acompanhamento do estado dos containers.

### 7. Cliente de diagnóstico – Netshoot

Container destinado à execução de ferramentas de diagnóstico e testes de conectividade.

Permite realizar verificações de DNS, comunicação entre containers e análise de rede.

## 🚀 Como executar o projeto

### Pré-requisitos

Antes de iniciar, é necessário ter instalado:

- Docker Desktop.
- Docker Compose (integrado ao Docker Desktop).
- Git (opcional, para clonar o repositório).

### 1. Clonar o repositório

```bash
git clone https://github.com/CeliaRaizer/ProjetoFinal-RedesII.git
```

### 2. Acessar a pasta

```bash
cd ProjetoFinal-RedesII
```

### 3. Preparar os arquivos de configuração

Antes de iniciar os containers, configure os arquivos locais necessários, incluindo as chaves privadas, certificados e credenciais de autenticação.

**Importante:** arquivos de chaves privadas e credenciais não são versionados no GitHub. Eles devem ser gerados ou configurados localmente.

### 4. Iniciar os serviços

```bash
docker compose up -d --build
```

### 5. Verificar os containers

```bash
docker compose ps
```

### 6. Visualizar os logs

```bash
docker compose logs -f
```

### 7. Encerrar os serviços

```bash
docker compose down
```

## 🔌 Acessos aos serviços

Após iniciar o ambiente, os serviços podem ser acessados pelas seguintes portas:

| Serviço | Endereço de acesso |
|---|---|
| Portainer HTTPS | https://localhost:9443 |
| Portainer HTTP | http://localhost:9000 |
| Servidor Web HTTP | http://localhost:8080 |
| Servidor Web HTTPS | https://localhost:8443 |
| Serviço Web adicional | http://localhost:8081 |
| DNS | localhost:5354 |
| FTP | localhost:2121 |
| SFTP | localhost:2222 |

**Observações:**
- Os nomes de domínio configurados no DNS dependem da resolução dos registros no ambiente.
- O acesso HTTPS pode apresentar alertas de confiança caso sejam utilizados certificados locais ou autoassinados.
- As portas indicadas são as portas publicadas no computador host.

## 🧪 Testes e validação

O ambiente permite realizar testes práticos de:

- Resolução de nomes DNS.
- Consultas DNS diretas e reversas.
- Conectividade entre containers.
- Acesso a páginas HTTP e HTTPS.
- Funcionamento de hosts virtuais.
- Encaminhamento por proxy reverso.
- Transferência de arquivos via FTP, FTPS, SFTP e SCP.
- Análise de tráfego de rede.
- Gerenciamento de containers Docker.

## 🔐 Segurança

O projeto utiliza mecanismos de proteção e boas práticas de configuração:

- HTTPS para acesso web seguro.
- FTPS para transferência protegida de arquivos.
- SFTP/SCP por meio de SSH.
- Autenticação HTTP Basic na área interna.
- Separação dos serviços em containers.
- Exclusão de chaves privadas e credenciais do versionamento.

**Atenção:** este ambiente é destinado a fins educacionais e testes em laboratório. Não deve ser utilizado diretamente como infraestrutura de produção sem ajustes adicionais de segurança.

## 🎓 Objetivo acadêmico

Projeto desenvolvido no contexto da disciplina de Redes de Computadores, com o propósito de consolidar conhecimentos sobre serviços de rede, protocolos de comunicação, infraestrutura, virtualização e administração de servidores.

---

**Desenvolvido por:** [CeliaRaizer](https://github.com/CeliaRaizer)

**Repositório:** [ProjetoFinal-RedesII](https://github.com/CeliaRaizer/ProjetoFinal-RedesII)
