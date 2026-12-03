# Français
Pour installer Ubuntu Server avec une interface graphique (GUI), vous devez d'abord installer le système de base via l'ISO standard, puis exécuter la commande `sudo apt update && sudo apt install ubuntu-desktop` pour installer l'environnement GNOME par défaut, ou opter pour une version plus légère avec tasksel (comme lubuntu-desktop ou xfce4). Pour une connexion fluide à Google Workspace, l'environnement de bureau GNOME est le plus recommandé car il intègre nativement la gestion des « Comptes en ligne » (Online Accounts) dans ses paramètres, permettant de synchroniser facilement Google Drive, Agenda et les e-mails directement avec le gestionnaire de fichiers et les applications locales sans configuration complexe.

# **English:**

To install Ubuntu Server with a graphical interface (GUI), you must first install the base system using the standard ISO, then run the command `sudo apt update && sudo apt install ubuntu-desktop` to install the default GNOME environment, or opt for a lighter version with tasksel (such as lubuntu-desktop or xfce4). For seamless Google Workspace integration, the GNOME desktop environment is most recommended as it natively integrates "Online Accounts" management in its settings, allowing easy synchronization of Google Drive, Calendar, and emails directly with the file manager and local applications without complex configuration.

---

# **Español:**

Para instalar Ubuntu Server con una interfaz gráfica (GUI), primero debe instalar el sistema base mediante la ISO estándar, luego ejecutar el comando `sudo apt update && sudo apt install ubuntu-desktop` para instalar el entorno GNOME predeterminado, u optar por una versión más ligera con tasksel (como lubuntu-desktop o xfce4). Para una integración fluida con Google Workspace, el entorno de escritorio GNOME es el más recomendado ya que integra nativamente la gestión de "Cuentas en línea" en su configuración, permitiendo sincronizar fácilmente Google Drive, Calendario y correos electrónicos directamente con el gestor de archivos y las aplicaciones locales sin configuración compleja.

---


# Français

Ce projet formalise le déploiement d'une plateforme de bureaux distants sécurisée sur un serveur Linux centralisé (via un hyperviseur comme Proxmox ou KVM), destinée à fournir un environnement d'apprentissage homogène et jetable pour les étudiants. Une machine virtuelle Ubuntu Server y est configurée avec l'environnement de bureau léger XFCE et le serveur xrdp, optimisant l'usage des ressources physiques. Les étudiants s'y connectent en toute simplicité depuis des clients légers du réseau de l'école via le protocole standard RDP, garantissant un accès fluide, isolé et standardisé à leurs sessions de TP et d'examens.

# **English:**

This project formalizes the deployment of a secure remote desktop platform on a centralized Linux server (via a hypervisor such as Proxmox or KVM), designed to provide a homogeneous and disposable learning environment for students. An Ubuntu Server virtual machine is configured with the lightweight XFCE desktop environment and the xrdp server, optimizing physical resource usage. Students connect to it seamlessly from thin clients on the school network via the standard RDP protocol, ensuring fluid, isolated, and standardized access to their lab and exam sessions.

---

# **Español:**

Este proyecto formaliza el despliegue de una plataforma segura de escritorios remotos en un servidor Linux centralizado (mediante un hipervisor como Proxmox o KVM), destinada a proporcionar un entorno de aprendizaje homogéneo y desechable para los estudiantes. Una máquina virtual Ubuntu Server se configura con el entorno de escritorio ligero XFCE y el servidor xrdp, optimizando el uso de los recursos físicos. Los estudiantes se conectan a ella sin dificultad desde clientes ligeros de la red escolar mediante el protocolo RDP estándar, garantizando un acceso fluido, aislado y estandarizado a sus sesiones de prácticas y exámenes.