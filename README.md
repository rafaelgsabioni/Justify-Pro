# ![Ícone do plugin](./icon.png) Justify Pro

Plugin para Adobe XD que distribui o espaço entre palavras para alinhar as duas margens do texto. A última linha de cada parágrafo fica à esquerda. O plugin preserva a fonte, os destaques em negrito e itálico e a entrelinha.

## Instalação

1. [Baixe o Justify Pro 0.2.2](https://github.com/rafaelgsabioni/Justify-Pro/releases/download/v0.2.2/Justify-Pro-0.2.2.xdx).
2. Abra o arquivo .xdx com o Adobe XD e confirme a instalação.

O plugin requer Adobe XD 34 ou superior.

## Como usar

Selecione uma caixa de texto e escolha **Plugins → Justify Pro → Justificar caixa**. O plugin cria uma cópia justificada e oculta o original. Se faltar altura, aumente a caixa conforme o aviso e tente novamente.

Para editar o texto ou alterar a largura, selecione a cópia e escolha **Plugins → Justify Pro → Voltar ao original**. Edite a caixa original e aplique a justificação novamente. Alterações feitas diretamente na cópia não são transferidas ao original. Mantenha ambas as camadas no mesmo grupo.

## Limitações

- Use texto horizontal sem rotação ou inversão, com espaçamento de parágrafo zero.
- Cada quebra manual encerra um parágrafo. Linhas em branco são mantidas.
- Não há hifenização automática. Em colunas estreitas, palavras longas podem exigir uma caixa mais larga.
- A cópia tem quebras fixas. Espaços consecutivos e tabulações são normalizados.

## Licença

© 2026 Rafael Sabioni. [Licença proprietária gratuita](./LICENSE.txt) para uso pessoal e profissional, inclusive em projetos comerciais. Você pode instalar o plugin em vários computadores e entregar suas peças sem créditos obrigatórios. Para indicar o plugin, compartilhe o [link oficial](https://github.com/rafaelgsabioni/Justify-Pro). A redistribuição do instalador exige autorização.

## Conferir o instalador

Antes de abrir o arquivo, execute no PowerShell, na pasta do download, o comando abaixo e compare o resultado com o SHA-256 desta versão. Se os valores forem diferentes, descarte o arquivo e baixe-o novamente pela página oficial.

    Get-FileHash .\Justify-Pro-0.2.2.xdx -Algorithm SHA256

    c15ff99bfa564930239086d3dba559fd124ff8b7d3930d7580219d2e8bafdc8b

