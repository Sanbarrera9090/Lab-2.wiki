# Video: https://youtu.be/v0wbxaqmm-I

# RECOMENDADO ESCUCHAR MIENTRAS SE LEE LA WIKI https://www.youtube.com/watch?v=EEORWDvHZTk&t=1s
![IMG_7395](https://user-images.githubusercontent.com/78422799/192424370-693613cf-914d-4f0e-8388-529127a8ed0e.jpeg)

## 1: Monte la topología lógica en la sala de redes emulado (topología física) en CISCO Packet Tracer. Utilice los modelos de Switch CISCO Serie 2960 y Router Cisco 2811

![MicrosoftTeams-image (1)](https://user-images.githubusercontent.com/78422799/192421046-4d32dbd9-7267-478c-a8cf-7734876e6df5.png)


## 2: Realice la configuración básica de los switches y router CISCO de acuerdo con el procedimiento o lista de pasos propuestos en las lecturas recomendadas. Asigne manualmente a cada una de las interfaces de red las direcciones IP mostradas en la Tabla 1 (Donde X es su número de grupo de trabajo. Revisar la sección de Anexo). Considere el módulo 0 para las interfaces FastEthernet de los switches.    
     Se configuro cada uno de los pc con cada una de las ip, mascara de sub red y default gateway dadas 
     en la tabla 

![MicrosoftTeams-image (2)](https://user-images.githubusercontent.com/78422799/192421114-3f5489d3-0b61-4357-8b18-95672b896cc2.png)


## 3: Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
     se uso el comando ipconfig en un pc con el fin de mirar que ip quedo configurada en la pc 

![WhatsApp Image 2022-09-26 at 22 07 55](https://user-images.githubusercontent.com/78422799/192422737-91b3987c-8f33-48ce-84d4-048ad573605a.jpeg)



## 4: Cree y configure las VLANs de acuerdo con el procedimiento desarrollado en clase y según la asignación de VLAN mostrada en la Tabla 2.

![WhatsApp Image 2022-09-26 at 22 05 09](https://user-images.githubusercontent.com/78422799/192422365-e62c75de-ab27-4081-aae9-4e388effeb6e.jpeg)


## 5: Verifique que se hayan creado y configurado correctamente las VLANs. ¿Qué comando CISCO debe utilizar? Capture la verificación realizada.
      Comando en
      Comando CONF T
      Comando #vlan 10 para crear la vlan 10
      Comando #name para asignar el nombre
      Comando #vlan 20 para crear la vlan 10
      Comando #vlan 30 para crear la vlan 10
      Comando #inter
      Comando #switchport mode acces
      Comando #ex
## 6: Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.
      Comando conf T
      Comando interdf0.6
      Comando switchport mode acces 
      Comando #switchport mode acces + numero de la VLAN
      Con todos los puertos seleccionados con el fin de crear conectividad con los pcs de la misma VLAN

      Para poder verificar la conectividad entre VLANS se mandaban mensajes entre PCs pertenecientes al 
      misma VLAN con el fin de poder verificar la conectividad

![WhatsApp Image 2022-09-26 at 22 20 18](https://user-images.githubusercontent.com/78422799/192424440-2e09e341-7705-4dfe-a2c9-ef1d7c8ef7a1.jpeg)


## 7: Si en el punto 6 encuentra problema(s) de conectividad, proponga y configure una solución al problema(s) identificado(s). Realice nuevamente las pruebas de conectividad para verificar su configuración. Capture la verificación realizada.
    No hubo problema 👍
![5f376d94395b8](https://user-images.githubusercontent.com/78422799/192424526-f272dbb6-9aab-4ef8-93c1-f28b3bd197ea.jpeg)


## 8: Verifique que el protocolo STP esté configurado. ¿Qué comando CISCO debe utilizar? ¿Cuál Switch fue asignado como puente raíz? ¿Por qué? Capture la verificación realizada.
    se uso el comando mostrado en pantalla 

    Fue seleccionado el Switch 0 (2), ya que este es el que esta comunicando el switch 0 y el switch 0(1)
   
![WhatsApp Image 2022-09-26 at 22 04 00](https://user-images.githubusercontent.com/78422799/192422302-4f3a9755-530e-498d-a6cd-750747a78cf0.jpeg)


## 9: Verifique que sea posible hacer Telnet desde un PC a los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.
![31248309](https://user-images.githubusercontent.com/78422799/192424788-5f6f4671-46fc-4148-916a-4fb62a467850.jpg)


    
## 10: Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador de Cisco Packet Tracer (vista simulación).

![WhatsApp Image 2022-09-26 at 22 30 26](https://user-images.githubusercontent.com/78422799/192425431-10aa14d7-98bf-46de-96f0-cb1db40fab83.jpeg)
![WhatsApp Image 2022-09-26 at 22 30 26 (1)](https://user-images.githubusercontent.com/78422799/192425440-94bd77be-0b01-4d84-8be9-fa598eaacd05.jpeg)

      Aqui se ve como las conexiones entre PCs entre las mismas VLANS se ve una conexión y entre PCs con diferentes VLANS se ve como no hay comunicación

