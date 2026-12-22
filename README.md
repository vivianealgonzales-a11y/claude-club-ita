# Claude Club ITA

Registro da minha participação no **Claude Club do ITA** (2026), uma comunidade de estudantes que explora IA generativa e o **Claude Code**, o agente de programação da Anthropic que trabalha direto no terminal e nos arquivos do projeto.

## O que é o clube

O Claude Club reúne estudantes interessados em usar modelos de linguagem como ferramenta de trabalho: escrever e revisar código, automatizar tarefas e prototipar ideias rapidamente. A proposta é aprender fazendo, com projetos curtos e troca de experiências entre os participantes.

## O que eu fiz: um jogo de luta no navegador

Meu projeto no clube foi um **jogo de luta 2D feito inteiramente com o Claude Code**, partindo de descrições em linguagem natural e refinando o resultado por conversa, sem escrever o código à mão.

- **Um único arquivo HTML** com CSS e JavaScript (Canvas 2D), sem bibliotecas nem instalação.
- **Modos 1 vs 1 e 2 vs 2** (no 2 vs 2 a luta é revezada: quando uma lutadora cai, a parceira entra, e dá para trocar no meio da luta).
- **Contra o computador ou com 2 jogadores** no mesmo teclado; a adversária controlada pelo computador tem uma IA simples de aproximação, ataque e uso de especiais.
- **Personagens desenhadas por código**, cada uma com cores, frase e dois golpes especiais (projétil, investida, área, chuva de objetos, pisão, modo especial), com barra de vida e de energia.
- **Duas versões**: uma para PC (teclado) e uma para celular (controles na tela).
- Opção de colocar uma foto no rosto da personagem, que fica salva só no navegador de quem joga.

### Por que o código não está aqui

As versões do jogo têm fotos e apelidos de pessoas reais embutidos no código. Para preservar a privacidade delas, o código não foi publicado neste repositório.

## Como foi o processo

1. Descrevi a ideia geral (modos de jogo, controles, cenário) e pedi uma primeira versão jogável.
2. Fui testando no navegador e pedindo ajustes pontuais: física do pulo, alcance do soco, custo de energia dos especiais, comportamento da IA.
3. Pedi a adaptação para celular, com botões na tela e layout responsivo.
4. Acrescentei personagens e golpes novos aos poucos, sempre testando antes do próximo pedido.

## O que aprendi

- **Pedidos pequenos e verificáveis funcionam melhor** do que pedir tudo de uma vez: cada iteração ficava fácil de testar.
- **Descrever o comportamento esperado** ("quando a vida chega a zero, a parceira entra") rende código melhor do que descrever a implementação.
- **Ler o código gerado** ajuda a pedir correções precisas e a entender o que o modelo fez (laço do jogo, colisão, estados de animação).
- **Cuidado com dados pessoais**: antes de publicar, é preciso revisar o que está embutido nos arquivos, inclusive imagens em base64.

## Licença

[MIT](LICENSE)
