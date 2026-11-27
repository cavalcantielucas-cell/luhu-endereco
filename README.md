# luhu-endereco

Endereço atual da API do LuHu+ (ambiente LAB), publicado automaticamente pelo servidor.

- `endereco.json` é **assinado** (ECDSA P-256 / SHA-256). Os aplicativos só aceitam o arquivo se a assinatura conferir com a chave pública embutida neles, se o número de sequência (`seq`) não for menor que o último aceito e se o endereço for um host permitido.
- Não edite este arquivo à mão: uma alteração sem a chave de assinatura é recusada pelos aplicativos.
- Este repositório não contém senhas, tokens nem dados de assinantes.
