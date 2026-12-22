# ![Ícone do plugin](./icon.png) Justify Pro

Plugin para Adobe XD que distribui o espaço entre palavras para alinhar as duas margens do texto. A última linha de cada parágrafo fica à esquerda. O plugin preserva a fonte, os destaques em negrito e itálico e a entrelinha.

## Instalação

1. [Baixe o Justify Pro 0.4.0](https://github.com/rafaelgsabioni/Justify-Pro/releases/download/v0.4.0/Justify-Pro-0.4.0.xdx).
2. Abra o arquivo .xdx com o Adobe XD e confirme a instalação.

O plugin requer Adobe XD 34 ou superior.

## Como usar

Selecione uma caixa de texto e escolha **Plugins → Justify Pro → Justificar caixa**. O plugin cria uma cópia justificada e oculta o original. Nas próximas aplicações, o plugin reutiliza a cópia vinculada ao original.

**Para redimensionar**, arraste as alças da caixa justificada. O XD redistribui o texto durante o ajuste. Após mudar a largura, use **Justificar caixa** novamente para recalcular os espaços. Se parte do texto ficar oculta, aumente a altura manualmente.

**Para editar o texto**, selecione a cópia e escolha **Plugins → Justify Pro → Voltar ao original**. Edite a caixa original e aplique a justificação novamente. Alterações feitas diretamente na cópia não são transferidas ao original. Mantenha ambas as camadas no mesmo grupo.

## Limitações

- Use texto horizontal sem rotação ou inversão, com espaçamento de parágrafo zero.
- Cada quebra manual encerra um parágrafo. Linhas em branco são mantidas.
- Não há hifenização automática. Em colunas estreitas, palavras longas podem exigir uma caixa mais larga.
- Para redimensionar, use uma caixa de texto de área. Texto de ponto recebe quebras fixas.

## Licença

© 2026 Rafael Sabioni. [Licença proprietária gratuita](./LICENSE.txt) para uso pessoal e profissional, inclusive em projetos comerciais. Você pode instalar o plugin em vários computadores e entregar suas peças sem créditos obrigatórios. Para indicar o plugin, compartilhe o [link oficial](https://github.com/rafaelgsabioni/Justify-Pro). A redistribuição do instalador exige autorização.

## Conferir o instalador

Antes de abrir o arquivo, execute no PowerShell, na pasta do download, o comando abaixo e compare o resultado com o SHA-256 desta versão. Se os valores forem diferentes, descarte o arquivo e baixe-o novamente pela página oficial.

    Get-FileHash .\Justify-Pro-0.4.0.xdx -Algorithm SHA256

    9841cc2d4f9dd4ae37cf378f81d3be7276397bee1428f68ffe8662db46ae478b
