# Automação de Relatório de Vendas com Python

Projeto desenvolvido em Python no ambiente Linux (Ubuntu) com o objetivo de automatizar o download de uma base de dados de vendas no Google Drive, calcular indicadores de desempenho e enviar um resumo formatado por e-mail via Gmail.

## Funcionalidades

1. **Abertura Automática do Sistema:** Inicia o Google Chrome no perfil de usuário e acessa a pasta do Google Drive.
2. **Download da Base de Dados:** Navega pela interface web e exporta a planilha de vendas (`.xlsx`).
3. **Análise de Dados:** Lê a planilha e calcula automaticamente o **Faturamento Total** e a **Quantidade de Produtos Vendidos**.
4. **Envio de Relatório por E-mail:** Abre o Gmail, preenche destinatário, assunto e corpo do e-mail com os valores formatados no padrão brasileiro (`R$ 2.917.311,00` / `2.917,311`) e realiza o envio.

## Tecnologias e Bibliotecas Utilizadas

- **Python 3.12** (Jupyter Notebook no VS Code)
- **PyAutoGUI:** Automação de interface gráfica (cliques, atalhos e digitação).
- **Pyperclip + xclip:** Manipulação da área de transferência no Linux para suporte a caracteres acentuados e quebras de linha.
- **Pandas:** Leitura e processamento da planilha Excel.

## Pré-requisitos no Linux (Ubuntu)

Para que a automação de copiar e colar funcione corretamente no Linux, é necessário ter o utilitário `xclip` instalado no sistema:

```bash
sudo apt update && sudo apt install -y xclip
```
