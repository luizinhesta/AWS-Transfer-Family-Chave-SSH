# SFTP com chave SSH no AWS Transfer Family

> **Projeto 01** | Implantação (passo a passo)


O usuário entra com **usuário e chave SSH**. Os usuários ficam cadastrados no próprio servidor.

Passo a passo do início ao fim, pela console AWS em português. Siga as partes na ordem.

> **Custo:** o servidor cobra por hora enquanto existir. Ao terminar os testes, faça a Parte 9 (excluir tudo).

## Parte 1. Preparação

1. Na console AWS, selecione a região **Leste dos EUA (Norte da Virgínia) us-east-1** (canto superior direito). Use essa região em todos os passos.
2. Instale o WinSCP (`https://winscp.net`).
3. Descubra o seu IP público (pesquise "meu IP" no navegador). Anote no formato `x.x.x.x/32`. Ele entra no lugar de `<SEU-IP>`.
4. Crie uma pasta **fora do repositório** para as chaves. No PowerShell:

   ```powershell
   mkdir C:\Users\<SEU-USUARIO>\transfer-segredos
   ```

5. Anote os valores abaixo. Eles aparecem neste guia entre `< >` e você troca pelo valor do seu ambiente em todos os passos, inclusive dentro dos JSON.

   | Texto no guia | O que é | Onde obter |
   |---|---|---|
   | `<SEU-IP>` | Seu IP público no formato `x.x.x.x/32` | Passo 3 desta parte |
   | `<SEU-USUARIO>` | Nome da sua pasta de usuário no Windows | No PowerShell: `$env:USERNAME` |
   | `<ID-DA-CONTA>` | Número da conta AWS (12 dígitos) | Console AWS > clique no seu nome (canto superior direito) > **ID da conta** |
   | `<NOME-DO-BUCKET>` | Nome do bucket S3 (único no mundo) | Você escolhe na Parte 3 |
   | `<ID-DO-SERVIDOR>` | ID do servidor, começa com `s-` | Aparece ao criar o servidor |
> Se você já fez as Partes 1 a 4 em outra implantação e não excluiu, pule direto para a Parte 5.

## Parte 2. Rede

**VPC**

1. Abra **VPC** > **Suas VPCs** > **Criar VPC**.
2. Escolha **VPC e mais** e preencha:
   - **Geração automática de etiqueta de nome**: `transfer-demo`
   - **Bloco CIDR IPv4**: `10.20.0.0/16`
   - **Número de zonas de disponibilidade**: `2`
   - **Número de sub-redes públicas**: `2`
   - **Número de sub-redes privadas**: `2`
   - **Gateways NAT**: `Nenhum`
   - **Endpoints da VPC**: `Nenhum`
3. Clique em **Criar VPC**. Resultado: VPC `transfer-demo-vpc` criada.

![VPC transfer-demo-vpc criada, com 2 sub-redes públicas e 2 privadas (mapa de recursos).](imagens/imagem%20(26).png)

*VPC transfer-demo-vpc criada, com 2 sub-redes públicas e 2 privadas (mapa de recursos).*

**Grupo de segurança**

1. Abra **VPC** > **Grupos de segurança** > **Criar grupo de segurança**.
2. **Nome do grupo de segurança**: `sg-transfer-sftp`. **Descrição**: `SFTP do laboratorio`. **VPC**: `transfer-demo-vpc`.
3. **Regras de entrada** > **Adicionar regra**: **Tipo** `SSH` (porta 22), **Origem** `Personalizado` com `<SEU-IP>`. Crie só essa regra.
4. Clique em **Criar grupo de segurança**.

![Grupo de segurança com a regra de entrada SSH (porta 22) liberada só para o seu IP.](imagens/imagem%20(25).png)

*Grupo de segurança com a regra de entrada SSH (porta 22) liberada só para o seu IP.*

**IPs elásticos** (2, um por sub-rede pública)

1. Abra **EC2** > **IPs elásticos** > **Alocar endereço IP elástico** > **Alocar**.
2. Repita para ter 2 IPs.

![Os 2 IPs elásticos alocados.](imagens/imagem%20(18).png)

*Os 2 IPs elásticos alocados.*

## Parte 3. Bucket S3

1. Abra **Amazon S3** > **Buckets** > **Criar bucket**.
2. **Tipo de bucket**: `Uso geral`. **Nome do bucket**: escolha um nome único no mundo, só com letras minúsculas, números e hífens (por exemplo `transfer-demo-dados-` seguido das suas iniciais e um número). Esse é o seu `<NOME-DO-BUCKET>`: anote e use em todos os passos. Mantenha **Bloquear todo o acesso público** marcado e o restante no padrão.
3. Clique em **Criar bucket**. Se aparecer que o nome já existe, escolha outro e use o novo nome em todos os passos.
4. Abra o bucket e, com **Criar pasta**, crie: `financeiro`, `rh`, `fornecedores/01`, `fornecedores/02` e `auditoria`.

![Bucket com as pastas auditoria, financeiro, fornecedores e rh.](imagens/imagem%20(20).png)

*Bucket com as pastas auditoria, financeiro, fornecedores e rh.*
5. Abra a pasta `auditoria` > **Carregar** e envie o arquivo `dados/documento-auditoria.txt` do repositório.

![Arquivo documento-auditoria.txt na pasta auditoria.](imagens/imagem%20(22).png)

*Arquivo documento-auditoria.txt na pasta auditoria.*

## Parte 4. Políticas e funções IAM

Esta parte tem duas etapas, nesta ordem:

1. **Criar as 5 políticas** (uma por usuário). A política é o JSON com as permissões na pasta do usuário.
2. **Criar as 5 funções** (uma por usuário). Ao criar cada função de usuário, você anexa a política dela.

> **Política** diz *o que pode ser feito* (ler, gravar, apagar em qual pasta). **Função** é a identidade que o Transfer Family assume para acessar o S3, e é ela que recebe a política. São **5 funções**, e cada função de usuário recebe **somente 1 política**, a dela. Nunca anexe as políticas dos outros usuários na mesma função.

| Usuário | Política (criar primeiro) | Função (criar depois, com a política anexada) |
|---|---|---|
| financeiro | `transfer-demo-politica-financeiro` | `transfer-demo-funcao-financeiro` |
| rh | `transfer-demo-politica-rh` | `transfer-demo-funcao-rh` |
| fornecedor01 | `transfer-demo-politica-fornecedor01` | `transfer-demo-funcao-fornecedor01` |
| fornecedor02 | `transfer-demo-politica-fornecedor02` | `transfer-demo-funcao-fornecedor02` |
| auditor | `transfer-demo-politica-auditor` | `transfer-demo-funcao-auditor` |

### 4.1 Criar as 5 políticas

Antes de colar cada JSON, troque `<NOME-DO-BUCKET>` pelo nome do seu bucket. Repita para cada política (Política 1 a Política 5, abaixo):

1. Abra **IAM** > **Políticas** > **Criar política**.
2. Clique na aba **JSON**, apague o texto e cole o JSON da política.
3. Clique em **Próximo**.
4. Em **Nome da política**, digite o nome indicado acima do JSON. Clique em **Criar política**.
**Política 1. `transfer-demo-politica-financeiro`**

Nome da política: `transfer-demo-politica-financeiro`. Ela será anexada à função `transfer-demo-funcao-financeiro` no passo 4.2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>", "Condition": { "StringLike": { "s3:prefix": ["financeiro", "financeiro/*"] } } },
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>/financeiro/*" }
  ]
}
```

**Política 2. `transfer-demo-politica-rh`**

Nome da política: `transfer-demo-politica-rh`. Ela será anexada à função `transfer-demo-funcao-rh` no passo 4.2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>", "Condition": { "StringLike": { "s3:prefix": ["rh", "rh/*"] } } },
    { "Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>/rh/*" }
  ]
}
```

**Política 3. `transfer-demo-politica-fornecedor01`** (só envia)

Nome da política: `transfer-demo-politica-fornecedor01`. Ela será anexada à função `transfer-demo-funcao-fornecedor01` no passo 4.2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>", "Condition": { "StringLike": { "s3:prefix": ["fornecedores/01", "fornecedores/01/*"] } } },
    { "Effect": "Allow", "Action": ["s3:PutObject"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>/fornecedores/01/*" }
  ]
}
```

**Política 4. `transfer-demo-politica-fornecedor02`** (só envia)

Nome da política: `transfer-demo-politica-fornecedor02`. Ela será anexada à função `transfer-demo-funcao-fornecedor02` no passo 4.2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>", "Condition": { "StringLike": { "s3:prefix": ["fornecedores/02", "fornecedores/02/*"] } } },
    { "Effect": "Allow", "Action": ["s3:PutObject"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>/fornecedores/02/*" }
  ]
}
```

**Política 5. `transfer-demo-politica-auditor`** (só lê)

Nome da política: `transfer-demo-politica-auditor`. Ela será anexada à função `transfer-demo-funcao-auditor` no passo 4.2.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>", "Condition": { "StringLike": { "s3:prefix": ["auditoria", "auditoria/*"] } } },
    { "Effect": "Allow", "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::<NOME-DO-BUCKET>/auditoria/*" }
  ]
}
```

![As 5 políticas criadas (IAM > Políticas, filtro "Gerenciadas pelo cliente").](imagens/imagem%20(17).png)

*As 5 políticas criadas (IAM > Políticas, filtro "Gerenciadas pelo cliente").*

### 4.2 Criar as 5 funções

**Funções dos usuários (repita para cada usuário da tabela)**

1. Abra **IAM** > **Funções** > **Criar função**.
2. Marque **Política de confiança personalizada**, apague o texto e cole (o mesmo JSON serve para as 5 funções). Troque `<ID-DA-CONTA>` pelo número da sua conta AWS:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Principal": { "Service": "transfer.amazonaws.com" },
         "Action": "sts:AssumeRole",
         "Condition": { "StringEquals": { "aws:SourceAccount": "<ID-DA-CONTA>" } }
       }
     ]
   }
   ```

3. Clique em **Próximo**.
4. Em **Adicionar permissões**, pesquise o nome da **política** do usuário (coluna "Política" da tabela) e marque **somente ela**. Clique em **Próximo**.
5. Em **Nome da função**, digite o nome da **função** do usuário (coluna "Função" da tabela). Clique em **Criar função**.
6. Confira: abra a função > aba **Permissões**. Deve haver **1 política só**, a do próprio usuário. Volte ao passo 1 para o próximo usuário.

Resultado da Parte 4: 5 políticas e 5 funções que começam com `transfer-demo` (pesquise em **IAM** > **Políticas** e **IAM** > **Funções**).

## Parte 5. Chaves SSH

1. Abra o **PowerShell**, entre na pasta de segredos e rode o comando que gera as 5 chaves, uma por usuário:

   ```powershell
   cd C:\Users\<SEU-USUARIO>\transfer-segredos
   foreach ($u in 'financeiro','rh','fornecedor01','fornecedor02','auditor') {
     ssh-keygen -t rsa -b 4096 -f ".\${u}_rsa" -C "$u-demo"
   }
   ```

   O comando roda 5 vezes seguidas (financeiro, rh, fornecedor01, fornecedor02 e auditor). Em **cada uma** ele faz duas perguntas:

   | O que aparece na tela | O que você digita |
   |---|---|
   | `Enter passphrase (empty for no passphrase):` | Uma senha de proteção da chave privada (**mínimo 5 caracteres**) e **Enter**. |
   | `Enter same passphrase again:` | A **mesma** senha, e **Enter**. |

   **Atenção:**
   - Ao digitar a senha, **nada aparece na tela** (nem asteriscos). É normal. Digite e aperte Enter.
   - Para a demonstração, use a **mesma senha nas 5 chaves**. Assim você só precisa lembrar de uma. Anote em local seguro, pois ela será pedida de novo na Parte 5 (passo 2) e no WinSCP.
   - Se apertar só **Enter** nas duas perguntas, a chave fica **sem senha**. Funciona, mas qualquer pessoa que copiar o arquivo `_rsa` consegue entrar. Não faça isso fora de testes.
   - Se aparecer `... already exists. Overwrite (y/n)?`, a chave daquele usuário já existe. Digite `n` para manter a que existe, ou `y` para criar outra (a anterior deixa de valer).
   - No fim de cada chave aparece `Your identification has been saved in ...` e um desenho (*randomart*). Isso indica sucesso, e o comando segue para o próximo usuário.

   ![Saída do ssh-keygen: chave e fingerprint de cada usuário.](imagens/imagem%20(1).png)

   *Saída do ssh-keygen: chave e fingerprint de cada usuário.*

   Resultado: para cada usuário, um arquivo `<usuario>_rsa` (privada, fica com você) e `<usuario>_rsa.pub` (pública, vai para a AWS). Confira com:

   ```powershell
   Get-ChildItem C:\Users\<SEU-USUARIO>\transfer-segredos
   ```

   Devem aparecer 10 arquivos: `financeiro_rsa`, `financeiro_rsa.pub`, `rh_rsa`, `rh_rsa.pub`, e assim por diante.

   ![Os 10 arquivos de chave na pasta transfer-segredos.](imagens/imagem%20(5).png)

   *Os 10 arquivos de chave na pasta transfer-segredos.*

2. Converta cada chave privada para o formato do WinSCP (`.ppk`). O **Executar PuTTYgen** fica na **janela de login** do WinSCP (botão **Ferramentas**, no canto inferior esquerdo), e não no menu da janela principal com os painéis de arquivos. Se estiver na janela principal, abra o menu **Abas** e crie uma nova sessão para voltar à janela de login. Escolha uma das opções:

   **Opção A. Pelo PuTTYgen:** **Ferramentas** > **Executar PuTTYgen** > **Conversions** > **Import key** > escolha `financeiro_rsa` (se não aparecer, mude o filtro para **All Files**) > digite a senha da chave > **Save private key** > salve como `financeiro.ppk`. Repita para os outros 4.

   ![PuTTYgen importando a chave e pedindo a senha (passphrase).](imagens/imagem%20(9).png)

   *PuTTYgen importando a chave e pedindo a senha (passphrase).*

   **Opção B. Conversão automática (sem PuTTYgen):** na janela de login, **Avançado...** > **SSH** > **Autenticação** > **Arquivo de chave privada** > escolha `financeiro_rsa` (filtro **Todos os arquivos**). O WinSCP avisa que a chave não está no formato PuTTY e oferece converter. Clique em **OK**, digite a senha da chave e salve como `financeiro.ppk`. Repita para os outros 4.

   ![Resultado: os 5 arquivos .ppk ao lado das chaves originais.](imagens/imagem%20(14).png)

   *Resultado: os 5 arquivos .ppk ao lado das chaves originais.*

## Parte 6. Servidor

1. Abra **AWS Transfer Family** > **Servidores** > **Criar servidor**.
2. **Escolher protocolos**: só **SFTP**. **Próximo**.
3. **Escolher um provedor de identidade**: **Gerenciado pelo serviço**. **Próximo**.
4. **Escolher um endpoint**:
   - **Tipo de endpoint**: `Hospedado na VPC`
   - **Acesso**: `Voltado para a internet`
   - **VPC**: `transfer-demo-vpc`
   - Nas 2 zonas, escolha a sub-rede **pública** e um IP elástico em cada.
   - **Grupos de segurança**: tire o `default` e escolha `sg-transfer-sftp`.
   - **Próximo**.
5. **Escolher um domínio**: **Amazon S3**. **Próximo**.
6. Na tela **Configurar detalhes adicionais**:
   - **Fluxos de trabalho gerenciados** (os dois campos de fluxo de trabalho e a **Função de execução de fluxos de trabalho gerenciados**): **deixe tudo vazio**. Não usamos fluxo de trabalho. Se aparecer o erro `Forneça um workflowId não nulo`, é porque a **Função de execução de fluxos de trabalho gerenciados** está preenchida (por exemplo, com uma função escolhida por engano). Nesse caso, abra essa lista e clique em **"-"** (significa "nenhum"). Se a lista não tiver o "-", recarregue a página (F5) e refaça a criação do servidor sem mexer nesses três campos.
   - **Registro em log** > **Grupo de logs**: deixe **Criar um novo grupo de logs**.
   - **Função de registro em log**: **não precisa escolher nada**. O próprio console informa que ela só é necessária quando se usa fluxo de trabalho. O servidor grava os logs no grupo acima em formato JSON estruturado, sem função de logs.
   - **Chave de host do servidor** (mais abaixo): em **Armazenamento de chaves de host**, escolha **Serviço gerenciado** (gratuito, a AWS gera e guarda a chave). Deixe **Descrição** e **Chave privada** em branco. A opção **AWS Secrets Manager** também funciona, mas cria um segredo pago e só é útil para migrar uma chave de host de outro servidor.
7. Ainda nessa tela, role até **Tags** > **Adicionar nova tag** e informe **Chave** `Name` e **Valor** `transfer-demo-sftp-chave`. Clique em **Próximo**. Na última etapa (**Analisar e criar**), confira os dados e clique em **Criar servidor**.
8. Espere o **Status** ficar **Online**. Anote o **ID do servidor** (começa com `s-`). O endereço do servidor é `<ID-DO-SERVIDOR>.server.transfer.us-east-1.amazonaws.com`.

![Servidor com Status Online e 5 usuários.](imagens/imagem%20(16).png)

*Servidor com Status Online e 5 usuários.*

![Detalhes do servidor: SFTP, Serviço gerenciado, endpoint na VPC.](imagens/imagem%20(7).png)

*Detalhes do servidor: SFTP, Serviço gerenciado, endpoint na VPC.*

## Parte 7. Usuários

| Nome de usuário | Função IAM | Diretório inicial | Chave pública |
|---|---|---|---|
| `financeiro` | `transfer-demo-funcao-financeiro` | `/<NOME-DO-BUCKET>/financeiro` | `financeiro_rsa.pub` |
| `recursoshumanos` | `transfer-demo-funcao-rh` | `/<NOME-DO-BUCKET>/rh` | `rh_rsa.pub` |
| `fornecedor01` | `transfer-demo-funcao-fornecedor01` | `/<NOME-DO-BUCKET>/fornecedores/01` | `fornecedor01_rsa.pub` |
| `fornecedor02` | `transfer-demo-funcao-fornecedor02` | `/<NOME-DO-BUCKET>/fornecedores/02` | `fornecedor02_rsa.pub` |
| `auditor` | `transfer-demo-funcao-auditor` | `/<NOME-DO-BUCKET>/auditoria` | `auditor_rsa.pub` |

> O nome de usuário precisa ter **no mínimo 3 caracteres**. Por isso o usuário do RH se chama `recursoshumanos` (`rh` tem só 2 e dá erro `Member must have length greater than or equal to 3`). A pasta no bucket (`rh`), a função e a política continuam com `rh`, e a chave continua `rh_rsa.pub`.

Para cada linha:

1. Abra o servidor > **Adicionar usuário**.
2. **Nome de usuário**, **Função** e **Diretório inicial**: conforme a tabela. Marque **Restrito**.
3. **Chave pública SSH**: cole o conteúdo do arquivo `.pub` (veja com `Get-Content C:\Users\<SEU-USUARIO>\transfer-segredos\financeiro_rsa.pub`).

   ![Conteúdo dos arquivos .pub (cada linha começa com ssh-rsa).](imagens/imagem%20(8).png)

   *Conteúdo dos arquivos .pub (cada linha começa com ssh-rsa).*
4. Clique em **Adicionar**.

![Os 5 usuários cadastrados, cada um com a sua função e diretório restrito.](imagens/imagem%20(6).png)

*Os 5 usuários cadastrados, cada um com a sua função e diretório restrito.*

## Parte 8. Testar no WinSCP

1. Abra o WinSCP > **New Site**:
   - **File protocol**: `SFTP`
   - **Host name**: `<ID-DO-SERVIDOR>.server.transfer.us-east-1.amazonaws.com`
   - **Port number**: `22`
   - **User name**: `financeiro`
   - **Password**: vazio
2. **Advanced...** > **SSH** > **Authentication** > **Private key file**: escolha `financeiro.ppk`. **OK**.
3. **Login**. Na pergunta sobre o servidor desconhecido, clique em **Yes** e digite a senha da chave.

   ![Aviso do WinSCP sobre servidor desconhecido: clique em Aceitar.](imagens/imagem%20(12).png)

   *Aviso do WinSCP sobre servidor desconhecido: clique em Aceitar.*
4. Resultado: abre a pasta do usuário. Arraste um arquivo de `dados/` para enviar.

   ![WinSCP conectado como financeiro: painel da direita mostra a pasta do usuário.](imagens/imagem%20(11).png)

   *WinSCP conectado como financeiro: painel da direita mostra a pasta do usuário.*
5. Repita com os outros usuários, trocando **User name** e a chave:

   | User name no WinSCP | Private key file |
   |---|---|
   | `financeiro` | `financeiro.ppk` |
   | `recursoshumanos` | `rh.ppk` |
   | `fornecedor01` | `fornecedor01.ppk` |
   | `fornecedor02` | `fornecedor02.ppk` |
   | `auditor` | `auditor.ppk` |

   O roteiro completo de testes está no [TESTE.md](TESTE.md).

**Se der erro:** `Connection timed out` = seu IP mudou; atualize a regra do `sg-transfer-sftp`. `Server refused our key` = chave ou usuário errado.

## Parte 9. Excluir tudo

1. **AWS Transfer Family** > **Servidores** > marque o servidor > **Ações** > **Excluir** (digite `delete`).
2. **CloudWatch** > **Grupos de logs** > marque `/aws/transfer/<ID-DO-SERVIDOR>` > **Ações** > **Excluir**.
3. Apague os arquivos de `C:\Users\<SEU-USUARIO>\transfer-segredos` e os sites salvos no WinSCP.

**Recursos comuns** (faça só se não for usar outra implantação em seguida):

4. **EC2** > **IPs elásticos** > marque os 2 > **Ações** > **Liberar endereços IP elásticos**.
5. **VPC** > **Grupos de segurança** > `sg-transfer-sftp` > **Ações** > **Excluir grupos de segurança**. Se der erro, espere alguns minutos (o servidor ainda está liberando a rede).
6. **Amazon S3** > bucket `<NOME-DO-BUCKET>` > **Esvaziar**. Depois **Excluir**.
7. **IAM** > **Funções** > pesquise `transfer-demo` > marque todas > **Excluir**. Depois, em **IAM** > **Políticas**, filtre por **Gerenciada pelo cliente**, pesquise `transfer-demo`, marque as 5 políticas e use **Ações** > **Excluir**. Exclua as funções antes das políticas.
8. **VPC** > **Suas VPCs** > `transfer-demo-vpc` > **Ações** > **Excluir VPC**.

Resultado: nenhum servidor em **AWS Transfer Family** > **Servidores** e nenhum recurso `transfer-demo` sobrando.