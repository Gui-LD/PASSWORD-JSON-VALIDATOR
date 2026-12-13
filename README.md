# Senhas e JSON

Ferramenta web de arquivo único (`index.html`) que reúne duas utilidades no navegador — um **gerador de senhas aleatórias** com medidor de força e um **formatador/validador de JSON** com diagnóstico de sintaxe por linha e coluna — sem dependências externas nem envio de dados para servidores.

## Funcionalidades

* **100% local no navegador:** todo o processamento ocorre no cliente, com suporte a tema claro/escuro automático (via `prefers-color-scheme`) e navegação entre abas via clique, setas do teclado ou hash na URL (`#senhas` e `#json`).

* **Gerador de senhas:**
* Comprimento configurável de **4 a 128 caracteres** (padrão de **20**), sincronizado entre controle deslizante e campo numérico.

* Seleção de conjuntos de caracteres: minúsculas (`a-z`), maiúsculas (`A-Z`), números (`0-9`) e símbolos (`!@#$%&*()-_=+[]{};:,.?/<>~^`), além da opção de evitar caracteres ambíguos (`Il1O0o|` e aspas/crase).

* Geração criptográfica baseada em `crypto.getRandomValues` com amostragem por rejeição para evitar viés de módulo.

* Medidor de força em 5 níveis com estimativa aproximada de entropia em bits, contagem de caracteres, detecção de repetições e verificação contra uma lista de senhas comuns; também funciona ao digitar ou colar uma senha no campo.

* Cópia rápida para a área de transferência (com fallback via `execCommand('copy')` quando `navigator.clipboard` não está disponível).

* **Formatador e validador de JSON:**
* Validação contínua enquanto digita ou cola, exibindo tipo de estrutura (objeto, lista ou valor simples), tamanho em bytes/KB e quantidade de linhas quando válido.

* Formatação (`2 espaços`, `4 espaços` ou `Tab`) com opção de formatar automaticamente ao colar, além de minificação com exibição da economia de tamanho.

* Em caso de erro de sintaxe, destaca a linha e o caractere problemático no editor, mostra linha, coluna e posição, exibe um trecho com marcador `^` e oferece o botão **Ir para o erro**.

* Botões para inserir exemplos pronto (válido e com erro), copiar o conteúdo e limpar o editor.

## Como usar

1. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (ou sirva-o por um servidor HTTP estático simples, se preferir).

2. Alternar entre **Gerador de senhas** e **Formatador de JSON** pelas abas no topo.

3. Na aba de senhas, ajuste o tamanho e as opções desejadas; uma nova senha é gerada automaticamente, e você pode clicar em **Gerar outra**, **Copiar** ou digitar/colar uma senha para avaliar.

4. Na aba de JSON, cole ou escreva o conteúdo no editor, escolha a indentação e use **Formatar**, **Minificar**, **Copiar** ou **Limpar**.

## Estrutura do projeto

O projeto consiste em um único arquivo HTML auto-contido:

* `index.html`: marcação, estilos CSS (variáveis de tema, layout responsivo e acessibilidade/foco) e dois blocos `<script>` — `#core` com funções puras (`checkJSON`, `lineCol`, `buildPool`, `genPassword`, `strength`) e o script de interface para abas, cópia e sincronização dos controles.
