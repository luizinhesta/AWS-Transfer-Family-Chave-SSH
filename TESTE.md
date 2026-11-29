# SFTP com chave SSH no AWS Transfer Family

> **Projeto 01** | Testes


Faça depois de concluir o [IMPLANTACAO.md](IMPLANTACAO.md) até a Parte 8. Anote o resultado de cada teste (OK ou falhou).

Os arquivos de exemplo estão em [dados/](dados/).

## Teste 1. Login com chave SSH

1. No WinSCP, conecte com o site `financeiro` (usuário `financeiro`, chave `financeiro.ppk`).
2. **Esperado:** a conexão abre e mostra a pasta do usuário.

## Teste 2. Enviar arquivo

1. Conectado como `financeiro`, arraste `dados/relatorio-financeiro.csv` para o painel da direita.
2. **Esperado:** o arquivo aparece na lista. No **Amazon S3**, ele aparece em `<NOME-DO-BUCKET>/financeiro/`.

   ![Arquivo relatorio-financeiro.csv na pasta financeiro do bucket.](imagens/imagem%20(19).png)

   *Arquivo relatorio-financeiro.csv na pasta financeiro do bucket.*

## Teste 3. Baixar arquivo

1. Apague a cópia local do arquivo e arraste-o do painel da direita para a esquerda.
2. **Esperado:** o arquivo é baixado e abre normalmente.

## Teste 4. Chave errada

1. Edite o site `financeiro` e, em **Private key file**, escolha a chave de outro usuário (por exemplo `rh.ppk`).
2. **Esperado:** login recusado (`Server refused our key`). Volte a chave certa depois.

## Teste 5. Pasta de outro usuário

1. Conectado como `financeiro`, tente abrir `/rh` ou digite o caminho `/<NOME-DO-BUCKET>/rh`.
2. **Esperado:** acesso negado. O usuário só vê a própria pasta.

## Teste 6. Usuário só de leitura (auditor)

1. Conecte como `auditor`.
2. Baixe `documento-auditoria.txt`. **Esperado:** funciona.
3. Tente enviar qualquer arquivo. **Esperado:** `Permission denied`.

## Teste 7. Usuário só de envio (fornecedor01)

1. Conecte como `fornecedor01`.
2. Envie `dados/pedido-fornecedor01.xml`. **Esperado:** funciona.

   ![Arquivo pedido-fornecedor01.xml na pasta fornecedores/01 do bucket.](imagens/imagem%20(21).png)

   *Arquivo pedido-fornecedor01.xml na pasta fornecedores/01 do bucket.*

   ![Mesmo teste com fornecedor02: pedido-fornecedor02.xml em fornecedores/02.](imagens/imagem%20(24).png)

   *Mesmo teste com fornecedor02: pedido-fornecedor02.xml em fornecedores/02.*
3. Tente baixar o mesmo arquivo. **Esperado:** `Permission denied`.

## Teste 8. Logs no CloudWatch

1. Abra **CloudWatch** > **Grupos de logs** > `/aws/transfer/<ID-DO-SERVIDOR>`.
2. **Esperado:** registros dos logins (com sucesso e com falha) e dos envios feitos nos testes acima.

## Fim dos testes

Siga a Parte 9 do [IMPLANTACAO.md](IMPLANTACAO.md) para excluir tudo e parar a cobrança.
