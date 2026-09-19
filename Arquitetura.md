| [Home](home) | [Escopo](escopo) | [Processo](processo) | [Design/Mockups](Mockups) | [Configuração](configuração) | [**Arquitetura**](arquitetura) | [Banco de dados](bd) | [Frontend](frontend) | [Backend](backend) | [Gerência](gerência) |
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :---------------: | :---------------: | :--------------------: | :--------------------: |


Diagrama de deploy
---

<p align="center">
  <img src="https://github.com/user-attachments/assets/6dd32df6-9b05-490f-9281-bbb849e71df5" width="900" /><br/>
  <em>Diagrama de deploy</em>
</p>

Visão Macro
---

O biota-geom é dividido em dois serviços independentes — frontend-biota-geom e backend-biota-geom — que se comunicam via REST utilizando Bearer token (JWT). O backend segue os princípios de Clean Architecture, separando presentation, application, domain e infra, e persiste os dados em PostgreSQL + PostGIS.

Diagrama de Arquitetura
---
<p align="center">
  <img src="https://github.com/user-attachments/assets/3705a6a5-f1ea-4635-861c-6a5d7a29ff94" width="900" /><br/>
  <em>Visão geral da arquitetura — frontend, backend e banco de dados</em>
</p>


Diagrama de Sequência — Login e Requisição Autenticada
---
<p align="center">
  <img src="https://github.com/user-attachments/assets/011b9fee-f9a0-4066-ad17-079f8a246df1" width="900" /><br/>
  <em>Fluxo de login, refresh de token e requisição autenticada</em>
</p>

