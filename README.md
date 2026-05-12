# Write-up-El-Centinela

Maquina de la plataforma www.whoami-labs.com

Inicie la maquina vulnerable

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 002546" src="https://github.com/user-attachments/assets/5232b694-65d6-40f8-95ba-17cc9b460a98" />

# RECONOCIMIENTO

Una vez tengo esta maquina iniciada hice un escaneo de puertos utilizando la herramienta nmap

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 002646" src="https://github.com/user-attachments/assets/474b5084-65e0-43a5-b967-6268d8d32dfa" />

Encontre un servicio que me llamo la atencion porque nunca antes lo habia visto asi que investigue un poco por internet en busca de que manera se podia explotar este puerto y encontre algo de información la cual hablaba de obtener una reverse shell, asi que inicie el proceso

<img width="1920" height="291" alt="Captura de pantalla 2026-05-11 003231" src="https://github.com/user-attachments/assets/c06de2ed-192a-42c7-9f66-08860ee5657d" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 003339" src="https://github.com/user-attachments/assets/ef089934-0ee5-4626-8124-54189e4240d7" />

# EXPLOTACIÓN

Ya habiendo configurado el servicio puse mi kali en escucha y procedi a inyectar el codigo malicioso en el navegador el cual me iba a dar la reverse shell

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 003617" src="https://github.com/user-attachments/assets/8fc21cf5-d4f7-4708-b9b7-5f9cd9729757" />

Obtuve acceso

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 003624" src="https://github.com/user-attachments/assets/d2e93046-a145-4627-a077-02cc3ce224d7" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 004114" src="https://github.com/user-attachments/assets/84ebaf3b-8fdc-4be3-8090-675d564ec68a" />

Obtuve la flag de usuario


<img width="1920" height="621" alt="Captura de pantalla 2026-05-11 005716" src="https://github.com/user-attachments/assets/0c77ece8-7f0f-4e46-8eb5-5d8cf67cc8e2" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 005726" src="https://github.com/user-attachments/assets/31b3816d-7106-407f-996d-e46d2ad1c2ee" />

# ESCALADA DE PRIVILEGIOS

Luego busque si esta maquina tenia algun crontab y si encontre uno, el cual prmiti a cada minuto una tarea que consistia en ejecutar un script, asi que procedimos a modificarlo para que en la siguiente vez que ejcutara le diera permisos de suid al archivo que habia creado anteriormene llamado  /home/operator/bin/curl la que iba a permitirnos una shell de bash pero esta ya con el usuario root

<img width="1920" height="600" alt="Captura de pantalla 2026-05-11 005749" src="https://github.com/user-attachments/assets/ba5c8f67-7171-4f53-b694-d103d4e760f6" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 005822" src="https://github.com/user-attachments/assets/54666d7b-d5ab-4d6e-87a8-bb020515d7ed" />

y obtuvimos acceso

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 010037" src="https://github.com/user-attachments/assets/0d5d6114-c6e7-4b6b-a50a-b96ca65585f7" />

# RESULTADOS

Encontramos la flag

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 010101" src="https://github.com/user-attachments/assets/d6311f30-504f-484c-a704-303e0171c985" />

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 010112" src="https://github.com/user-attachments/assets/c39610b8-47a7-48c5-9f94-52f0cfc1cddd" />

# MAQUINA POWNED

<img width="1920" height="1140" alt="Captura de pantalla 2026-05-11 010125" src="https://github.com/user-attachments/assets/b2f0127c-8432-49f2-80fb-79916441fd8b" />





