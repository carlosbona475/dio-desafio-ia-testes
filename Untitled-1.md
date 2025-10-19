
# Desafio DIO: Geração de Testes Unitários com LangChain (Estudo Teórico)

Este repositório é a minha entrega para o desafio "Gerando Testes Unitários com LangChain e Azure ChatGPT" da DIO.

## ⚠️ Sobre a Execução deste Projeto

Este projeto é uma **implementação teórica e um estudo documentado**, conforme a opção flexível da descrição do desafio.

As chaves de API para o `Azure OpenAI` não foram fornecidas no material de apoio do curso. Por esse motivo, o script `agente_teorico.py` **não pode ser executado**, pois falhará ao tentar se autenticar.

Todo o código, no entanto, foi escrito de forma funcional e está pronto para ser executado assim que as chaves forem preenchidas em um arquivo `.env`.

## 🎯 Objetivo do Projeto (Teoria)

O objetivo deste projeto é demonstrar o entendimento de como construir um Agente de IA capaz de ler um arquivo de código Python (`funcoes_exemplo.py`) e gerar automaticamente os testes unitários (`testes_exemplo.py`) usando LangChain para orquestrar a IA da Azure.

## 📖 Conceitos Aprendidos

Para entender como este agente funcionaria, documentei meu aprendizado sobre as tecnologias centrais no arquivo abaixo:

* **[Clique aqui para ler sobre os Conceitos (LangChain, Agentes, Azure OpenAI)](./conceitos.md)**

## 📂 Estrutura do Código

O projeto está dividido nos seguintes arquivos, que demonstram o fluxo de trabalho completo:

### 1. `funcoes_exemplo.py`
Contém as duas funções Python simples (soma e divisão) que serviriam de "entrada" para a nossa IA.

### 2. `agente_teorico.py`
Este é o "cérebro" do projeto. É o script que (se tivesse as chaves):
1.  Carregaria as chaves do `.env`.
2.  Leria o arquivo `funcoes_exemplo.py`.
3.  Construiria um "Prompt" detalhado para a IA.
4.  Usaria o `LangChain` para enviar o prompt ao `Azure OpenAI`.
5.  Receberia o código de teste gerado pela IA.
6.  Salvaria esse código no arquivo `testes_exemplo.py`.

### 3. `testes_exemplo.py`
Este arquivo é um **exemplo manual** do que a IA no `agente_teorico.py` deveria gerar. Ele contém os testes `pytest` para os casos de sucesso e falha das nossas funções.

## ⚙️ Como Rodar (Se as Chaves Estivessem Disponíveis)

Se as chaves de API estivessem disponíveis, o processo seria:

**1. Clone o repositório e entre na pasta:**
```bash
# TROQUE AQUI pelo seu link real do GitHub
git clone [https://github.com/carlosbona475/dio-desafio-ia-testes.git](https://github.com/carlosbona475/dio-desafio-ia-testes.git)
cd dio-desafio-ia-testes