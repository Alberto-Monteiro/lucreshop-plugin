# LucreShop para Claude

Selecione ofertas de marketplaces, revise a fila das campanhas e acompanhe importações no projeto que você autorizou. [Guia de instalação](https://app.lucreshop.com.br/downloads/plugin/guia.html)

## Tratamento de dados

O conector MCP do LucreShop usa OAuth para vincular sua conta ao projeto e às permissões escolhidas. Conforme a operação, o conector consulta campanhas, ofertas, mensagens, imagens e recibos de importação. As alterações confirmadas, como mensagens enviadas à fila e imagens substituídas, são salvas no LucreShop.

Para ambientar uma foto, a skill de revisão de fila pode pedir à ferramenta de imagem habilitada pelo usuário que gere um cenário a partir de uma descrição. O LucreShop combina esse cenário com a foto original na tela de revisão. Você também pode escolher uma imagem pronta e fornecê-la ao LucreShop como arquivo ou link HTTPS. O processamento pela ferramenta de imagem segue a política do serviço escolhido pelo usuário.

Os dados operacionais ficam no LucreShop enquanto forem necessários à operação. Você pode revogar o acesso do assistente em **Conexões de IA**. [Política de Privacidade](https://lucreshop.com.br/politica-de-privacidade)
