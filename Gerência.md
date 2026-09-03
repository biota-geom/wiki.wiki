| [Home](home) | [Escopo](escopo) | [Processo](processo) | [Design/Mockups](Mockups) | [Configuração](configuração) | [Arquitetura](arquitetura) | [Banco de dados](bd) | [Frontend](frontend) | [**Backend**](backend) | [Gerência](gerência) |
| :----------: | :-------------------------------: | :------------------: | :--------------: | :--------------------------: | :--------------------: | :---------------: | :---------------: | :--------------------: | :--------------------: |


## Sumário

* [Cronograma](#cronograma)
* [Plano de comunicação](#plano-de-comunica%C3%A7%C3%A3o)
* [Plano de riscos](#plano-de-riscos)
* [Responsabilidades](#responsabilidades)

## Cronograma

### 📃 Sprint 0 | 04/08 a 01/09
- 11/08 - Apresentação do projeto pelos stakeholders  
- 13/08 a 25/08 - Planejamento de *user stories* e *mockups*  
- 27/08 - Apresentação das *user stories* e *mockups* para os stakeholders e *planning* da Sprint 1  
- 01/09 - Retrospectiva da Sprint 0  


### 📃 Sprint 1 | 03/09 a 17/09
- 03/09 - Início da Sprint 1  
- 03/09 a 08/09 - Desenvolvimento da *Sprint 1* 
- 15/09 - Apresentação da Sprint 1 para *stakeholders* e *planning* da Sprint 2
- 17/09 - Retrospectiva da Sprint 1


### 📃 Sprint 2 | 22/09 a 06/10
- 22/09 - Início da Sprint 2  
- 22/09 a 29/09 - Desenvolvimento da *Sprint 2* 
- 01/10 - Apresentação da Sprint 2 para *stakeholders* e *planning* da Sprint 3
- 06/10 - Retrospectiva da Sprint 2


### 📃 Sprint 3 | 08/10 a 03/11
- 08/10 - Início da Sprint 3  
- 08/10 a 22/10 - Desenvolvimento da *Sprint 3*
- 29/10 - Apresentação da Sprint 3 para *stakeholders* e *planning* da Sprint 4
- 03/11 - Retrospectiva da Sprint 3


### 📃 Sprint 4 | 05/11 a 19/11
- 05/11 - Início da Sprint 4  
- 05/11 a 17/11 - Desenvolvimento da *Sprint 4*
- 19/11 - Entrega FINAL do Projeto e Retrospectiva do Projeto

### 📋 Encerramento | 24/11 a 26/11
- 24/11 - Retrospectiva GERAL AGES
- 26/11 - Apresentação dos Projetos AGES para todos os times

### Download

[Cronograma completo em PDF](https://sarc.pucrs.br/Default/Export.aspx?id=0da2d22c-d631-4d43-b9f4-e5a4641e5755&ano=2026&sem=2)

## Plano de Comunicação

| **Evento** | **Descrição** | **Responsável** | **Envolvidos** | **Frequência** | **Duração** |
|------------|---------------|-----------------|----------------|----------------|-------------|
| Daily | Encontro onde cada membro atualiza o time sobre o que fez desde a última Daily, se está com algum impedimento e o que fará a seguir. | AGES IV | AGES I, II, III e IV | Segundas e Quartas às 17:30 e Sábado às 14:00 | 15 minutos |
| Sprint Review | Apresentação das entregas realizadas e discussão acerca do escopo da próxima sprint. | AGES IV | AGES I, II, III, IV e Cliente | 1 vez no fim de cada Sprint | 1 hora |
| Sprint Planning | Encontro onde o time revisa o feedback do cliente e o backlog da sprint que se passou de forma a planejar o escopo da próxima sprint | AGES IV | AGES I, II, III e IV | 1 vez no começo de cada Sprint | 30 minutos |
| Sprint Retrospective | Momento dedicado à discussão entre a equipe acerca do que está sendo efetivo para o desenvolvimento da sprint e identificar problemas e melhorias a serem feitas. | AGES IV | AGES I, II, III e IV | 1 vez no fim de cada Sprint | 1 hora |
| Apresentação Final | Apresentação final da AGES, na qual o time deve apresentar o projeto realizado para todos outros membros da AGES. | AGES IV | AGES I, II, III e IV | 1 vez no fim do projeto | 10 minutos |

## Plano de Riscos

| **Categoria** | **Risco** | **Descrição** | **Probabilidade** | **Impacto** | **Nível** | **Estratégia** | **Plano de Ação / Contingência** |
|:--------------:|:----------|:---------------|:------------------:|:------------:|:-----------:|:---------------:|----------------------------------|
| **Técnico** | Falhas em integrações | APIs externas instáveis ou mal documentadas. | Alta | Média | Alto | Mitigar | Definir contratos de API e mockar dados localmente para testes. Criar camada de fallback no backend. |
| **Cronograma** | Atrasos nas entregas | Estimativas imprecisas e dependências entre times. | Alta | Alta | Alto | Controlar | Dividir tarefas grandes em entregas menores; manter acompanhamento semanal e replanejar se necessário. |
| **Escopo** | Mudanças de requisitos | Alterações de funcionalidades pelo cliente. | Alta | Média | Alto | Controlar | Validar novas demandas em conjunto com o stakeholder e incluir apenas em sprints futuras. |
| **Infraestrutura** | Falhas de servidor ou banco de dados | Instabilidade de hospedagem ou perda de dados. | Média | Alta | Alto | Mitigar | Realizar backups automáticos e aplicar logs de erro. |
| **Segurança** | Vazamento de dados | Falhas em criptografia. | Baixa | Alta | Alto | Eliminar | Aplicar criptografia para dados sensíveis, tokens JWT, e limitar permissões por perfil. |
| **Qualidade** | Testes insuficientes | Entregas com pouca cobertura de testes unitários e integrados. | Média | Média | Médio | Melhorar | Adotar pipelines de CI com execução automática de testes e obrigatoriedade de cobertura mínima. |
| **Comunicação** | Falta de alinhamento | Dificuldade de comunicação entre equipe e stakeholders. | Média | Média | Médio | Mitigar | Manter reuniões curtas semanais, atualizar tarefas no Clickup e registrar decisões no Wiki. |

## Responsabilidades

| **Função** | **Responsabilidade** |
|:------------|:----------------------|
| **AGES IV (Líder do Projeto)** | Coordenar o gerenciamento de riscos, garantir o cumprimento das estratégias de mitigação, revisar o plano periodicamente e manter a comunicação entre equipe e stakeholder. |
| **AGES III (Arquiteto de Software)** | Avaliar riscos técnicos relacionados à arquitetura do sistema, propor soluções estruturais para aumentar a estabilidade e segurança da aplicação e apoiar decisões de design técnico. |
| **AGES II (Responsável pelo Banco de Dados)** | Monitorar e mitigar riscos que afetem a integridade, desempenho e disponibilidade dos dados. |
| **AGES I (Desenvolvedores)** | Identificar e comunicar riscos encontrados durante o desenvolvimento, aplicar boas práticas de codificação e colaborar na execução das ações de contingência. |
| **Stakeholder (Cliente Hopeful)** | Acompanhar o andamento das sprints, validar entregas, comunicar mudanças de prioridade e apoiar a equipe na mitigação de riscos que envolvam decisões externas. |
