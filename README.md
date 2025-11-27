# Projeto ESP32 – Envio de Intensidade WiFi (RSSI) para Ubidots via MQTT

Este projeto utiliza um **ESP32** para medir a intensidade do sinal WiFi (RSSI, em dBm) e enviar esse valor para a plataforma **Ubidots** usando o protocolo **MQTT**.
A cada intervalo configurado, o microcontrolador mede o nível do sinal da rede conectada e publica o dado no dispositivo “stuff” dentro da sua conta Ubidots.

---

## Como funciona o código

1. **Configuração do WiFi**
   O ESP32 conecta à rede WiFi usando SSID e senha definidos no código.

2. **Leitura do RSSI**
   O comando abaixo mede a intensidade do sinal WiFi em **dBm**:

   ```cpp
   int rssi = WiFi.RSSI();
   ```

3. **Envio para o Ubidots via MQTT**
   A biblioteca **Ubidots MQTT for ESP32 and ESP8266** é usada para:

   * conectar ao broker MQTT da Ubidots
   * enviar o valor `rssi` como variável dentro do dispositivo escolhido
   * manter a conexão ativa automaticamente

4. **Publicação periódica**
   A cada poucos segundos, o ESP32 envia a variável “wifi_strength” (exemplo) para o Ubidots, onde pode ser visualizada em dashboards.

---

## Dependências

* Arduino IDE 2.x
* Placa: **ESP32 Dev Module**
* Biblioteca: **"Ubidots MQTT for ESP32 and ESP8266" (Jagrit)**
* Conta no **Ubidots** (Educational ou Industrial)

---

## Código completo

```cpp
#include <WiFi.h>           // Biblioteca para conexão WiFi
#include <PubSubClient.h>   // Biblioteca para o protocolo MQTT

// ---- Configurações Ubidots MQTT ----
#define MQTT_BROKER "industrial.api.ubidots.com" // Servidor Ubidots
#define MQTT_PORT 1883                           // Porta MQTT
#define TOKEN "BBUS-zZ50sAEGCOJCb4Wa1uxgi5fWYA1RO1" // Token de autenticação
#define DEVICE "source1"                         // Nome do dispositivo no Ubidots

// ---- Configurações WiFi ----
#define WIFINAME "Inteli.Iot"
#define WIFIPASS "%(Yk(sxGMtvFEs.3"

WiFiClient espClient;
PubSubClient client(espClient);

unsigned long lastMsg = 0;

// Função chamada ao receber uma mensagem MQTT (para comandos)
void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Mensagem recebida [");
  Serial.print(topic);
  Serial.print("] ");

  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();
}

// Tenta reconectar ao broker MQTT
void reconnect() {
  while (!client.connected()) {
    Serial.print("Tentando conectar ao MQTT... ");

    // Conexão com ID do cliente e o TOKEN Ubidots
    if (client.connect("ESP32_Client", TOKEN, "")) {
      Serial.println("Conectado!");

      // Subscreve ao tópico para receber comandos do Ubidots
      client.subscribe("/v1.6/devices/source1/lv");

    } else {
      Serial.print("Falhou, rc=");
      Serial.print(client.state());
      Serial.println(" Tentando novamente em 5 segundos");
      delay(5000);
    }
  }
}

// Configuração inicial (executa uma vez)
void setup() {
  Serial.begin(115200);

  Serial.print("Conectando ao WiFi...");
  WiFi.begin(WIFINAME, WIFIPASS);

  // Espera a conexão WiFi
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi conectado!");

  // Configurações do cliente MQTT
  client.setServer(MQTT_BROKER, MQTT_PORT);
  client.setCallback(callback);
}

// Loop principal (executa repetidamente)
void loop() {
  // Garante que o cliente MQTT esteja conectado
  if (!client.connected()) {
    reconnect();
  }
  // Mantém a conexão ativa e processa mensagens de entrada
  client.loop();

  unsigned long now = millis();
  // Envia dados a cada 500 milissegundos
  if (now - lastMsg > 500) {
    lastMsg = now;

    // -----------------------------
    // CAPTURA E ENVIA RSSI
    // -----------------------------
    int rssi = WiFi.RSSI();    // Captura o RSSI (intensidade do sinal WiFi)
    Serial.print("RSSI: ");
    Serial.println(rssi);

    // Monta o JSON de payload: {"stuff": valor_rssi}
    String payload = "{";
    payload += "\"stuff\":" + String(rssi);
    payload += "}";

    // Monta o tópico de publicação: /v1.6/devices/source1
    String topic = "/v1.6/devices/";
    topic += DEVICE;

    Serial.print("Publicando: ");
    Serial.println(payload);

    // Publica o dado no Ubidots
    client.publish(topic.c_str(), payload.c_str());
  }
}
```

---

## Vídeo do funcionamento

[[https://www.youtube.com/watch?v=dQw4w9WgXcQ](https://www.youtube.com/watch?v=dQw4w9WgXcQ)](https://youtube.com/shorts/qexWFsSjRIg)
