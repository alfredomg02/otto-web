# Otto Web

Versão web do bichinho de estimação Otto (Monok), publicada via GitHub
Pages para permitir treinar o Otto no celular e sincronizar o progresso
com a versão desktop.

Espelho gerado a partir do `pet.html` do projeto principal
(app Electron), com um shim que troca a persistência via `electron-store`
por `localStorage` quando aberto fora do Electron.

Não editar diretamente sem também atualizar o `pet.html` de origem.
