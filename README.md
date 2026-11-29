# SFTP com chave SSH no AWS Transfer Family


![Capa: AWS Transfer Family, SFTP com chave SSH](imagens/SFTP%20com%20chave%20SSH%20na%20AWS.png)



Este artigo apresenta um laboratório completo de troca de arquivos por **SFTP** usando o **AWS Transfer Family**, com login por **chave SSH**. Os usuários e as chaves ficam cadastrados no próprio servidor, no modo **Gerenciado pelo serviço**. Os arquivos ficam no **Amazon S3**.

## 1. O que é o projeto

O AWS Transfer Family é um serviço da AWS que oferece servidores SFTP sem que você precise instalar, atualizar ou manter uma máquina. Você cria o servidor pela console, cadastra os usuários e indica onde os arquivos serão gravados.

Neste projeto, o servidor:

- aceita somente o protocolo **SFTP** (porta 22);
- autentica os usuários por **chave SSH**, sem senha;
- grava os arquivos em um bucket do **Amazon S3**, com uma pasta separada para cada usuário;
- registra logins e transferências no **Amazon CloudWatch**.

O laboratório cria cinco usuários de exemplo, cada um com um tipo de acesso diferente, para mostrar como o isolamento entre usuários funciona na prática.

![Infográfico do Projeto 01: problema, autenticação SSH, arquitetura final, rede, usuários e permissões, monitoramento, implantação, serviços, validação e benefícios](imagens/infografico-arquitetura-sftp-ssh.png)

## 2. O problema que ele resolve

Muitas empresas ainda trocam arquivos com parceiros por SFTP: relatórios, pedidos, folhas de pagamento, extratos. Manter um servidor SFTP próprio exige:

- uma máquina ligada o tempo todo, com sistema operacional atualizado;
- controle de usuários, chaves e pastas feito à mão;
- espaço em disco que precisa ser ampliado com o tempo;
- cópias de segurança e monitoramento.

Com o AWS Transfer Family, a AWS cuida do servidor. Os arquivos vão direto para o Amazon S3, que cresce sozinho e já tem alta durabilidade. Você só cuida dos usuários e das permissões.

## 3. Onde se aplica

- **Troca de arquivos com fornecedores:** cada fornecedor envia pedidos e notas para a sua pasta, sem enxergar a dos outros.
- **Integração entre sistemas:** um sistema gera um arquivo à noite e outro sistema busca esse arquivo de manhã, usando chave SSH em vez de senha.
- **Migração de um servidor SFTP antigo:** os parceiros continuam usando SFTP, só muda o endereço do servidor.
- **Entrega de arquivos para auditoria:** um usuário só de leitura baixa documentos sem poder alterar nada.

## 4. O que é uma chave SSH

Uma chave SSH é um par de arquivos gerado no computador do usuário:

| Arquivo | Onde fica | Para que serve |
|---|---|---|
| Chave **privada** (`financeiro_rsa`, `financeiro.ppk`) | Só no computador do usuário | Prova a identidade do usuário. Nunca é enviada nem compartilhada |
| Chave **pública** (`financeiro_rsa.pub`) | Cadastrada no servidor | Permite ao servidor conferir a chave privada |

No login, o WinSCP usa a chave privada para responder a um desafio do servidor. O servidor confere a resposta com a chave pública. A chave privada nunca trafega pela rede. Por isso o login por chave é mais seguro que o login por senha: não há senha para ser descoberta, digitada errada ou reaproveitada.

O WinSCP usa a chave privada no formato `.ppk`. A conversão é feita com o PuTTYgen, que vem junto com o WinSCP (janela de login > **Ferramentas** > **Executar PuTTYgen**), ou automaticamente quando você escolhe a chave `_rsa` no WinSCP.

## 5. Como o login funciona

```mermaid
sequenceDiagram
    participant U as Usuário (WinSCP)
    participant T as Servidor SFTP
    participant S3 as Amazon S3
    U->>T: Conecta na porta 22 com usuário e chave
    T->>T: Confere a chave com a chave pública do usuário
    alt Chave confere
        T-->>U: Login aceito, abre a pasta do usuário
        U->>T: Envia ou baixa arquivo
        T->>S3: Grava ou lê na pasta do usuário (com a função IAM dele)
    else Chave não confere
        T-->>U: Login recusado
    end
```

1. O usuário abre o WinSCP e conecta no endereço do servidor, informando o nome de usuário e a chave privada.
2. O servidor procura o usuário cadastrado nele e confere a chave com a chave pública cadastrada.
3. Se a chave confere, o servidor abre a sessão já dentro da pasta do usuário. A opção **Restrito** impede que ele suba para outras pastas.
4. Em cada envio ou download, o servidor acessa o Amazon S3 usando a **função IAM** do usuário. É essa função que define se ele pode ler, gravar ou apagar.

## 6. Componentes

| Componente | Nome no laboratório | Papel |
|---|---|---|
| VPC com 2 sub-redes públicas | `transfer-demo-vpc` | Rede onde o servidor é criado |
| 2 IPs elásticos | (sem nome) | Endereços públicos fixos do servidor |
| Grupo de segurança | `sg-transfer-sftp` | Libera a porta 22 somente para o seu IP |
| Servidor do AWS Transfer Family | `transfer-demo-sftp-chave` | Recebe as conexões SFTP e guarda os usuários e as chaves |
| Bucket do Amazon S3 | `<NOME-DO-BUCKET>` | Guarda os arquivos, uma pasta por usuário |
| 5 políticas IAM dos usuários | `transfer-demo-politica-financeiro`, `transfer-demo-politica-rh`, `transfer-demo-politica-fornecedor01`, `transfer-demo-politica-fornecedor02`, `transfer-demo-politica-auditor` | Permissões de cada usuário, uma política por função |
| 5 funções IAM dos usuários | `transfer-demo-funcao-financeiro`, `transfer-demo-funcao-rh`, `transfer-demo-funcao-fornecedor01`, `transfer-demo-funcao-fornecedor02`, `transfer-demo-funcao-auditor` | Definem o que cada usuário pode fazer na pasta dele |
| Grupo de logs | `/aws/transfer/<ID-DO-SERVIDOR>` | Registra logins e transferências |

![Diagrama da arquitetura do Projeto 01: usuário, Internet Gateway, VPC com 2 zonas, Transfer Family, S3, IAM e CloudWatch](imagens/arquitetura-sftp-chave-ssh.png)

### Função, política e política em linha

| Termo | O que é |
|---|---|
| **Função IAM** (*role*) | Identidade que o AWS Transfer Family assume em nome do usuário. Não tem senha nem chave. Quem pode assumi-la é definido na política de confiança. |
| **Política IAM** (*policy*) | Documento JSON com as permissões, por exemplo ler ou gravar em uma pasta do bucket. Só vale quando está anexada a uma função. |
| **Política gerenciada pelo cliente** | Política que você cria primeiro, em **IAM** > **Políticas**, e depois anexa a uma função. É o tipo usado nas funções dos usuários. |
| **Política de confiança** | Política da função que diz quem pode assumi-la. Aqui, apenas o serviço `transfer.amazonaws.com`. |

**Regra do projeto:** cada função leva **somente a própria política**. Nunca anexe as políticas dos outros usuários na mesma função, pois isso daria a um usuário as permissões de todos e anularia o isolamento por pasta.
## 7. Usuários e permissões

Cada usuário tem três coisas no servidor: o **nome**, a **chave pública** e a **função IAM**, além da pasta inicial.

| Usuário | Pasta no bucket | Pode fazer | Exemplo de uso |
|---|---|---|---|
| `financeiro` | `financeiro` | Ler, enviar e apagar | Área financeira que troca relatórios |
| `recursoshumanos` | `rh` | Ler, enviar e apagar | Recursos humanos com dados de funcionários |
| `fornecedor01` | `fornecedores/01` | Só enviar | Fornecedor que entrega pedidos |
| `fornecedor02` | `fornecedores/02` | Só enviar | Outro fornecedor, isolado do primeiro |
| `auditor` | `auditoria` | Só ler | Auditor que consulta documentos |

O isolamento acontece em duas camadas:

1. **Pasta inicial restrita:** o usuário só enxerga a própria pasta no WinSCP.
2. **Função IAM:** mesmo que tentasse outro caminho, a função só dá permissão na pasta dele.

O fornecedor precisa listar a pasta (o WinSCP lista ao conectar), mas não consegue baixar o que enviou. O auditor lista e baixa, mas não consegue enviar.

## 8. Segurança

- **Sem senha:** o login depende só da chave privada, que não sai do computador do usuário.
- **Rede restrita:** o grupo de segurança libera a porta 22 só para o seu IP. Nunca use `0.0.0.0/0`.
- **Bucket privado:** o bucket fica com **Bloquear todo o acesso público** ligado. Só o servidor acessa os arquivos.
- **Menor permissão:** cada função IAM só vale para uma pasta e só tem as ações necessárias.
- **Criptografia:** o SFTP criptografa a conexão. O Amazon S3 criptografa os arquivos guardados.
- **Registro:** cada login, aceito ou recusado, fica no CloudWatch.
- **Chaves fora do repositório:** as chaves ficam em `C:\Users\<SEU-USUARIO>\transfer-segredos`, nunca dentro do projeto.

## 9. Vantagens e limitações

**Vantagens**

- É o modelo mais simples do AWS Transfer Family: não precisa de AWS Lambda, AWS Secrets Manager nem API Gateway.
- Login por chave é mais seguro que senha e funciona bem para integração entre sistemas.
- Os usuários são administrados pela própria console do servidor.

**Limitações**

- **Não aceita senha.** Para login com senha, veja o projeto `02-sftp-lambda`.
- Trocar ou revogar uma chave exige editar o usuário no servidor.
- Os usuários ficam presos a este servidor. Se o servidor for recriado, é preciso cadastrar todos de novo.
- Neste modo, o servidor aceita somente SFTP (não FTPS nem FTP).

## 10. Arquivos do projeto e como começar

| Arquivo | Conteúdo |
|---|---|
| [IMPLANTACAO.md](IMPLANTACAO.md) | Passo a passo na console AWS, do início à exclusão |
| [TESTE.md](TESTE.md) | Testes depois da implantação |
| [ARQUITETURA.md](ARQUITETURA.md) | Desenho, componentes e fluxo |
| [dados/](dados/) | Arquivos de exemplo para enviar e baixar |

