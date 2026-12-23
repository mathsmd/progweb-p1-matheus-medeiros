# Relatório de Avaliação Heurística — Projeto 1

- Autor(a): Matheus de Sousa Medeiros
- Projeto: Agenda Clínica, sistema com pacientes e consultas
- O que foi avaliado: frontend local
- Navegador: Opera 159.0.8154.59

## Lighthouse (Acessibilidade, Desktop)

- Antes das correções: 100 / 100 ![Lighthouse antes](docs/s6/lighthouse-antes.png)
- Depois das correções: __ / 100 ![Lighthouse depois](docs/s6/lighthouse-depois.png)

## Teste do teclado

- Consegui cadastrar um item só com o teclado? Sim
- O foco é visível? Sim
- Depois de remover um item, o foco foi para: o topo da página

## Problema 1
- Onde: lista de pacientes, botão "Remover"
- O que observei: a confirmação de remoção mostra só o número ("Remover o paciente #id?"), sem o nome, o que facilita remover o paciente errado, e não há como desfazer
- Heurística violada: 5 (prevenção de erros)
- Gravidade: 3
- Correção proposta: citar o nome do paciente na confirmação
- Evidência: ![Confirmação só com o número do paciente](docs/s6/p1.png)

## Problema 2
- Onde: formulário de consultas, campo "Médico"
- O que observei: é um campo de texto livre, onde preciso digitar o nome do médico; o mesmo médico pode ser escrito de formas diferentes e erros de digitação passam
- Heurística violada: 6 (reconhecer em vez de lembrar)
- Gravidade: 2
- Correção proposta: trocar por uma lista de seleção com os médicos cadastrados
- Evidência: ![Campo Médico de texto livre](docs/s6/p2.png)

## Problema 3
- Onde: lista de pacientes, após remover um item (acessibilidade, específico de SPA)
- O que observei: ao remover usando o teclado, o foco volta para o topo da página
- Heurística violada: 7 (flexibilidade e eficiência de uso)
- Gravidade: 2
- Correção proposta: mover o foco para o título da lista depois de remover
- Evidência: ![Foco no topo da página após remover](docs/s6/p3.png)

## Problema 4
- Onde: título da aba, na navegação entre pacientes e consultas (acessibilidade, específico de SPA)
- O que observei: o título da aba continua o mesmo em todas as telas
- Heurística violada: 1 (visibilidade do estado do sistema)
- Gravidade: 2
- Correção proposta: atualizar o `document.title` a cada troca de tela (ex.: "Consultas | Agenda Clínica")
- Evidência: ![Título da aba igual em todas as telas](docs/s6/p4.png)

## Problema 5
- Onde: lista de consultas, ao remover uma consulta
- O que observei: a confirmação mostra só o número ("Remover a consulta #id?"), sem paciente nem data, e não há como desfazer
- Heurística violada: 5 (prevenção de erros)
- Gravidade: 2
- Correção proposta: citar o paciente e a data na confirmação (ou oferecer "Desfazer")
- Evidência: ![Confirmação só com o número da consulta](docs/s6/p5.png)

## Correções feitas

| Problema | O que mudei | Commit |
|----------|-------------|--------|
| | | |
| | | |

## Resumo

- Total de problemas: 5
- De gravidade 3 ou 4: 1
- De acessibilidade: 2 · Específicos de SPA: 2
- Os 3 que vou resolver no Projeto 2 (protótipo da próxima semana):
  1. Problema 1: é o mais grave, pois o paciente errado pode ser apagado sem como recuperar
  2. Problema 5: a confirmação não permite reconhecer qual consulta será apagada
  3. Problema 3: obriga quem usa teclado a percorrer a página de novo após cada remoção