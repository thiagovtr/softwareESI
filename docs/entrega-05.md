
# Entrega 05 — Entrega Final e Pitch

Disciplina: Empreendedorismo em Sistemas de Informação

Semestre: 2026/2

Data de verificação técnica: 27/11/2026

Data de conclusão: 01/12/2026

Empreendimento: Agenda Inteligente

## 1. Identificação do projeto

| Integrante |
|---|
| Bruno Santos Vilas Boas |
| Carolina Costa Ude |
| Christian Silva Mesquita |
| Matheus Levi Tavares |
| Thiago Vinícius Tristão Rojas |

**Repositório:** https://github.com/thiagovtr/softwareESI

## 2. Objetivo

Consolidar as atividades desenvolvidas ao longo do semestre, desde a descoberta e validação do problema até o desenvolvimento do MVP funcional, a análise de viabilidade e a formalização empresarial simulada.

A entrega final reúne os resultados das etapas anteriores, a documentação técnica do software, o relatório final e a apresentação do empreendimento em formato de pitch, incluindo a demonstração do funcionamento do MVP.

## 3. Ambiente técnico verificado

| Componente | Configuração verificada | Resultado |
|---|---|---|
| Banco de dados | PostgreSQL 18 por Docker Compose | Executado com sucesso. |
| Backend | Java 27 e Spring Boot 4.1.2 | Compilado e executado com sucesso. |
| Frontend | React e Vite | Executado com sucesso. |
| Integração | Frontend, API e PostgreSQL | Funcionamento do MVP verificado manualmente. |

O fluxo integrado verificado compreendeu a utilização do MVP com os componentes locais em execução.

As instruções técnicas de inicialização, os requisitos e os endereços locais encontram-se no [README técnico](../agenda-inteligente/README.md).

## 4. Verificações realizadas

| Verificação | Comando ou procedimento | Resultado |
|---|---|---|
| Teste automatizado do backend | `./mvnw test` | 1 teste executado, sem falhas ou erros. |
| Lint do frontend | `npm run lint` | Executado sem erros. |
| Build de produção do frontend | `npm run build` | Concluído com sucesso. |
| Funcionamento integrado | Verificação manual com PostgreSQL, backend e frontend em execução | Confirmado. |

O resultado do teste automatizado do backend deve ser interpretado de acordo com o conjunto atual de testes: a execução de um teste sem falhas ou erros não caracteriza cobertura completa de testes automatizados.

## 5. Ajustes de configuração realizados

Foram realizados os seguintes ajustes de configuração no frontend durante a preparação técnica:

- Correção da configuração do ESLint para reconhecer componentes utilizados no JSX.
- Correção do comando de build do Vite.

Após esses ajustes, o ESLint foi executado sem erros e o build de produção foi concluído com sucesso.

## 6. Consolidação das entregas anteriores

A entrega final reúne os resultados e aprendizados obtidos nas etapas anteriores do trabalho:

- [Entrega 01 — Descoberta do Problema e da Oportunidade](entrega-01.md).
- [Entrega 02 — Validação do Problema, Clientes e Mercado](entrega-02.md).
- [Entrega 03 — Proposta de Valor, Modelo de Negócio e Definição do MVP](entrega-03.md).
- [Entrega 04 — MVP Funcional e Validação da Solução](entrega-04.md).

As evidências das entrevistas, dos questionários e das telas do software permanecem disponíveis no [diretório de evidências](evidencias/).

## 7. Materiais da entrega final

| Material | Situação |
|---|---|
| Relatório final em PDF | Concluído |
| Slides da apresentação final | Concluídos |
| Apresentação em vídeo | Concluída |
| Demonstração do MVP | Concluída e incorporada ao vídeo final |
| Código-fonte do MVP | Disponível no repositório |
| Instruções de execução | Disponíveis no repositório |
| Documentação e evidências de validação | Disponíveis no repositório |

### 7.1. Apresentação final em vídeo

A apresentação final reúne a exposição do empreendimento pelos integrantes do grupo e a demonstração prática do funcionamento do MVP.

Vídeo no YouTube [aqui](https://youtu.be/KQ8UcffgRqA)

### 7.2. Demonstração do MVP

A demonstração apresenta o funcionamento integrado da aplicação, contemplando a configuração dos serviços e da disponibilidade pelo profissional, a realização de um agendamento pelo cliente e a consulta da reserva na área profissional.

## 8. Estado final do projeto

O trabalho acadêmico foi concluído em 1º de dezembro de 2026, com a elaboração do relatório final, dos slides, da apresentação em vídeo e do MVP funcional.

O software está preparado para execução local, com banco de dados, backend e frontend verificados em funcionamento integrado.

A solução permanece caracterizada como um MVP acadêmico, sem implantação comercial, podendo ser aprimorada futuramente a partir de novas validações com usuários, melhorias técnicas e avaliações de viabilidade comercial.
