# Configuração de Credenciais

Para compilar e executar este projeto corretamente, é necessário criar um arquivo de cabeçalho chamado `credentials.h` na pasta `include` do projeto.
Esse arquivo conterá as credenciais de rede, chave de API e chave AES utilizadas pelo código.

## Passo a passo

1. Navegue até a pasta `include` do seu projeto.
2. Crie um novo arquivo chamado `credentials.h`.
3. Cole o conteúdo abaixo dentro do arquivo e ajuste as informações para o seu ambiente:

```c
#ifndef CREDENTIALS_H
#define CREDENTIALS_H

#include <stdint.h>

/**
 * Chave AES-128 para criptografia dos dados.
 * Altere os valores conforme necessário.
 */
static const uint8_t AES_KEY[16] = {
    0x00, 0x01, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08,
    0x09, 0x0A, 0x0B, 0x0C, 0x0D, 0x5E, 0x0F, 0x10};

/**
 * Credenciais de rede Wi-Fi.
 * Substitua pelos valores reais da sua rede.
 */
#define WIFI_SSID           "ssid"
#define WIFI_PASSWORD       "password"

/**
 * Chave de API do ThingSpeak.
 * Substitua pela chave do seu canal.
 */
#define THINGSPEAK_API_KEY  "ABCDEFGH12345678"

#endif /* CREDENTIALS_H */
