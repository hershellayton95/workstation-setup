# workstation-setup

Automazione della workstation **Arch Linux** tramite `ansible-pull`, progettata per avere dipendenze minime e nessuna collection esterna non necessaria.

## Caratteristiche principali

- **Zero dipendenze da Ansible Galaxy per AUR:** il ruolo `aur` usa direttamente `yay` e `pacman` con una regola `sudoers` temporanea (`block`/`always`) rimossa subito dopo l'installazione.
- **Esecuzione automatica via systemd:** `ansible-pull.timer` giornaliero (`Persistent=true`) con retry automatici e scrittura di un flag `/var/lib/ansible-pull/failed` in caso di errore.
- **Sicuro su rolling release:** i task garantiscono la presenza dei pacchetti (`state: present`) ma **non** eseguono aggiornamenti automatici di sistema (`pacman -Syu` / `yay` restano manuali).
- **Integrazione con `chezmoi`:** inizializza la configurazione se assente, installa la chiave `age` dalla vault e rileva eventuale drift dei dotfile esposto tramite banner nel terminale.

## Prerequisiti

Su una macchina Arch Linux pulita bastano i pacchetti di sistema:

```bash
sudo pacman -S --needed ansible git
```

> **Nota:** installa sempre `ansible` da `pacman` (`/usr/bin/ansible-pull`), non tramite `pip` o `asdf`, perché sia `sudo` sia `systemd` usano il `PATH` di sistema.

### Segreti e Ansible Vault

La chiave privata `age` di `chezmoi` è salvata come variabile `vault_chezmoi_age_key` in `vars/vault.yml`, cifrato con Ansible Vault e caricato esplicitamente dal playbook con `include_vars`.

La password della vault deve trovarsi nel file locale `~/.config/ansible/vault-pass` (permessi `0600`), non tracciato da Git; è usata sia per l'esecuzione manuale sia dal servizio `ansible-pull`.

```bash
mkdir -p ~/.config/ansible
nano ~/.config/ansible/vault-pass
chmod 600 ~/.config/ansible/vault-pass
```

Per modificare il file cifrato:

```bash
ansible-vault edit vars/vault.yml --vault-password-file ~/.config/ansible/vault-pass
```

## Bootstrap da zero

Prima di avviare il bootstrap crea `~/.config/ansible/vault-pass` con la password della vault:

```bash
sudo ansible-pull \
  -U https://github.com/hershellayton95/workstation-setup.git \
  -C main \
  -d /var/lib/ansible-pull/workstation-setup \
  --full \
  --vault-password-file /home/filippo/.config/ansible/vault-pass \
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