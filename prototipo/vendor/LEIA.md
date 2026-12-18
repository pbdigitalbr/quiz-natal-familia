# Bibliotecas copiadas (modo celular)

Estes arquivos só carregam quando o organizador escolhe "Cada time responde pelo celular". O modo conduzido não usa nenhum deles e funciona sem internet.

Nada vem de CDN: os arquivos foram baixados do registro npm, conferidos pelo hash oficial do pacote e copiados para cá sem alteração.

| Arquivo | Pacote e versão | Licença | Origem |
|---|---|---|---|
| `peerjs-1.5.5.min.js` | peerjs 1.5.5 (`dist/peerjs.min.js`) | MIT (`peerjs-LICENSE.txt`) | https://registry.npmjs.org/peerjs/-/peerjs-1.5.5.tgz |
| `qrcode-generator-2.0.4.js` | qrcode-generator 2.0.4 (`dist/qrcode.js`), de Kazuhiko Arase | MIT (no cabeçalho do arquivo) | https://registry.npmjs.org/qrcode-generator/-/qrcode-generator-2.0.4.tgz |

## Como conferir

Hash do pacote no npm (campo `integrity`), que bateu com o arquivo `.tgz` baixado:

- peerjs 1.5.5: `sha512-viMUCPDL6CSfOu0ZqVcFqbWRXNHIbv2lPqNbrBIjbFYrflebOjItJ4hPfhjnuUCstqciHVu9vVJ7jFqqKi/EuQ==`
- qrcode-generator 2.0.4: `sha512-mZSiP6RnbHl4xL2Ap5HfkjLnmxfKcPWpWe/c+5XxCuetEenqmNFf1FH/ftXPCtFG5/TDobjsjz6sSNL0Sr8Z9g==`

Hash de cada arquivo desta pasta:

- `peerjs-1.5.5.min.js`: `sha384-x0YgkOr/3UOZP2CRDxGW9e0Q+2Qjyr3uJrm4xU32Y7ZCNAo7Cc7bjhrZMi/dwczu`
- `qrcode-generator-2.0.4.js`: `sha384-e9EFD6BGC90bkW9aDV5xbbBfzwN7G8YImHao2lfLVKV/hPB0E0go+H3I64h7oHtA`

Para conferir no terminal:

```bash
openssl dgst -sha384 -binary peerjs-1.5.5.min.js | openssl base64 -A
```

## O que o PeerJS usa de fora

- Servidor público de sinalização do PeerJS (`0.peerjs.com`): só apresenta telão e celulares uns aos outros. Sem conta.
- STUN do Google (`stun.l.google.com:19302`) e TURN público do PeerJS (`eu-0.turn.peerjs.com`, `us-0.turn.peerjs.com`): ajudam a ligação passar pela rede de casa.

Se esses serviços estiverem fora do ar, o modo celular não abre e o jogo segue pelo modo conduzido ("Continuar sem celulares").

Para trocar de versão: baixar o `.tgz` do npm, conferir o `integrity`, copiar o arquivo e atualizar esta tabela e o nome do arquivo em `prototipo/index.html`.
