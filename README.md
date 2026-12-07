<p align="center">
  <img src="1795837667836.gif" alt="Modelagem Dimensional Star Schema e Power BI — Financial Sample" title="Modelagem Dimensional Star Schema e Power BI — Financial Sample" width="100%">
</p>

<h1 align="center">Financial Sample — Modelagem Dimensional com Power BI</h1>

<p align="center">
  <a href="https://www.microsoft.com/en-us/power-platform/products/power-bi">
    <img src="https://img.shields.io/badge/Power%20BI-Data%20Analytics-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
  </a>
  <img src="https://img.shields.io/badge/Data%20Modeling-Star%20Schema-0284c7?style=flat-square" alt="Modelagem Dimensional Star Schema">
  <a href="https://github.com/Rafael-TOZATO/projeto-financial-sample-powerbi/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="License MIT">
  </a>
</p>

## 📌 Sobre o Projeto

Este projeto foi desenvolvido a partir do desafio da DIO **“Integrando Dados com MySQL Azure e Transformando com Power BI”**, utilizando a base **Financial Sample**.

O objetivo foi transformar uma tabela única de origem em um modelo dimensional organizado no formato **Star Schema**, separando informações de dimensões e fatos e realizando as transformações necessárias para análise avançada de dados e Business Intelligence.

## 🎯 Objetivos

- Estruturar os dados em um modelo dimensional corporativo.
- Criar tabelas de dimensão e fato otimizadas.
- Organizar e transformar os dados utilizando o Power Query.
- Criar a dimensão calendário utilizando fórmulas DAX.
- Estruturar os relacionamentos eficientes do modelo.
- Reorganizar colunas e tipos de dados para facilitar a análise de negócios.
- Documentar todo o processo de construção e modelagem dimensional.

## 🗄️ Estrutura do Modelo

O projeto foi estruturado com as seguintes tabelas:

- **`Financials_origem`**: Tabela original utilizada como base para a construção do modelo. Mantida no projeto como *backup e referência*, permanecendo oculta no modelo final.
- **`D_Produtos`**: Dimensão responsável pelas informações consolidadas dos produtos (ID, nome, médias de unidades e valores de vendas, mediana e extremos).
- **`D_Produtos_Detalhes`**: Informações complementares relacionadas aos produtos (*Discount Band*, *Sale Price*, *Units Sold*, *Manufacturing Price*).
- **`D_Descontos`**: Dimensão dedicada às regras e informações de desconto associadas.
- **`D_Detalhes`**: Tabela destinada a informações complementares não contempladas nas demais dimensões, preservando a integridade da base original.
- **`D_Calendário`**: Dimensão de calendário criada via **DAX** utilizando a função `CALENDAR()`, estruturando o eixo temporal das análises.
- **`F_Vendas`**: Tabela fato central que concentra os principais registros quantitativos e métricas de vendas, unindo todas as chaves dimensionais.

## 🌟 Modelo Star Schema

O modelo foi organizado seguindo o conceito de **Star Schema** (Esquema Estrela), mantendo a tabela fato como o núcleo de transações cercada pelas tabelas dimensionais normalizadas.

> *Ilustração estrutural do modelo disponível no diretório `docs/modelo_estrela_power_bi.jpg`.*

## ⚙️ Processo de Construção e Pipeline

1. **Importação:** Carga inicial da base *Financial Sample*.
2. **Duplicação:** Criação de referências para a base original para extração das dimensões.
3. **Modelagem:** Separação estruturada entre tabelas de Dimensão e Fato.
4. **Transformação (Power Query):** Tratamento de tipos de dados, limpeza de colunas e padronização.
5. **DAX:** Implementação de colunas calculadas e da tabela dinâmica de calendário.
6. **Relacionamentos:** Estabelecimento de cardinalidade e direção de filtro no Power BI.
7. **Documentação:** Organização e versionamento do arquivo `.pbix` e dos artefatos visuais.

## 🛡️ Governança 4.0 — Segurança e Qualidade

Este repositório adota controles automatizados de Governança 4.0 para assegurar integridade dos artefatos e do código, rastreabilidade das alterações, gestão de dependências e prevenção de exposição de credenciais.

* **Automação de Qualidade e Segurança:** Análises automatizadas e portas de verificação (*status checks*) ativas em segundo plano.
* **Fluxo Sem Atrito:** Dispensa de aprovações manuais redundantes com *auto-merge* habilitado para agilizar entregas.
* **Integridade de Código:** Proteção de branch e bloqueio de *force pushes* para garantir a estabilidade da base principal.

<p align="center">
  <a href="https://rafael-tozato-hub.vercel.app/"><img src="https://img.shields.io/badge/Hub_Profissional-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Hub Profissional"></a>
  <a href="https://tozato-ai-core.vercel.app/"><img src="https://img.shields.io/badge/Tozato_AI_Core-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Tozato AI Core"></a>
  <a href="Curr%C3%ADculo_Executivo_Rafael_Ornelas_Tozato.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Executivo-PDF-BBF7D0?style=flat-square&logo=adobeacrobatreader&logoColor=14532D&labelColor=F0FDF4" alt="Currículo Executivo"></a>
  <a href="https://www.linkedin.com/in/rafaeltozato81"><img src="https://img.shields.io/badge/LinkedIn-Perfil-BAE6FD?style=flat-square&logo=linkedin&logoColor=0C4A6E&labelColor=F0F9FF" alt="LinkedIn"></a>
  <a href="https://github.com/Rafael-TOZATO"><img src="https://img.shields.io/badge/GitHub-Reposit%C3%B3rios-CBD5E1?style=flat-square&logo=github&logoColor=0F172A&labelColor=F8FAFC" alt="GitHub"></a>
  <br>
  <a href="https://www.agensi.io/creators/rafael-ornelas-tozato"><img src="https://img.shields.io/badge/Agensi.io-Creator-BFDBFE?style=flat-square&logoColor=1E3A8A&labelColor=EFF6FF" alt="Agensi.io"></a>
  <a href="https://medium.com/@ornelas.tozato"><img src="https://img.shields.io/badge/Medium-Artigos-E9D5FF?style=flat-square&logo=medium&logoColor=581C87&labelColor=FAF5FF" alt="Medium"></a>
  <a href="https://dev.to/rafaeltozato"><img src="https://img.shields.io/badge/DEV-Community-E2E8F0?style=flat-square&logo=devdotto&logoColor=1E293B&labelColor=F8FAFC" alt="DEV Community"></a>
  <a href="https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209"><img src="https://img.shields.io/badge/Microsoft_Learn-Transcript-E0F2FE?style=flat-square&logo=microsoft&logoColor=0369A1&labelColor=F0F9FF" alt="Microsoft Learn"></a>
  <a href="mailto:ornelas.tozato@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-FECDD3?style=flat-square&logo=gmail&logoColor=881337&labelColor=FFF1F2" alt="E-mail"></a>
</p>
