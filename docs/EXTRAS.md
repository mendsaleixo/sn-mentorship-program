# Atividades extras: experiência e segurança

## O que era esperado

Quatro refinamentos em cima dos exercícios:

1. Bloquear datas de sessão anteriores a hoje no servidor (Business Rule) e avisar na hora, no formulário e no pedido do portal (Client Script).
2. Duas UI Policies: uma que torna obrigatórios o resumo, o mentor e a data; outra que mostra o feedback só nas sessões aceitas ou concluídas e, com script, só para mentores.
3. Process Flow no topo do formulário da sessão, mostrando em que etapa ela está.
4. Condição por papel no item de menu do Employee Center, para o link aparecer só para quem é do programa.

---

## Como foi feito

1. **Business Rule "Block past session dates"** (before, insert e update), que só roda quando a data muda (`current.session_date.changes()`). Ela compara só o dia, sem a hora, e cancela a gravação com uma mensagem de erro:

```javascript
var sessionDay = new GlideDateTime(current.getValue('session_date')).getLocalDate().getValue();
var today = new GlideDateTime().getLocalDate().getValue();
if (sessionDay < today) {
    gs.addErrorMessage('The session date cannot be earlier than today.');
    current.setAbortAction(true);
}
```

   Como a regra depende de a data mudar, o fluxo continua podendo atualizar o estado de sessões antigas.

2. **Validação na tela**, com o mesmo script `onChange` em dois lugares:
   - Client Script na tabela da sessão, com UI Type *All*, para o formulário (Core UI);
   - Catalog Client Script na variável `session_date` do Record Producer, para o pedido no portal. Um Client Script de tabela não roda dentro do Record Producer; por isso são dois.

   Se a data escolhida é anterior a hoje, o script limpa o campo com `g_form.clearValue()` e mostra a mensagem embaixo dele com `g_form.showFieldMsg()`. Escolhi a mensagem no campo em vez de `alert()`: o aviso fica junto do campo e não trava a página.

   A Business Rule continua necessária: o Client Script só protege a tela, e a regra protege também a gravação por outros caminhos, como uma integração.

3. **UI Policy "Required fields of the session"**, sem condição (vale sempre), com três ações: Short description, Mentor's Name e Session date obrigatórios. Fica no formulário, sem mudar o dicionário de dados.

4. **UI Policy "Show the feedback only to mentors, after acceptance"**:
   - condição: State é Accepted ou Done, com *Reverse if false* (fora desses estados o feedback some);
   - ação: Session Feedback visível;
   - script (*Run scripts*, na *Advanced view*), porque a ação sozinha mostraria o feedback também para a mentorada:

```javascript
function onCondition() {
    if (!g_user.hasRole('x_49127_mentorsh_0.mentor'))
        g_form.setDisplay('session_feedback', false);
}
```

5. **Process Flow**: quatro etapas na tabela da sessão (Draft, Awaiting approval, Accepted e Done), cada uma com a condição do seu estado. O formatter *Process Flow* foi colocado no topo do formulário pelo Form Layout. Uma sessão rejeitada não aparece em nenhuma etapa, porque o caminho principal não passa por ela.

6. **Item de menu**: o campo *Condition* recebeu o script de servidor

```javascript
gs.hasRole('x_49127_mentorsh_0.mentor') || gs.hasRole('x_49127_mentorsh_0.mentee')
```

   Com isso, quem não tem um dos dois papéis não vê o link.

---

## Testes

| Teste | Usuário | Resultado esperado | Resultado |
|---|---|---|---|
| Gravar uma sessão com data passada direto pela API | admin | Gravação cancelada | Cancelada pela Business Rule, nenhum registro criado |
| Digitar uma data passada no formulário | admin | Campo limpo e mensagem | Ok |
| Digitar uma data passada no pedido do portal | Ana | Campo limpo e mensagem | Ok |
| Abrir uma sessão nova | admin | Três campos obrigatórios, feedback escondido, Process Flow em Draft | Ok |
| Abrir a própria sessão concluída | Ana | Process Flow em Done, sem o feedback | Ok |
| Abrir a mesma sessão | Mentor da Silva | Feedback visível | Ok |
| Abrir o Employee Center | Abel Tuter, fora do programa | Sem o link do pedido | Ok |

---

## O que deu errado no caminho

- As ações das UI Policies e o campo dos Client Scripts foram criados primeiro sem o vínculo com a policy e com o campo. A data passada não era barrada e os asteriscos não apareciam. Os vínculos foram refeitos nos próprios formulários e os testes passaram.
- O formatter do Process Flow entrou no formulário, mas a mudança de layout não foi para o commit. Salvar pelo Form Layout registrou a seção, e ela entrou num segundo commit.

---

## Prática

### 1. Formulário com data passada: mensagem, campos obrigatórios e Process Flow

![Data passada no formulário](prints/extras-formulario-data-passada.jpg)

### 2. Data passada no pedido do portal

![Data passada no portal](prints/extras-portal-data-passada.jpg)

### 3. O Client Script

![Client Script](prints/extras-client-script.jpg)

### 4. UI Policy do feedback: condição

![UI Policy do feedback](prints/extras-ui-policy-feedback.jpg)

### 5. UI Policy do feedback: script por papel

![Script da UI Policy](prints/extras-ui-policy-script.jpg)

### 6. Sessão concluída vista pela mentorada: sem o feedback

![Sessão vista pela mentorada](prints/extras-sessao-vista-pela-mentorada.jpg)

### 7. A mesma sessão vista pelo mentor: com o feedback

![Sessão vista pelo mentor](prints/extras-sessao-vista-pelo-mentor.jpg)

### 8. Employee Center de quem está fora do programa: sem o link

![Menu sem o link](prints/extras-menu-sem-link.jpg)
