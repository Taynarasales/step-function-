# step-function-


# Explorando Workflows Automatizados com AWS Step Functions

## Sobre o projeto

Este repositório foi criado para o desafio da DIO com o objetivo de colocar em prática os conceitos de AWS Step Functions.

Durante o laboratório conheci o Workflow Studio e aprendi como criar uma máquina de estados para automatizar um fluxo de execução utilizando diferentes tipos de estados, como decisão, espera, execução paralela e finalização.


## Objetivo

O objetivo deste laboratório foi entender como o AWS Step Functions permite organizar processos de forma visual, facilitando a criação de workflows sem a necessidade de desenvolver toda a lógica diretamente no código.



## Workflow desenvolvido

O fluxo criado possui as seguintes etapas:



<img width="1483" height="700" alt="image" src="https://github.com/user-attachments/assets/a4ecd633-5085-493b-af92-ce70dc010707" />






- **Start:** início da execução.
- **Set Variables and State Output:** prepara as informações que serão utilizadas durante o fluxo.
- **Choice:** verifica uma condição para decidir qual caminho seguir.
- **Wait:** realiza uma pequena pausa antes de continuar a execução.
- **Parallel:** executa duas tarefas ao mesmo tempo.
- **Set Checkpoint:** reúne os resultados das tarefas executadas.
- **Succeed:** encerra a execução com sucesso.
- **Fail:** finaliza a execução caso a condição definida não seja atendida.




## O que aprendi

Durante a realização deste laboratório consegui entender melhor como funciona a orquestração de processos utilizando o AWS Step Functions.

Também aprendi que uma State Machine pode controlar todo o fluxo de execução de uma aplicação através de diferentes tipos de estados, tornando o processo mais organizado e fácil de acompanhar.

Outro ponto interessante foi conhecer o estado **Parallel**, que permite executar tarefas simultaneamente, e o estado **Choice**, utilizado para criar decisões dentro do workflow.



## Tecnologias utilizadas

- AWS Step Functions
- AWS Management Console
- Git
- GitHub
- Markdown



## Evidências


Exemplos:

- Workflow criado
- Execução da máquina de estados
- Histórico da execução



## Considerações finais

Esse laboratório foi importante para entender como o AWS Step Functions pode ser utilizado para automatizar processos e integrar diferentes etapas de uma aplicação.

Além da parte prática, também foi uma oportunidade para praticar a documentação técnica utilizando GitHub e Markdown.

---

## Referências

- https://docs.aws.amazon.com/step-functions/
- https://aws.amazon.com/step-functions/























