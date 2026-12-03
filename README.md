# Palier 1 – INSTALLATION ISO SUR VMWARE ESXI & SCHEMA RESEAU SIMPLE

# Français
Pour installer Ubuntu Server avec une interface graphique (GUI), vous devez d'abord installer le système de base via l'ISO standard, puis exécuter la commande sudo apt update && sudo apt install ubuntu-desktop pour installer l'environnement GNOME par défaut, ou opter pour une version plus légère avec tasksel (comme lubuntu-desktop ou xfce4). Pour une connexion fluide à Google Workspace, l'environnement de bureau GNOME est le plus recommandé car il intègre nativement la gestion des « Comptes en ligne » (Online Accounts) dans ses paramètres, permettant de synchroniser facilement Google Drive, Agenda et les e-mails directement avec le gestionnaire de fichiers et les applications locales sans configuration complexe.

# **English:**

To install Ubuntu Server with a graphical interface (GUI), you must first install the base system using the standard ISO, then run the command `sudo apt update && sudo apt install ubuntu-desktop` to install the default GNOME environment, or opt for a lighter version with tasksel (such as lubuntu-desktop or xfce4). For seamless Google Workspace integration, the GNOME desktop environment is most recommended as it natively integrates "Online Accounts" management in its settings, allowing easy synchronization of Google Drive, Calendar, and emails directly with the file manager and local applications without complex configuration.

---

# **Español:**

Para instalar Ubuntu Server con una interfaz gráfica (GUI), primero debe instalar el sistema base mediante la ISO estándar, luego ejecutar el comando `sudo apt update && sudo apt install ubuntu-desktop` para instalar el entorno GNOME predeterminado, u optar por una versión más ligera con tasksel (como lubuntu-desktop o xfce4). Para una integración fluida con Google Workspace, el entorno de escritorio GNOME es el más recomendado ya que integra nativamente la gestión de "Cuentas en línea" en su configuración, permitiendo sincronizar fácilmente Google Drive, Calendario y correos electrónicos directamente con el gestor de archivos y las aplicaciones locales sin configuración compleja.

---
Voici la comparaison directe entre l'architecture envisagée (VMware ESXi + Ubuntu Server) et la solution Linux Terminal Server Project (LTSP) pour votre projet étudiant :
Critère
VMware ESXi + Ubuntu Server (Bureaux Distants / VDI)
Linux Terminal Server Project (LTSP)
Concept Central
Chaque étudiant se connecte à sa propre machine virtuelle (VM) indépendante hébergée sur l'hyperviseur ESXi.
Les postes légers démarrent directement via le réseau (netboot) à partir d'une image système unique partagée sur le serveur.
Gestion des Ressources
Lourde. ESXi doit allouer des ressources fixes (CPU, RAM, Disque) par VM, ce qui limite le nombre d'étudiants simultanés sur du matériel réemployé.
Très optimisée. Le serveur centralise l'authentification et le stockage, mais les clients légers peuvent utiliser leur propre processeur/RAM pour exécuter les tâches (si besoin).
Maintenance & Mises à jour
Complexe. Il faut gérer, cloner, sécuriser et mettre à jour de multiples machines virtuelles Linux ou configurer un template VDI lourd.
Ultra-simple. Il suffit de maintenir et de mettre à jour une seule image système maître sur le serveur pour que tous les postes légers en profitent instantanément.
Adaptabilité aux Examens
Excellente. Facile d'isoler complètement le réseau d'une VM spécifique ou de figer son état pour un examen.
Bonne. L'image réseau est en lecture seule (via squashfs/overlayfs), ce qui garantit qu'un étudiant retrouve un environnement propre à chaque redémarrage.
Dépendance Réseau
Moyenne. Nécessite une bonne connexion réseau (RDP/VNC/SSH) pour l'affichage fluide du bureau distant.
Critique. Si le réseau local ou le serveur LTSP tombe en panne, aucun poste léger ne peut démarrer ou fonctionner.

# Palier 1(bis) – Résumé du Projet (Livrable)

# Sur l’hyperviseur :

```bash
#!/bin/bash
# Liste des étudiants à inscrire (Format: "prenom.nom")
ETUDIANTS=("jean.dupont" "marie.curie" "lucas.martin")

# Mot de passe temporaire par défaut
PASSWORD_PAR_DEFAUT="Changement2026!"

for ETUDIANT in "${ETUDIANTS[@]}"; do
    # Vérifier si l'utilisateur existe déjà
    if id "$ETUDIANT" &>/dev/null; then
        echo "L'étudiant $ETUDIANT existe déjà."
    else
        # Création de l'utilisateur avec son dossier personnel et le shell bash
        sudo useradd -m -s /bin/bash "$ETUDIANT"
        
        # Attribution du mot de passe par défaut (l'étudiant devra le changer)
        echo "ETUDIANT:PASSWORD_PAR_DEFAUT" | sudo chpasswd
        
        # Optionnel : Forcer le changement de mot de passe à la première connexion
        sudo chage -d 0 "$ETUDIANT"
        
        # Création d'un dossier de rendu de TP spécifique dans son espace
        sudo mkdir /home/$ETUDIANT/tp_rendus
        sudo chown -R ETUDIANT:ETUDIANT /home/$ETUDIANT/tp_rendus
        
        echo "Compte créé avec succès pour : $ETUDIANT"
    fi
done
```

<img width="440" height="303" alt="image" src="https://github.com/user-attachments/assets/1a0bff6e-3717-417f-9b38-008b141117dc" />

---
<img width="299" height="69" alt="image" src="https://github.com/user-attachments/assets/d5f9a927-b78f-4b3c-929b-9bfb07c4b129" />

---
<img width="445" height="55" alt="image" src="https://github.com/user-attachments/assets/7c223a58-3c03-4ec7-8a52-ff17970b7267" />  

---
<img width="343" height="22" alt="image" src="https://github.com/user-attachments/assets/1b7dfa45-1bfe-469e-bda0-cf6470723ca0" />

---
<img width="275" height="31" alt="image" src="https://github.com/user-attachments/assets/d2f91283-cc9b-494b-b465-8f8a5f3e2c92" />

<img width="275" height="31" alt="image" src="https://github.com/user-attachments/assets/1e975d95-b8ab-4f09-bbb5-baebbbc97d85" />
