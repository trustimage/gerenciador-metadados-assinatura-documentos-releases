# Gerenciador de Metadados de Assinatura de Documentos

Aplicativo **desktop para Windows** que insere automaticamente **metadados** em
arquivos **PDF** e realiza a **assinatura digital** dos documentos, a partir de uma
tabela de controle no banco de dados da sua organização.

Este repositório contém apenas os **instaladores prontos para uso** (`.msi`). O
código-fonte fica no repositório
[`gerenciador-metadados-assinatura-documentos`](https://github.com/trustimage/gerenciador-metadados-assinatura-documentos).

## Download

Baixe sempre a versão mais recente na página de **Releases**:

👉 **[Baixar a última versão](https://github.com/trustimage/gerenciador-metadados-assinatura-documentos-releases/releases/latest)**

Na seção **Assets** do release, baixe o arquivo `GerenciadorMetadadosPdf-<versão>.msi`.

## Requisitos

- **Windows 64-bit** (10 ou 11).
- **Permissão de administrador** para instalar.
- **Não é necessário instalar o .NET** — o instalador já embute tudo o que o
  aplicativo precisa (self-contained).

## Instalação

1. Baixe o arquivo `.msi` mais recente (ver acima).
2. Dê **duplo clique** no `.msi` e siga o assistente de instalação.
3. Confirme a elevação de administrador quando solicitado (instalação por máquina).
4. Ao final, abra o programa pelo atalho **Gerenciador de Metadados PDF** no
   **Menu Iniciar**.

> Ao instalar uma nova versão sobre uma existente, ela **substitui automaticamente** a
> anterior — não é preciso desinstalar antes.

## Primeiros passos

Na primeira execução, o aplicativo abre na tela de **Configuração**. Preencha:

1. **Banco de dados** — tipo (SQL Server ou PostgreSQL) e dados de conexão da base de
   controle. Use o botão **Testar conexão** para validar.
2. **Pastas de trabalho** — pasta de **entrada** (onde estão os PDFs), de
   **processados** e de **erros**.
3. **Licenças** — licença do DynamicPDF e do TiibSigner (assinatura), quando aplicável.
4. Clique em **Salvar**.

Depois, use o menu lateral para operar o dia a dia.

## Funcionalidades

- **Configuração** — cadastro do banco, das pastas de trabalho e das licenças. As
  configurações ficam salvas no seu computador; nada sensível é exposto.
- **Processamento** — lista os registros **pendentes**, grava os metadados no PDF
  correspondente e move o arquivo para a pasta de **processados**. O arquivo original
  nunca é alterado — é gerado um novo PDF com os metadados.
- **Reprocessamento** — devolve para o status **pendente** os registros que ficaram em
  **erro**, permitindo tentar o processamento novamente.
- **Logs** — visualização dos registros de atividade do aplicativo diretamente na tela,
  úteis para acompanhar o processamento e diagnosticar problemas.

## Suporte

Em caso de dúvida ou problema, entre em contato com a **Trust Image**.
