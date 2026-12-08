<div align="center">

  <!-- ANIMAÇÃO DE ONDAS NO FUNDO DO TÍTULO -->
  <img src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:49313D,45:E94B78,100:F7A8C4&text=Hello%20Cherry%20Pet&fontColor=FFF0F5&fontSize=52&fontAlignY=38&animation=fadeIn&desc=Sistema%20de%20Gerenciamento%20para%20Pet%20Shop%20%26%20Cl%C3%ADnica%20Veterin%C3%A1ria&descAlignY=60&descSize=15" width="100%" />

  <br />

  <!-- TÍTULO COM ANIMAÇÃO DE DIGITAÇÃO -->
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=3200&pause=1200&color=E94B78&center=true&vCenter=true&width=620&lines=Hello+Cherry+Pet;Cuidando+de+cada+detalhe" alt="Hello Cherry Pet Animated Title" />
  </a>

  <!-- TEXTO DIGITANDO SECUNDÁRIO -->
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=15&duration=2800&pause=1000&color=49313D&center=true&vCenter=true&width=700&lines=%E2%9C%A6+Cuidando+dos+detalhes%2C+organizando+cada+atendimento.;%E2%9C%A6+Gest%C3%A3o+de+tutores%2C+animais+e+relat%C3%B3rios+em+linguagem+C.;%F0%9F%8C%B7+Projeto+acad%C3%AAmico+de+L%C3%B3gica+de+Programa%C3%A7%C3%A3o+%E2%80%A2+UCB." alt="Typing SVG" />
  </a>

  <br /><br />

  <!-- BADGES NA PALETA ROSÉ & CEREJA -->
  <img src="https://img.shields.io/badge/Linguagem-C-F7A8C4?style=for-the-badge&logo=c&logoColor=49313D&labelColor=FFF0F5" />
  <img src="https://img.shields.io/badge/Compilador-GCC-E94B78?style=for-the-badge&logo=gnu&logoColor=FFFFFF&labelColor=49313D" />
  <img src="https://img.shields.io/badge/Projeto-Acad%C3%AAmico-F7A8C4?style=for-the-badge&labelColor=49313D" />
  <img src="https://img.shields.io/badge/UCB-Eng.%20de%20Software-FFF0F5?style=for-the-badge&labelColor=49313D" />

  <br /><br />

  <b>♡ Cuidando dos detalhes, organizando cada atendimento. ♡</b>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:FFF0F5,50:E94B78,100:FFF0F5" width="100%" />

## 🌷 Sobre o projeto

O **Hello Cherry Pet** é um sistema de gerenciamento desenvolvido em linguagem **C**, projetado para simular a rotina operacional de um pet shop integrado a uma clínica veterinária diretamente no terminal.

Desenvolvido como avaliação final da disciplina de **Lógica de Programação em C** na **Universidade Católica de Brasília (UCB)**, o sistema estrutura o cadastro relacional de tutores e pets, controla o acesso via autenticação, automatiza o cálculo de serviços e consolida relatórios financeiros da sessão.

> [!TIP]
> **Destaques da arquitetura:** Mesmo rodando inteiramente em linha de comando (CLI), o sistema utiliza structs interligadas por chaves únicas (`codigoTutor` e `codigoAnimal`), validação de limites em tempo de execução e tratamento diferenciado de idade para filhotes e adultos.

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:FFF0F5,50:F7A8C4,100:FFF0F5" width="100%" />

## 🍒 Objetivos do projeto

<div align="center">

| Índice | Objetivo | Implementação no Sistema |
| :---: | :--- | :--- |
| `01` | **Linguagem C** | Construção de uma aplicação modular e funcional em C puro. |
| `02` | **Lógica de programação** | Aplicação prática de estruturas de decisão, repetição e manipulação de memória. |
| `03` | **Tutores e animais** | Cadastro relacional com geração automática de códigos sequenciais. |
| `04` | **Serviços veterinários** | Simulação de atendimentos estéticos e clínicos com tabela de preços fixa. |
| `05` | **Cálculo automático** | Processamento imediato de valores unitários, quantidades e subtotais. |
| `06` | **Relatórios** | Consolidação financeira por animal e faturamento total da sessão. |

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:FFF0F5,50:E94B78,100:FFF0F5" width="100%" />

## 🐾 Funcionalidades

<div align="center">

| Módulo | Recursos e ações disponíveis |
| :--- | :--- |
| **◈ Autenticação** | Tela de login inicial com validação de credenciais em até **3 tentativas** antes do encerramento. |
| **🎀 Gerenciamento de tutores** | Cadastro com geração automática de códigos, consulta, listagem e alteração de nome e telefone. |
| **🐾 Gerenciamento de animais** | Cadastro vinculado a tutores existentes, registro de nome, espécie, porte (*Pequeno*, *Médio*, *Grande*), idade (em meses para filhotes ou em anos) e código automático. |
| **🫧 Catálogo de serviços** | Consulta rápida dos serviços disponíveis e visualização dos valores unitários. |
| **🩷 Registro de atendimentos** | Seleção de animais cadastrados, escolha dos serviços realizados e cálculo automático do total. |
| **✦ Relatórios** | Resumo dos atendimentos realizados na sessão, serviços agrupados por animal, subtotais e valor total arrecadado. |

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:FFF0F5,50:F7A8C4,100:FFF0F5" width="100%" />

## ✦ Fluxo de funcionamento

```mermaid
flowchart LR
    A[🔐 Login\nAté 3 tentativas] -->|Sucesso| B[🍰 Menu Principal]
    A -->|Falha| Z[❌ Encerramento]
    B --> C[🎀 Cadastrar Tutor]
    C --> D[🐾 Cadastrar Animal\nVínculo por ID]
    D --> E[🩷 Registrar Atendimento\nCálculo Automático]
    E --> F[✦ Gerar Relatório\nSubtotais & Total]
    
    style A fill:#49313D,stroke:#E94B78,color:#FFF0F5
    style B fill:#E94B78,stroke:#49313D,color:#FFFFFF
    style C fill:#FFF0F5,stroke:#E94B78,color:#49313D
    style D fill:#FFF0F5,stroke:#E94B78,color:#49313D
    style E fill:#FFF0F5,stroke:#E94B78,color:#49313D
    style F fill:#F7A8C4,stroke:#49313D,color:#49313D
    style Z fill:#49313D,stroke:#F7A8C4,color:#F7A8C4
