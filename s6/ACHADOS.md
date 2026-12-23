# S6 · Parte A — Achados no painel de clientes

Avaliador(a): Matheus de Sousa Medeiros

| # | Onde | O que observei | Heurística | Gravidade (0–4) |
|---|------|----------------|------------|-----------------|
| 1 | Botão de salvar | Está escrito "POST" | 2 (mundo real) | 3 |
| 2 | Formulário, ao salvar com CPF com pontos | Aparece só "Erro 422", pequeno, no canto de baixo, e some em poucos segundos | 9 (diagnosticar o erro) | 3 |
| 3 | Campo CPF | O envio falha e nada diz qual formato é aceito | 10 (ajuda) | 3 |
| 4 | Formulário | Apertar Enter dentro de um campo não faz nada | 7 (eficiência) | 2 |
| 5 | Título no topo da página | O título é "SISBANK :: MÓDULO CAD_CLI v0.3", um nome técnico que não diz ao funcionário o que a tela faz | 2 (mundo real) | 2 |
| 6 | Faixa do topo | Aparecem versão, contador de requisições e ambiente, informações que só interessam a quem programa | 8 (minimalista) | 1 |
| 7 | Botão de salvar e ✕ de remover | Ao navegar com Tab, o foco não chega nem no botão de salvar nem no ✕: quem não usa mouse não alcança essas ações | 7 (eficiência de uso) | 4 |
| 8 | Edição de um cliente (link "alt" na tabela) | Ao clicar para editar o Bruno, os campos se preenchem, mas nada indica que estou editando e não existe como cancelar | 3 (controle e liberdade) | 3 |
| 9 | Ações da tabela | Os botões se chamam "alt" e "✕", nomes que não explicam o que fazem | 2 (mundo real) | 2 |

## Lighthouse (Acessibilidade, Desktop)

- Antes dos consertos: 47
- Depois do Passo A6: 93
- Depois do Passo A7: 100
- Depois do Passo A8: 100

## Teste do teclado

- Antes: o foco aparece ao apertar Tab? Sim.
- Antes: o Tab chega ao botão de salvar e ao ✕ de remover? Não chega em nenhum dos dois.
- Antes: consegui cadastrar um cliente só com o teclado? Não: o Tab não chega ao botão de salvar e o Enter dentro dos campos não envia, então só dá para enviar clicando com o mouse.
- Depois: sim, consigo cadastrar um cliente só com o teclado.