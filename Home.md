Welcome to the Wiki of installation and configuration of KMS-Server!

## Index

1. Introduction [here](https://github.com/rafaeljimenez85/kmsServer/wiki/1.-Introducci%C3%B3n#1-introduction-eng)  
2. Understanding KMS [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS)  
   2.1. Minimum Computer Requirements [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#21-minimum-computer-requirements)  
    2.2. KMS Activation Thresholds [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#22-kms-activation-thresholds)  
    2.3. Activation Count Cache [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#23-activation-count-cache)  
    2.4. How KMS Works [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#24-how-kms-works)  
    2.5. Publication of the KMS Service [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#25-publication-of-the-kms-service)  
    2.6. Client Discovery of the KMS Service [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#26-client-discovery-of-the-kms-service)  
    2.7. Activating the First KMS Host [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#27-activating-the-first-kms-host)  
    2.8. Activating Subsequent KMS Hosts [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#28-activating-subsequent-kms-hosts)  
    2.9. Upgrading Existing KMS Hosts [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#29-upgrading-existing-kms-hosts)  
    2.10. Planning KMS Clients [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#210-planning-kms-clients)  
    2.11. Activating as a Standard User [here](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#211-activating-as-a-standard-user)  
3. Installation of KMS Server [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#31-installation-of-kms-server-on-ubuntu-server-1604)  
    3.1. Installation of KMS Server on Ubuntu Server 16.04 [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#31-installation-of-kms-server-on-ubuntu-server-1604)  
    	3.1.1 Laboratory prerequisites [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#311-laboratory-prerequisites)  
    	3.1.2 Installing VMware Workstation 14 [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#312-installing-vmware-workstation-14)  
    	3.1.3. Installing the OS in VMware [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#313-installing-the-os-in-vmware)  
    	3.1.4 Post-Installation Steps [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#314-post-installation-steps)  
    	3.1.5 KMS server installation steps [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#315-kms-server-installation-steps)  
    	3.1.6. Status, stop and start commands [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#316-status-stop-and-start-commands)  
    	3.1.7 Video tutorial (Ubuntu 16.04) [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#317-video-tutorial-ubuntu-1604)  
	3.2. Installation of the KMS Server emulator on the router with OpenWrt [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#32-installation-of-the-kms-server-emulator-on-the-router-with-openwrt)  
		3.2.1 Prerequisites of the Laboratory [here](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#321-prerequisites-of-the-laboratory)  
4. Validar licencias de windows contra el servidor KMS [here](https://github.com/rafaeljimenez85/kmsServer/wiki/4.-Validar-licencias-de-windows-contra-el-servidor-KMS) 
5. Licencias por volumen para Servidores KMS [here](https://github.com/rafaeljimenez85/kmsServer/wiki/5.-Licencias-por-volumen-para-Servidores-KMS) 


***
Bienvenido a la Wiki de instalacion y configuracion de KMS-Server!


## Indice

[1. Introducción](https://github.com/rafaeljimenez85/kmsServer/wiki/1.-Introducci%C3%B3n#1-introducci%C3%B3n-esp)  

[2. Entendiendo KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#2-entendiendo-kms)  
    [2.1. Requisitos mínimos del equipo](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#21-requisitos-m%C3%ADnimos-del-equipo)  
    [2.2. Umbrales de activación KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#22-umbrales-de-activaci%C3%B3n-kms)  
    [2.3. Caché del conteo de activación](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#23-cach%C3%A9-del-conteo-de-activaci%C3%B3n)  
    [2.4. Cómo funciona KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#24-c%C3%B3mo-funciona-kms)  
    [2.5. Publicación del Servicio KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#25-publicaci%C3%B3n-del-servicio-kms)  
    [2.6. Descubrimiento del cliente del servicio KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#26-descubrimiento-del-cliente-del-servicio-kms)  
    [2.7. Activando el primer host KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#27-activando-el-primer-host-kms)  
    [2.8. Activando hosts KMS subsiguientes](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#28-activando-hosts-kms-subsiguientes)  
    [2.9. Actualización de hosts KMS existentes](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#29-actualizaci%C3%B3n-de-hosts-kms-existentes)  
    [2.10. Planeación de clientes KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#210-planeaci%C3%B3n-de-clientes-kms)  
    [2.11. Activar como usuario estándar](https://github.com/rafaeljimenez85/kmsServer/wiki/2.-Entendiendo-KMS#211-activar-como-usuario-est%C3%A1ndar)  

[3. Instalación de Servidor KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#31-instalaci%C3%B3n-de-servidor-kms-en-ubuntu-server-1604)  
    [3.1. Installation of KMS Server on Ubuntu Server 16.04](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#31-instalaci%C3%B3n-de-servidor-kms-en-ubuntu-server-1604)  
    	[3.1.1 Prerrequisitos del Laboratorio](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#311-prerrequisitos-del-laboratorio)  
    	[3.1.2 Instalación de VMware Workstation 14](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#312-instalaci%C3%B3n-de-vmware-workstation-14)  
    	[3.1.3. Instalacion del SO en VMware](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#313-instalacion-del-so-en-vmware)  
    	[3.1.4 Pasos Post-Instalación](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#314-pasos-post-instalaci%C3%B3n)  
    	[3.1.5 Pasos de instalación del servidor KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#315-pasos-de-instalaci%C3%B3n-del-servidor-kms)  
    	[3.1.6. Comandos de status, parada y arranque](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#316-comandos-de-status-parada-y-arranque)  
    	[3.1.7 Video tutorial (Ubuntu 16.04)](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#317-video-tutorial-ubuntu-1604-1)  
	[3.2. Instalacion del emulador de Servidor KMS en roouter con OpenWrt](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#32-instalacion-del-emulador-de-servidor-kms-en-roouter-con-openwrt)  
		[3.2.1 Prerrequisitos del Laboratorio](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS#321-prerrequisitos-del-laboratorio)  

[3. Instalación de Servidor KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/3.-Instalaci%C3%B3n-de-Servidor-KMS)  

[4. Validar licencias de windows contra el servidor KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/4.-Validar-licencias-de-windows-contra-el-servidor-KMS)  

[5. Licencias por volumen para Servidores KMS](https://github.com/rafaeljimenez85/kmsServer/wiki/5.-Licencias-por-volumen-para-Servidores-KMS)  