Welcome to the Aprovisionamiento-de-red-WiFi-IOT wiki!

Diagrama UML:

<img width="200" height="300" alt="Blank diagram" src="https://github.com/user-attachments/assets/7f0477b1-0ab9-46cf-97d6-be11b1bbfed0" />

Explicación del código

Este código convierte al ESP32 en un dispositivo que puede configurarse fácilmente para conectarse a redes WiFi sin necesidad de modificar el código. Para lograrlo, se utiliza una combinación de modo Access Point (AP) y modo Station (STA), además de un servidor web que permite guardar y administrar credenciales de conexión.
Inicio del Access Point y variables principales
El ESP32 arranca creando una red propia con el siguiente bloque de código:

```
const char* apSSID = "ESP32_Config";
const char* apPassword = "12345678";
```

Esto significa que, cada vez que se enciende el dispositivo, aparece disponible una red llamada ESP32_Config, protegida con la clave 12345678. El usuario puede conectarse a esta red desde su celular o computador.
Las credenciales de la red a la que el ESP32 intentará conectarse en modo cliente se manejan con estas variables:

```
String staSSID = "";
String staPassword = "";
Preferences preferences;
```

Aquí staSSID y staPassword guardan el nombre y contraseña de la red WiFi configurada, mientras que preferences permite usar la memoria no volátil (NVS) para almacenar esta información de forma persistente.
Página principal de configuración
Una vez que el usuario se conecta al Access Point y abre el navegador en la dirección del ESP32 (por defecto http://192.168.4.1), se encuentra con la página principal definida en la función 

```
handleRoot():
server.on("/", handleRoot);
```

Dentro de esta función se construye el HTML que muestra el estado actual de la conexión. Si el ESP32 está conectado a una red, se indica el nombre del SSID y la dirección IP obtenida:

```
if (WiFi.status() == WL_CONNECTED) {
html += "<p> Conectado a la red: <b>" + staSSID + "</b></p>";
html += "<p>IP asignada: " + WiFi.localIP().toString() + "</p>";
} else {
html += "<p> No conectado a ninguna red WiFi</p>";
}
```

En la misma página también se incluye un formulario para configurar una nueva red:

```
html += "<form action='/save' method='POST'>";
html += "SSID: <input type='text' name='ssid'><br><br>";
html += "Password: <input type='password' name='pass'><br><br>";
html += "<input type='submit' value='Guardar'>";
html += "</form>";
```

Y, finalmente, un botón para borrar las credenciales almacenadas:

```
html += "<form action='/delete' method='POST'>";
html += "<input type='submit' value='Borrar datos guardados'>";
html += "</form>";
```

Guardar credenciales WiFi
Cuando el usuario introduce un SSID y una contraseña en el formulario, estos se envían al endpoint /save, que está definido así:

```
server.on("/save", HTTP_POST, handleSave);
```

La función handleSave() recibe los datos y los guarda en la memoria no volátil del ESP32:

```
preferences.begin("wifi", false);
preferences.putString("ssid", staSSID);
preferences.putString("pass", staPassword);
preferences.end();
```

De esta forma, aunque el dispositivo se apague o reinicie, recordará las credenciales. Si el guardado fue correcto, el servidor responde con un mensaje confirmando el éxito:

```
server.send(200, "text/html", "<h2>Datos guardados</h2><p>Reinicia el ESP32 para aplicar cambios.</p>");
```

El flujo esperado aquí es que, tras reiniciar, el ESP32 intente conectarse a la red WiFi recién configurada.

Borrar credenciales

Si por alguna razón el usuario quiere eliminar la configuración WiFi guardada, puede hacerlo desde el botón de la página principal. Ese formulario envía una petición al endpoint /delete, definido así:

```
server.on("/delete", HTTP_POST, handleDelete);
```

En handleDelete(), las credenciales se eliminan con el siguiente bloque:

```
preferences.begin("wifi", false);
preferences.clear();
preferences.end();
staSSID = "";
staPassword = "";
```

Esto asegura que en el próximo reinicio, el ESP32 ya no intentará conectarse a ninguna red y funcionará únicamente como Access Point. El servidor web devuelve una respuesta clara al usuario:

```
server.send(200, "text/html", "<h2> Datos borrados</h2><p>Reinicia el ESP32. Ahora solo funcionará como Access Point.</p>");
```

Proceso de arranque y conexión

La lógica de arranque del ESP32 se encuentra en la función setup(). Allí primero se leen las credenciales guardadas en memoria:

```
preferences.begin("wifi", true);
staSSID = preferences.getString("ssid", "");
staPassword = preferences.getString("pass", "");
preferences.end();
```

Luego se activa el modo dual AP + STA:

```
WiFi.mode(WIFI_AP_STA);
WiFi.softAP(apSSID, apPassword);
```

Si existen credenciales, se intenta conectar a la red WiFi:

```
if (staSSID != "") {
  WiFi.begin(staSSID.c_str(), staPassword.c_str());
  unsigned long start = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - start < 10000) {
    delay(500);
    Serial.print(".");
 }
}
```

De este modo, el dispositivo tiene hasta 10 segundos para establecer la conexión. Si lo logra, mostrará la IP asignada en consola y en la página principal; si no, seguirá funcionando solo como punto de acceso.

Ejemplo de uso narrado

Imaginemos que el usuario enciende el ESP32 por primera vez. Al no haber credenciales guardadas, el dispositivo crea únicamente la red ESP32_Config. El usuario se conecta a esta red desde su teléfono y entra en el navegador a la dirección 192.168.4.1. Allí ve la página inicial, que indica que no hay ninguna conexión WiFi activa. En el formulario escribe el SSID de su red doméstica, por ejemplo MiRed, y la clave correspondiente. Al presionar “Guardar”, el ESP32 almacena esos datos en memoria. Después de reiniciar, el ESP32 intentará conectarse automáticamente a MiRed. Si lo consigue, en la página web aparecerá que ya está conectado, junto con la dirección IP asignada.

En caso de que más adelante quiera cambiar la red a la que se conecta el dispositivo, simplemente vuelve a entrar a la página principal, introduce las nuevas credenciales y guarda los datos. Si desea borrar toda la configuración, utiliza el botón de eliminación, con lo cual el ESP32 se reiniciará y quedará únicamente en modo Access Point, listo para ser configurado nuevamente.

Conclusiones:

En conclusión, este código le da al ESP32 una forma práctica y flexible de administrar sus credenciales WiFi a través de una interfaz web. Los tres endpoints (/, /save y /delete) cubren todo el ciclo de configuración: ver el estado, guardar nuevas credenciales y eliminar las almacenadas. Gracias al uso de la memoria no volátil con Preferences, la información se mantiene incluso después de apagar el dispositivo, lo que permite que este recuerde la red a la que debe conectarse en futuros arranques.

Pruebas de Postoman

## Imagen get con IP local
<img width="1091" height="870" alt="getenlocal" src="https://github.com/user-attachments/assets/220cfdad-da8c-43a3-addd-3a9eada308ee" />

## Imagen post en local para conectar con User y Password
<img width="1351" height="680" alt="PostLocaluspas" src="https://github.com/user-attachments/assets/d352cc0b-835d-4867-85e3-3d87bbc3141b" />

## Imagen mostrando conexion a internet despues del post
<img width="1084" height="880" alt="conectadawifi" src="https://github.com/user-attachments/assets/819d1969-1052-4a52-aaa6-6615997f5f67" />

## Imgen get con la IP asignada al conectarse a la red
<img width="1351" height="883" alt="getraiz" src="https://github.com/user-attachments/assets/d58f2e27-2d75-4b44-8e42-671f2accc49b" />

## Imagen post del delete desde la IP asignada por la red
<img width="833" height="714" alt="Deletewifi" src="https://github.com/user-attachments/assets/0936b131-9681-4484-8a12-673b1f677374" />




Anexo de link de la conversación que se uso para la creación del codigo: https://chatgpt.com/share/68de7741-7b64-8002-b563-9b9dbfe336bc
