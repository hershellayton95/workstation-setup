# workstation-setup

Automazione della workstation **Arch Linux** tramite `ansible-pull`, progettata per avere dipendenze minime e nessuna collection esterna non necessaria.

## Caratteristiche principali

- **Zero dipendenze da Ansible Galaxy per AUR:** il ruolo `aur` usa direttamente `yay` e `pacman` con una regola `sudoers` temporanea (`block`/`always`) rimossa subito dopo l'installazione.
- **Esecuzione automatica via systemd:** `ansible-pull.timer` giornaliero (`Persistent=true`) con retry automatici e scrittura di un flag `/var/lib/ansible-pull/failed` in caso di errore.
- **Sicuro su rolling release:** i task garantiscono la presenza dei pacchetti (`state: present`) ma **non** eseguono aggiornamenti automatici di sistema (`pacman -Syu` / `yay` restano manuali).
- **Integrazione con `chezmoi`:** rileva eventuale drift dei dotfile e lo espone tramite banner nel terminale.

## Prerequisiti

Su una macchina Arch Linux pulita bastano i pacchetti di sistema:

```bash
sudo pacman -S --needed ansible git
```

> **Nota:** installa sempre `ansible` da `pacman` (`/usr/bin/ansible-pull`), non tramite `pip` o `asdf`, perché sia `sudo` sia `systemd` usano il `PATH` di sistema.

## Bootstrap da zero

```bash
sudo ansible-pull \
  -U https://github.com/hershellayton95/workstation-setup.git \
  -C main \
  -d /var/lib/ansible-pull/workstation-setup \
  -e "target_user=filippo enable_docker_service=true enable_ansible_timer=true"
```

Il comando clona il repository in `/var/lib/ansible-pull/workstation-setup`, configura il sistema e attiva `ansible-pull.timer`.

## Comandi utili

- **Esecuzione manuale del servizio:**
  ```bash
  sudo systemctl start ansible-pull.service
  journalctl -u ansible-pull.service -f
  ```
- **Stato del timer:**
  ```bash
  systemctl list-timers ansible-pull.timer
  ```
- **Esecuzione locale di un singolo ruolo (es. `aur` o `timer`):**
  ```bash
  ansible-playbook local.yml --tags aur --ask-become-pass
  ```