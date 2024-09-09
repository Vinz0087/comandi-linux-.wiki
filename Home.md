Ecco una lista aggiornata dei comandi principali da sistemista Linux, con alcuni esempi per ciascun comando:

### File e Directory

| Comando     | Descrizione                                         | Opzioni Principali                       | Esempi                                     |
|-------------|-----------------------------------------------------|------------------------------------------|--------------------------------------------|
| `ls`        | Elenca i file e le directory                        | `-l` (dettagliato), `-a` (tutti, inclusi nascosti) | `ls -l` (dettagliato), `ls -a` (tutti)     |
| `ll`        | Elenca i file e le directory in formato dettagliato | -                                        | `ll` (equivalente a `ls -l`)               |
| `ls -lart`  | Elenca i file e le directory ordinati per data      | -                                        | `ls -lart` (ordina per data, dettagliato)  |
| `cd`        | Cambia directory                                    | -                                        | `cd /home/user` (cambia directory)         |
| `pwd`       | Mostra il percorso della directory corrente         | -                                        | `pwd` (mostra il percorso corrente)        |
| `tree`      | Visualizza la struttura delle directory in forma ad albero | -                             | `tree /home` (mostra struttura ad albero) |
| `stat`      | Mostra informazioni dettagliate su file e directory | -                                        | `stat file.txt` (dettagli su `file.txt`)   |
| `cp`        | Copia file o directory                              | `-r` (ricorsivo), `-i` (interattivo)     | `cp -r dir1 dir2` (copia ricorsiva)        |
| `mv`        | Sposta o rinomina file o directory                  | `-i` (interattivo), `-v` (verbose)       | `mv file1.txt file2.txt` (rinomina file)  |
| `rm`        | Rimuove file o directory                            | `-r` (ricorsivo), `-f` (forza)           | `rm -rf dir1` (rimuove forzatamente)       |
| `mkdir`     | Crea una nuova directory                            | `-p` (crea directory annidate)           | `mkdir -p dir1/dir2` (crea annidate)       |
| `rmdir`     | Rimuove una directory vuota                         | -                                        | `rmdir dir1` (rimuove se vuota)            |
| `find`      | Cerca file e directory                              | `-name` (per nome), `-type` (per tipo)   | `find / -name file.txt` (cerca per nome)   |
| `touch`     | Crea un nuovo file vuoto                            | -                                        | `touch file.txt` (crea file vuoto)         |
| `cat`       | Visualizza il contenuto di un file                  | -                                        | `cat file.txt` (mostra contenuto)          |
| `more`      | Visualizza il contenuto di un file una pagina alla volta | -                               | `more file.txt` (pagina per pagina)       |
| `less`      | Come `more`, ma con funzionalità aggiuntive         | -                                        | `less file.txt` (navigazione migliorata)   |
| `head`      | Mostra le prime righe di un file                    | `-n` (numero di righe)                   | `head -n 10 file.txt` (prime 10 righe)     |
| `tail`      | Mostra le ultime righe di un file                   | `-n` (numero di righe), `-f` (segue aggiornamenti) | `tail -f log.txt` (segue il log)         |
| `diff`      | Confronta file riga per riga                        | -                                        | `diff file1.txt file2.txt` (confronto)     |

### Permessi e Utenti

| Comando     | Descrizione                                         | Opzioni Principali                       | Esempi                                     |
|-------------|-----------------------------------------------------|------------------------------------------|--------------------------------------------|
| `chmod`     | Cambia i permessi di file e directory               | `-R` (ricorsivo)                         | `chmod 755 file.txt` (modifica permessi)   |
| `chown`     | Cambia il proprietario di file e directory          | `-R` (ricorsivo)                         | `chown user:group file.txt` (cambia proprietario) |
| `chgrp`     | Cambia il gruppo di file e directory                | `-R` (ricorsivo)                         | `chgrp group file.txt` (cambia gruppo)     |
| `umask`     | Imposta i permessi predefiniti per i file e le directory | -                                     | `umask 022` (imposta permessi predefiniti) |
| `id`        | Mostra l'ID dell'utente e del gruppo                | -                                        | `id` (mostra ID utente/gruppo)             |
| `sudo`      | Esegue un comando con privilegi di superutente      | -                                        | `sudo apt-get update` (esegue come superutente) |
| `su`        | Cambia utente                                       | `-` (imposta ambiente login)             | `su - user` (cambia utente)                |
| `useradd`   | Aggiunge un nuovo utente                            | `-m` (crea home), `-s` (shell)           | `useradd -m -s /bin/bash user` (aggiunge utente) |
| `userdel`   | Rimuove un utente                                   | `-r` (rimuove home)                      | `userdel -r user` (rimuove utente)         |
| `usermod`   | Modifica un utente                                  | `-aG` (aggiunge gruppo)                  | `usermod -aG sudo user` (aggiunge a sudo)  |
| `groupadd`  | Crea un nuovo gruppo                                | -                                        | `groupadd group` (crea gruppo)             |
| `groupdel`  | Rimuove un gruppo                                   | -                                        | `groupdel group` (rimuove gruppo)          |
| `passwd`    | Cambia la password dell'utente                      | -                                        | `passwd user` (cambia password utente)     |

### Processi

| Comando     | Descrizione                                         | Opzioni Principali                       | Esempi                                     |
|-------------|-----------------------------------------------------|------------------------------------------|--------------------------------------------|
| `ps`        | Mostra i processi in esecuzione                     | `-e` (tutti), `-f` (completo)            | `ps -ef` (tutti i processi, formato completo) |
| `top`       | Visualizza i processi in esecuzione in tempo reale  | -                                        | `top` (visualizzazione interattiva)        |
| `htop`      | Come `top`, ma con interfaccia interattiva          | -                                        | `htop` (interfaccia migliorata)            |
| `pstree`    | Mostra i processi in esecuzione come un albero gerarchico | -                                    | `pstree` (mostra albero processi)         |
| `watch`     | Esegue un comando periodicamente e mostra l'output  | `-n` (intervallo di tempo)               | `watch -n 1 ls` (esegue `ls` ogni secondo) |
| `kill`      | Termina un processo                                 | `-9` (forza)                             | `kill -9 PID` (termina forzatamente)       |
| `killall`   | Termina tutti i processi con un dato nome           | -                                        | `killall process_name` (termina per nome)  |
| `pkill`     | Termina processi per nome o altri attributi         | -                                        | `pkill -u user` (termina processi utente)  |
| `bg`        | Riprende un processo in background                  | -                                        | `bg %1` (riprende job 1 in background)     |
| `fg`        | Porta un processo in foreground                     | -                                        | `fg %1` (porta job 1 in foreground)        |
| `nice`      | Esegue un comando con priorità modificata           | `-n` (valore)                            | `nice -n 10 command` (esegue con priorità bassa) |
| `renice`    | Cambia la priorità di un processo in esecuzione     | -                                        | `renice 10 -p PID` (modifica priorità)     |



### Pacchetti

| Comando     | Descrizione                                         | Opzioni Principali                       | Esempi                                     |
|-------------|-----------------------------------------------------|------------------------------------------|--------------------------------------------|
| `apt-get`   | Gestisce i pacchetti (installazione, aggiornamento, rimozione) | `install`, `update`, `remove`   | `apt-get install package` (installa pacchetto) |
| `apt-cache` | Cerca pacchetti                                     | `search`, `show`                        | `apt-cache search package` (cerca pacchetto) |
| `dpkg`      | Gestisce pacchetti Debian                           | `-i` (installa), `-r` (rimuove)          | `dpkg -i package.deb` (installa pacchetto) |
| `yum`       | Gestisce i pacchetti su sistemi basati su Red Hat   | `install`, `update`, `remove`            | `yum install package` (installa pacchetto) |
| `rpm`       | Gestisce pacchetti RPM                              | `-i` (installa), `-e` (rimuove)          | `rpm -i package.rpm` (installa pacchetto)  |


### Rete

| Comando     | Descrizione                                         | Opzioni Principali                       | Esempi                                     |
|-------------|-----------------------------------------------------|------------------------------------------|--------------------------------------------|
| `ifconfig`  | Configura le interfacce di rete                     | -                                        | `ifconfig eth0 up` (attiva interfaccia)    |
| `ip`        | Mostra o configura le interfacce di rete            | `addr`, `link`, `route`                  | `ip addr show` (mostra indirizzi IP)       |
| `ping`      | Verifica la connettività di rete                    | `-c` (conteggio)                         | `ping -c 4 google.com` (pinga 4 volte)     |
| `netstat`   | Mostra le connessioni di rete                       | `-t` (TCP), `-u` (UDP), `-p` (PID)       | `netstat -tulnp` (mostra porte in ascolto) |
| `ss`        | Mostra le statistiche delle socket                  | `-t` (TCP), `-u` (UDP)                   | `ss -tunlp` (statistiche socket)           |
| `traceroute`| Mostra il percorso verso un host di rete            | -                                        | `traceroute google.com` (mostra percorso)  |
| `nslookup`  | Interroga il DNS per informazioni                   | -                                        | `nslookup google.com` (interroga DNS)      |
| `dig`       | Interroga il DNS                                    | -                                        | `dig google.com` (dettagli DNS)            |
| `hostname`  | Mostra o imposta il nome dell'host                  | `-f` (fully qualified)                   | `hostname -f` (mostra nome completo)       |
| `route`     | Mostra o modifica la tabella di routing IP          | -                                        | `route -n` (mostra tabella di routing)     |
| `scp`       | Copia file tra host in rete in modo sicuro          | `-r` (ricorsivo), `-P` (porta)           | `scp file.txt user@host:/path` (copia sicura) |
| `sftp`      | Trasferisce file tramite FTP sicuro                 | -                                        | `sftp user@host` (connessione SFTP)        |
| `curl`      | Trasferisce dati da o verso un server               | `-O` (salva file), `-L` (segue redirect) | `curl -O url` (scarica file)               |
| `wget`      | Scarica file da web                                 | `-O` (salva con nome), `-q` (quiet)      | `wget -q url` (scarica in modalità quiet)  |


### Utilità

| Comando     | Descrizione                                         | Opzioni Principali                       | Esempi                                     |
|-------------|-----------------------------------------------------|------------------------------------------|--------------------------------------------|
| `df`        | Mostra l'uso del disco                              | `-h` (leggibile)                         | `df -h` (uso disco leggibile)              |
| `du`        | Mostra l'uso dello spazio per directory             | `-h` (leggibile), `-s` (sommario)        | `du -sh *` (sommario uso spazio)           |
| `free`      | Mostra l'uso della memoria                          | `-h` (leggibile)                         | `free -h` (uso memoria leggibile)          |
| `uptime`    | Mostra da quanto tempo il sistema è attivo          | -                                        | `uptime` (tempo di attività del sistema)   |
| `dmesg`     | Mostra i messaggi del kernel                        | -                                        | `dmesg` (mostra log del kernel)            |
| `tee`       | Salva l'input in un file e lo invia anche all'output standard | -                                        | `echo "Questo è un test" \| tee file.txt` (salva e mostra testo) <br> `some_long_command \| tee log.txt` (mostra e registra l'output di un comando lungo) <br> `cat file.txt \| tee file_copy.txt \| grep "pattern"` (duplica l'output e cerca un pattern) |

