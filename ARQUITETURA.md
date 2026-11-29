# SFTP com chave SSH no AWS Transfer Family

> **Projeto 01** | Arquitetura


## Desenho

```mermaid
flowchart LR
    U["Usuário<br/>WinSCP + chave SSH"] -->|"SFTP, porta 22"| SG["Grupo de segurança<br/>sg-transfer-sftp<br/>só o seu IP"]
    SG --> T["AWS Transfer Family<br/>servidor SFTP<br/>Gerenciado pelo serviço"]
    T -->|"usa a função IAM do usuário"| IAM["Funções IAM<br/>transfer-demo-*"]
    IAM -->|"recebe 1 política"| POL["Políticas IAM<br/>transfer-demo-politica-*"]
    T -->|"grava e lê arquivos"| S3["Amazon S3<br/>(seu bucket)"]
    T -->|"logs"| CW["Amazon CloudWatch<br/>/aws/transfer/ID-DO-SERVIDOR"]
```

### Diagrama da arquitetura

![Diagrama da arquitetura do Projeto 01: usuário, Internet Gateway, VPC com 2 zonas, Transfer Family, S3, IAM e CloudWatch](imagens/arquitetura-sftp-chave-ssh.png)

## Componentes

| Componente | Nome | Para que serve |
|---|---|---|
| VPC | `transfer-demo-vpc` | Rede onde o servidor fica |
| Sub-redes públicas e IPs elásticos | 2 de cada | Endereço do servidor na internet |
| Grupo de segurança | `sg-transfer-sftp` | Libera a porta 22 só para o seu IP |
| Servidor | `transfer-demo-sftp-chave` | Servidor SFTP com os usuários e as chaves |
| Bucket S3 | `<NOME-DO-BUCKET>` | Guarda os arquivos, uma pasta por usuário |
| Políticas IAM dos usuários | `transfer-demo-politica-financeiro`, `transfer-demo-politica-rh`, `transfer-demo-politica-fornecedor01`, `transfer-demo-politica-fornecedor02`, `transfer-demo-politica-auditor` | Permissões de cada usuário (1 política por função) |
| Funções IAM dos usuários | `transfer-demo-funcao-financeiro`, `transfer-demo-funcao-rh`, `transfer-demo-funcao-fornecedor01`, `transfer-demo-funcao-fornecedor02`, `transfer-demo-funcao-auditor` | Dizem o que cada usuário pode fazer na pasta dele |
| Logs | `/aws/transfer/<ID-DO-SERVIDOR>` | Registro de logins e transferências |

![Infográfico do Projeto 01: problema, autenticação SSH, arquitetura final, rede, usuários e permissões, monitoramento, implantação, serviços, validação e benefícios](imagens/infografico-arquitetura-sftp-ssh.png)

## Fluxo de login

1. O WinSCP conecta na porta 22 do servidor.
2. O servidor compara a chave do usuário com a chave pública cadastrada nele.
3. Se confere, o servidor abre a sessão na pasta do usuário (diretório inicial restrito).
4. Cada envio ou download é feito no S3 com as permissões da função IAM do usuário.

## Permissões por usuário

| Ação no WinSCP | financeiro, recursoshumanos | fornecedor01, fornecedor02 | auditor |
|---|---|---|---|
| Listar a pasta | Sim | Sim | Sim |
| Baixar | Sim | Não | Sim |
| Enviar | Sim | Sim | Não |
| Apagar | Sim | Não | Não |
| Ver a pasta de outro usuário | Não | Não | Não |
