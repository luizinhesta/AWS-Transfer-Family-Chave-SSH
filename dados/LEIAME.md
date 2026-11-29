# SFTP com chave SSH no AWS Transfer Family

> **Projeto 01** | Arquivos de exemplo


Esta pasta contém os arquivos de exemplo usados nos testes do AWS Transfer Family. Cada arquivo está associado a um usuário e a uma finalidade no teste.

## Associação entre arquivos, usuários e finalidade

| Arquivo | Usuário | Finalidade no teste |
|---|---|---|
| `relatorio-financeiro.csv` | `financeiro` | Envio (upload) para o prefixo do usuário e posterior download para validar a leitura e a escrita |
| `funcionarios.csv` | `recursoshumanos` | Envio (upload) para o prefixo do usuário e posterior download para validar a leitura e a escrita |
| `pedido-fornecedor01.xml` | `fornecedor01` | Envio (upload) para o prefixo do usuário e posterior download |
| `pedido-fornecedor02.xml` | `fornecedor02` | Envio (upload) para o prefixo do usuário e posterior download |
| `documento-auditoria.txt` | `auditor` | Leitura e download. O usuário `auditor` tem acesso somente leitura, portanto o arquivo deve ser colocado no bucket por um usuário com permissão de escrita (por exemplo, pelo console do Amazon S3) e o `auditor` apenas o lê e baixa. Tentativas de envio pelo `auditor` devem ser negadas |

## Observações

- Os nomes de usuário correspondem aos usuários criados no servidor SFTP do AWS Transfer Family.
- Cada usuário deve acessar apenas o seu próprio prefixo no bucket. Tentativas de acessar o prefixo de outro usuário devem ser negadas.
- Os arquivos contêm somente dados fictícios, criados para fins de teste.
