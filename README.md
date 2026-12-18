# Minha Grana — finanças por conversa

O Minha Grana transforma uma mensagem como “Gastei R$ 45 no mercado hoje” em uma sugestão de lançamento. A pessoa confere o valor e a categoria antes de salvar. Depois, pode consultar o saldo do mês, conversar sobre seus gastos e acompanhar uma meta.

Desenvolvi este aplicativo no Lovable como desafio de vibe-coding da DIO. O ponto de partida foi uma pergunta simples: como ajudar quem esquece de anotar os gastos e desiste de preencher planilhas?

**[Experimentar o aplicativo](https://chatwise-money-garden.lovable.app/) · [Assistir à demonstração no YouTube](https://youtu.be/g0Y97zcLWhc)**

## O aplicativo em ação

Na demonstração, registro uma receita de R$ 2.100 e uma despesa de R$ 1.200. O relatório mostra R$ 900 de saldo. Depois, adiciono R$ 200 a uma meta e acompanho esse valor separadamente das despesas. Assim dá para ver, na mesma sessão, quanto entrou, quanto saiu e quanto foi destinado a um objetivo.

## Do PRD ao protótipo

Preparei o PRD com o ChatGPT para definir o público, as telas e os critérios de aceitação. Uma das decisões foi exigir confirmação antes de salvar uma movimentação interpretada pela IA. Outra foi calcular o saldo com os lançamentos registrados e acompanhar os aportes em separado.

<details>
<summary>Ver o prompt inicial preparado para o Lovable</summary>

```text
Crie um aplicativo web responsivo chamado Minha Grana, em português brasileiro, para organização de finanças pessoais por meio de conversas. É um projeto de conclusão de curso da DIO desenvolvido com vibe-coding. O público são iniciantes que desejam registrar gastos de maneira simples e natural.

Use uma identidade visual moderna, acolhedora e acessível, com verde-escuro, fundo claro, ícones consistentes e boa legibilidade. Priorize o celular, com navegação inferior e layout adaptado ao desktop.

Implemente as telas Login/Cadastro, Início, Chat Financeiro, Movimentações, Metas, Relatórios e Perfil. O dashboard deve apresentar receitas, despesas, saldo do mês, gráfico de gastos por categoria e metas em andamento. Crie filtros por mês e categoria e estados de carregamento, vazio e erro.

O principal recurso é o chat. O usuário pode escrever “Gastei R$ 45 no mercado hoje” ou “Recebi 1500 de salário”. Interprete o tipo, o valor, a descrição, a data e a categoria. Mostre um cartão editável com os dados identificados e peça confirmação antes de salvar. Caso falte informação essencial, solicite esclarecimento. Não crie transações duplicadas. Permita editar e excluir registros posteriormente.

Permita criar metas com nome, valor desejado e prazo opcional, registrar aportes e calcular o progresso em percentual. Exiba aportes separadamente de despesas para evitar dupla contagem.

Integre Lovable Cloud ou Supabase para autenticação e armazenamento de usuários, transações, metas, aportes e mensagens. Proteja os dados por usuário. Armazene valores em centavos e faça os cálculos financeiros de forma determinística. O formato de exibição deve ser R$ com padrão pt-BR.

Implemente o Agente Financeiro com uma função de servidor, mantendo as credenciais protegidas. O agente deve interpretar linguagem natural e apresentar recomendações educativas somente com base nos dados disponíveis do usuário. Se houver poucos registros, apresente sugestões gerais. Dê feedback quando o serviço de IA estiver indisponível.

Comece pelas telas e fluxos principais e depois conecte o backend. Inclua exemplos claramente identificados como demonstração apenas se necessários. Garanta que a versão final permita criar dados reais de teste, alterar registros, consultar relatórios e recuperar os dados em uma nova sessão. Valide os fluxos principais com testes manuais.
```

</details>

## Interações com o Lovable

| Etapa | O que aconteceu |
| --- | --- |
| Cadastro | Defini a confirmação por e-mail e escolhi guardar o nome de exibição. O Lovable conectou o nome à saudação inicial e à edição no perfil. |
| Movimentações | O Lovable conectou o chat, os registros e o painel ao Lovable Cloud. Os valores são tratados em centavos e o usuário confirma os lançamentos. |
| Validação | O Lovable relatou 17 testes aprovados e verificou edição, metas, aportes e recuperação dos dados em outra sessão usando uma conta temporária. |

## Reflexão sobre a experiência

**O que funcionou bem?** Definir o resultado esperado no PRD facilitou testar o aplicativo. Ao informar uma receita e uma despesa conhecidas, pude conferir o saldo na tela. O mesmo valeu para o aporte, que apareceu na meta sem alterar o total das despesas.

**O que exigiu mais de uma interação?** Na demonstração, informei o salário e as despesas na mesma mensagem. O chat apresentou primeiro a receita para confirmação. Para registrar a despesa, enviei o valor em uma mensagem separada.

**O que aprendi sobre conversar com IA?** Um exemplo concreto serve tanto para pedir uma funcionalidade quanto para conferir a entrega. Ao dizer o tipo de movimentação e o valor em frases curtas, ficou mais fácil conferir cada lançamento antes de salvar.

