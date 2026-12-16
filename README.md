# Mentorship Program

Desafio final do 14º Bootcamp Shark in ServiceNow, da Aoop (grupo NTT DATA), entregue em 01/11/2026. Fui selecionado para o bootcamp e, depois da apresentação deste projeto, para o processo seletivo interno da Aoop.

Fiquei na faixa mais alta da avaliação dos instrutores (acima de 8), com dois pontos de acabamento a melhorar: o formulário da sessão organizado numa única seção e um erro de digitação no nome do menu. Em dezembro de 2026 refiz a aplicação do zero com Source Control, já com esses ajustes, um commit por exercício e o passo a passo de cada um.

![Formulário da sessão de mentoria visto pelo mentor, com o Process Flow no topo](docs/prints/extras-sessao-vista-pelo-mentor.jpg)

## O desafio

Gerenciar um programa de mentoria dentro do ServiceNow: o mentorado pede uma sessão, o mentor aprova ou rejeita e, depois do encontro, registra o feedback. Tudo numa aplicação escopada, com cada papel vendo e alterando só o que lhe cabe.

## Como funciona

1. O mentorado abre o pedido pelo Employee Center.
2. A sessão fica aguardando a aprovação do mentor.
3. Se o mentor aprova, a sessão passa para aceita e o campo de feedback aparece.
4. Com o feedback preenchido, a sessão é concluída e o contador de sessões do mentor sobe em um.
5. Se o mentor rejeita, a sessão é encerrada como rejeitada.

## O que a aplicação tem

- Aplicação escopada com papéis de mentor e mentorado, herdados pelos grupos do programa
- Tabela de mentores criada do zero, com numeração automática, disponibilidade e contador de sessões concluídas
- Tabela de sessões de mentoria estendendo a Task, com Process Flow mostrando a evolução da sessão
- Pedido no Employee Center: item visível só para os grupos do programa (User Criteria), Record Producer gravando direto na tabela de sessões e Reference Qualifier que mostra só mentores disponíveis
- Datas passadas barradas na tela (Client Scripts no formulário e no pedido) e na gravação (Business Rule)
- Fluxo no Flow Designer que pede a aprovação do mentor, espera o feedback, conclui a sessão e soma um no contador do mentor
- ACLs com "is (dynamic) Me": a mentorada só altera o que abriu e o mentor só altera o próprio cadastro. Uma ACL de campo e uma UI Policy com script impedem que a mentorada veja ou escreva o feedback

## Habilidades

Aplicação escopada (App Engine Studio) · Extensão da Task · Papéis por grupo · ACLs por papel e por campo · Employee Center e User Criteria · Record Producer · Reference Qualifier · Client Scripts e Catalog Client Scripts · Business Rules · UI Policies · Dictionary Override · Process Flow · Flow Designer com aprovação

## Etapas

| Etapa | O que foi feito |
|---|---|
| [Exercício 1](docs/EX01.md) | Tabelas Mentor e Mentorship Session, numeração automática, menus, related lists e filtros de referência |
| [Exercício 2](docs/EX02.md) | Segurança: ACLs por papel e por campo e visibilidade de menus e módulos |
| [Exercício 3](docs/EX03.md) | Automação: fluxo de aprovação, espera do feedback e contador do mentor no Flow Designer |
| [Exercício 4](docs/EX04.md) | Pedido pelo Employee Center: Record Producer, User Criteria e item de menu |
| [Atividades extras](docs/EXTRAS.md) | Datas passadas bloqueadas, UI Policies, Process Flow e item de menu por papel |

Clique no nome da etapa para ver o passo a passo com os prints.

## Versão para teste

A aplicação completa está neste repositório e pode ser importada num PDI pelo Source Control (App Engine Studio › Import app), com a URL do repositório e a branch `main`. Usuários, grupos e sessões de exemplo são dados e não vêm junto: para testar os papéis, crie os grupos "Mentorship Program - Mentores" e "Mentorship Program - Mentorados", com os papéis `mentor` e `mentee`, e ligue-os ao User Criteria "Mentorship Program Users".

## Decisões

- A sessão estende a Task para herdar número, estado, work notes e aprovações, sem recriar nada.
- O fluxo roda como usuário de sistema, porque muda o estado e o contador do mentor, o que a mentorada não pode fazer.
- O estado inicial vem de um Dictionary Override, porque o campo State é herdado da Task.
- O pedido é um Record Producer, e não um item de catálogo: grava a sessão direto na tabela, sem REQ/RITM, e a criação já dispara o fluxo.
- A data passada é barrada em dois níveis: o Client Script avisa na hora, e a Business Rule protege a gravação por qualquer outro caminho.

## Vídeo

Apresentação de 5 minutos entregue à Aoop: [post no LinkedIn](https://lnkd.in/p/e-xZNz8w)
