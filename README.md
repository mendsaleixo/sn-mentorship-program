# Mentorship Program

Desafio final do 14º Bootcamp Shark in ServiceNow, da Aoop (grupo NTT DATA), entregue em 01/11/2026.

## O desafio

Gerenciar um programa de mentoria dentro do ServiceNow: o mentorado pede uma sessão, o mentor aprova ou rejeita e, depois do encontro, registra o feedback. Tudo numa aplicação escopada, com cada papel vendo e alterando só o que lhe cabe.

## Como funciona

1. O mentorado abre o pedido pelo Employee Center.
2. A sessão fica aguardando a aprovação do mentor.
3. Se o mentor aprova, a sessão passa para aceita e o campo de feedback aparece.
4. Com o feedback preenchido, a sessão é concluída e o contador de sessões do mentor sobe em um.
5. Se o mentor rejeita, a sessão é encerrada como rejeitada.

## O que a aplicação tem

- **Papéis por grupo:** mentor e mentorado são atribuídos aos grupos do programa, e os usuários herdam o papel pelo grupo.
- **Tabela de mentores**, criada do zero: numeração automática, disponibilidade e contador de sessões concluídas.
- **Tabela de sessões de mentoria**, estendendo a Task: herda número, estado, work notes e aprovações sem precisar recriar nada.
- **Pedido no Employee Center:** item visível só para quem está nos grupos do programa (User Criteria), Record Producer gravando direto na tabela de sessões, Reference Qualifier que mostra só mentores disponíveis e Client Script que impede datas passadas.
- **Fluxo no Flow Designer**, rodando como usuário de sistema: muda os estados, pede a aprovação e atualiza o contador do mentor, coisas que a mentorada não pode fazer.
- **Estado inicial** definido por Dictionary Override, porque o campo vem da Task, e Process Flow Formatter mostrando a evolução da sessão.
- **Segurança:** ACLs com "is (dynamic) Me" (a mentorada só altera o que abriu e o mentor só altera o próprio cadastro), UI Policies impedindo que a mentorada avance etapas e ACLs nos campos herdados da Task.

## Versão entregue

[`desafio_aoop_final.xml`](update-sets/desafio_aoop_final.xml): update set entregue à Aoop, com o nome original. Para importar num PDI, siga a [documentação oficial](https://www.servicenow.com/docs/r/application-development/system-update-sets/t_SaveAnUpdateSetAsAnXMLFile.html).

## Vídeo

Apresentação de 5 minutos entregue à Aoop: [post no LinkedIn](https://lnkd.in/p/e-xZNz8w)

