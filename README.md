# RESENHA ACADÊMICA: ARQUITETURA DE MICROSSERVIÇOS

**DISCENTE:** Pedro Marçal Ballesteros  
**CURSO:** Engenharia de Software  
**DATA:** 9 de março de 2026  

---

## 1. REFERÊNCIAS BIBLIOGRÁFICAS

* **FOWLER, Martin; LEWIS, James.** *Microservices: a definition of this new architectural term.* martinfowler.com, 2014. Disponível em: [https://martinfowler.com/articles/microservices.html](https://martinfowler.com/articles/microservices.html).
* **VALENTE, Marco Tulio.** *Engenharia de Software Moderna: Princípios e Práticas para Desenvolvimento de Software com Produtividade.* Cap. 7: Microsserviços. Edição do Autor, 2020. Disponível em: [https://engsoftmoderna.info/cap7.html](https://engsoftmoderna.info/cap7.html).

---

## 2. INTRODUÇÃO

A presente resenha analisa o impacto e as características da arquitetura de microsserviços sob duas perspectivas complementares: o artigo fundamental de **Martin Fowler e James Lewis**, que definiu o termo no mercado global, e a sistematização acadêmica proposta pelo **Prof. Marco Tulio Valente** no livro *Engenharia de Software Moderna*. 

O objetivo é compreender como a decomposição de sistemas monolíticos em serviços autônomos resolve problemas de escalabilidade organizacional e técnica, ao mesmo tempo que introduz novos desafios de complexidade distribuída.

---

## 3. ANÁLISE DAS OBRAS

### 3.1. A Definição de Fowler e Lewis: Princípios e Cultura
Fowler e Lewis descrevem os microsserviços não por uma métrica de tamanho (linhas de código), mas por um conjunto de características distintivas. O ponto central é a **Componentização via Serviços**, onde a unidade de reuso é um processo independente que se comunica via rede (geralmente HTTP/REST).

Um dos pilares mais fortes do artigo é a aplicação da **Lei de Conway**: os autores defendem que times devem ser organizados em torno de capacidades de negócio (ex: logística, faturamento) e não por camadas tecnológicas (UI, banco de dados). Isso promove a **Governança Descentralizada**, permitindo que cada time escolha a tecnologia (linguagem ou banco de dados) mais adequada para seu domínio específico, o que Fowler denomina **"Persistência Poliglota"**.

### 3.2. A Perspectiva de Valente: Implementação e Crítica
O professor Marco Tulio Valente traz uma abordagem pragmática, focada nos desafios de engenharia que surgem após a decisão arquitetural. Valente destaca que a principal vantagem dos microsserviços é a **Independência de Implantação** (*Deployment Independent*), permitindo que:
* Falhas em um serviço não derrubem o sistema inteiro (isolamento de falhas);
* O ciclo de entrega seja acelerado.

Contudo, Valente é rigoroso ao listar o custo dessa liberdade. Ele detalha a complexidade da comunicação em sistemas distribuídos, onde a latência de rede e as falhas parciais tornam o desenvolvimento mais difícil do que em sistemas monolíticos. O autor também enfatiza a necessidade de padrões como o **API Gateway** e a importância da **observabilidade** (logs centralizados e rastreamento distribuído).

---

## 4. SÍNTESE COMPARATIVA E CRÍTICA

Ambas as obras convergem no diagnóstico de que os microsserviços são uma resposta à rigidez dos monólitos em larga escala. No entanto, há um alerta comum: o **"Microservice Premium"**. 

> **Fowler** argumenta que a complexidade operacional só vale a pena se o sistema for grande o suficiente para justificar o custo. **Valente** corrobora, indicando que a adoção precoce ou desnecessária pode levar ao **"Monólito Distribuído"**, onde se tem as desvantagens dos sistemas distribuídos sem os benefícios da autonomia.

Um ponto crítico discutido é a **gestão de dados**. Enquanto Fowler foca na autonomia, Valente explora a dificuldade técnica de manter a **Consistência Eventual**. Sem transações ACID globais, o desenvolvedor precisa lidar com a possibilidade de dados temporariamente inconsistentes, o que exige uma mudança de paradigma mental e técnico, como o uso de mensageria e filas.

---

## 5. CONCLUSÃO

A arquitetura de microsserviços representa uma evolução na forma como construímos sistemas complexos, priorizando a agilidade e a escalabilidade de times. Enquanto Fowler fornece a base filosófica e os princípios de design, Valente oferece o rigor técnico necessário para evitar as armadilhas da implementação. 

Como estudante de Engenharia de Software, concluo que a escolha por microsserviços deve ser uma decisão de negócio fundamentada na **maturidade operacional da equipe (DevOps)** e na necessidade real de escala, e não uma preferência puramente estética ou tecnológica.

Como estudante de Engenharia de Software, concluo que a escolha por microsserviços deve ser uma decisão de negócio fundamentada na **maturidade operacional da equipe (DevOps)** e na necessidade real de escala, e não uma preferência puramente estética ou tecnológica.
