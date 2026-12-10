# IT-Portfolio: Microsoft 365, Intune & Azure

Microsoft-zertifizierte Endpoint- und Cloud-Administratorin (**MD-102**, **AZ-104**) mit abgeschlossenem Studium in Software Engineering (B.Sc., ZAB-anerkannt).  
In diesem Repository dokumentiere ich praxisnahe Laborprojekte mit Fokus auf **Modern Workplace, Cloud-Infrastruktur und IT-Sicherheit (Least Privilege)**.

## Projekte

### 1. Endpoint Privilege Management (EPM) in Microsoft Intune
- **Ziel:** Sichere Softwareinstallation für Standardbenutzer ohne permanente lokale Admin-Rechte.
- **Schwerpunkte:** Least Privilege, Elevation-Policies mit SHA-256-Hash, Business Justification, zentrales Auditing.
- **Technologien:** Microsoft Intune (EPM), Microsoft Entra ID, Windows 11, VMware, PowerShell.
- **Dokumentation:** [Zum Projekt](Project-1-Intune-EPM) 

### 2. Azure Storage Security & Kostenoptimierung
- **Ziel:** Mehrstufige Absicherung und Kostenoptimierung eines georedundanten Azure-Speicherkontos.
- **Schwerpunkte:** RA-GRS, Lifecycle-Management, Azure RBAC, Immutable Storage (WORM), temporäre HTTPS-SAS-Tokens, VNet Service Endpoints.
- **Technologien:** Microsoft Azure, Azure Storage, Azure RBAC, Virtual Network, Azure CLI.
- **Dokumentation:** [Zum Projekt](Project-2-Azure-Storage) 

### 3. Microsoft 365 Basis-Absicherung & User Offboarding
- **Ziel:** Basis-Absicherung eines M365-Tenants (Conditional Access, App-Kontrolle) sowie ein standardisierter Offboarding-Prozess.
- **Schwerpunkte:** Block Legacy Authentication (Entra ID), Sperrung von Third-Party Apps (DSGVO), Kontosperrung, Shared Mailbox & Delegierung (Exchange Online), Lizenzfreigabe.
- **Technologien:** Microsoft 365 Admin Center, Microsoft Entra ID, Exchange Online, Microsoft Teams.
- **Dokumentation:** [Zum Projekt](./Projekt-3-M365-Offboarding)

### Weiteres Projekt (separates Repository)
- **[SecurePass – Passwortmanager (Bachelorarbeit, 06/2025)](https://github.com/Anastasiia-Leva/SecurePass):** Webanwendung mit Fokus auf IT-Sicherheit (2FA via E-Mail-OTP, Google OAuth 2.0, Scrypt-Hashing, AES-256-Verschlüsselung).

## Technische Schwerpunkte
- **Modern Workplace & IAM:** Microsoft Intune, Microsoft Entra ID, Conditional Access, Exchange Online (Grundlagen), Azure RBAC, Zero Trust
- **Cloud & Netzwerk:** Azure-Infrastruktur (Storage, VNet, NSG, Policy, Monitor), TCP/IP, DNS, VPN, VMware
- **Automatisierung & Tools (Grundkenntnisse):** PowerShell, Azure CLI, Bicep/ARM, Git/GitHub
