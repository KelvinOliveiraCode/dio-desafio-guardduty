# Prompt de investigação de achados do GuardDuty

Entrega do Desafio Criativo do Bootcamp AWS Cibersegurança da DIO. O arquivo `prompt.md` é um roteiro para conduzir uma investigação de um achado do Amazon GuardDuty com um assistente de IA.

## O que o prompt faz

Ele descreve o achado, quem vai ler a análise e o que precisa ser decidido. Depois acrescenta o contexto do ambiente, a ordem da resposta e regras que proíbem invenção de dado. Isso força uma investigação organizada, com hipóteses separadas de evidência e contenção dividida entre reversível e irreversível.

## Arquivos

- `prompt.md` contém o prompt final preenchido com um caso de SSH brute force

## Como usar

Abra `prompt.md`, copie o conteúdo para a IA que você usa e substitua os dados do exemplo pelos dados do seu achado. O caso de exemplo usa `UnauthorizedAccess:EC2/SSHBruteForce` em uma instância de homologação.

## Limites

O prompt não contém comando de ataque e não assume dado que não foi fornecido. Se faltar informação, ele pede antes de responder.