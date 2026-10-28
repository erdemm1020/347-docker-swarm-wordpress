# 347-docker-swarm-wordpress

Projet P_DevOps 347 à l'ETML : déployer un WordPress avec Docker Swarm sur 3 VM (1 manager et 2 workers). Tout est fait en ligne de commande.

Le site est accessible sur **http://www.my-wordpress.ch** et Swarmpit sur **http://192.168.139.187:888**.

## Sommaire

1. [Architecture](#architecture)
2. [Fichiers du repo](#fichiers-du-repo)
3. [Installation](#installation)
4. [Vérifier que tout marche](#vérifier-que-tout-marche)
5. [Test de panne d'un worker](#test-de-panne-dun-worker)
6. [Tout supprimer](#tout-supprimer)
7. [Problèmes rencontrés](#problèmes-rencontrés)
8. [Limites](#limites)
9. [Utilisation de l'IA](#utilisation-de-lia)

## Architecture

Mes VM :

| VM | Rôle | IP |
|---|---|---|
| swarm-manager | manager + mariadb + serveur nfs + swarmpit | 192.168.139.187 |
| swarm-worker1 | worker | 192.168.139.168 |
| swarm-worker2 | worker | 192.168.139.11 |

Les IP peuvent changer selon la machine, on les trouve avec `hostname -I`.

Pourquoi j'ai fait comme ça :
- 3 services séparés (nginx, wordpress, mariadb), chacun peut avoir son nombre de répliques
- 2 réseaux : nginx ne peut pas parler directement à la base
- les mots de passe sont dans des secrets docker et pas dans le compose
- le code wordpress est en nfs, donc toutes les répliques voient les mêmes fichiers et les images uploadées
- swarm fait le load balancing tout seul entre les répliques

Images utilisées : `mariadb:12.0.1-rc`, `wordpress:6.8.2-fpm-alpine`, `nginx:1.28.0-alpine3.21`

## Fichiers du repo

- `docker-compose.yml` : la stack wordpress (db, wordpress, nginx), commentée
- `nginx.conf` : config de nginx
- `swarmpit/docker-compose.yml` : la stack swarmpit
- `README.md` : cette doc

## Installation

### 1. Installer Docker (sur les 3 VM)

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo systemctl enable --now docker
# pour utiliser docker sans sudo (se reconnecter après)
sudo usermod -aG docker $USER
```

### 2. Créer le swarm

Sur le manager :

```bash
hostname -I   # pour voir l'ip
sudo docker swarm init --advertise-addr 192.168.139.187
# affiche la commande pour ajouter un worker
sudo docker swarm join-token worker
```

Sur worker1 et worker2 (avec le token affiché) :

```bash
sudo docker swarm join --token <TOKEN> 192.168.139.187:2377
```

Vérifier sur le manager, les 3 noeuds doivent être en `Ready` :

```bash
sudo docker node ls
```

### 3. Partage NFS pour le code WordPress

Il faut que `/var/www/html` soit le même sur tous les noeuds, sinon une image uploadée sur une réplique n'existe pas sur les autres. J'ai mis le serveur NFS sur le manager.

Sur le manager :

```bash
sudo apt update && sudo apt install -y nfs-kernel-server
sudo mkdir -p /srv/nfs/wp_code
# 82 = www-data dans les images alpine
sudo chown -R 82:82 /srv/nfs/wp_code
sudo chmod -R 775 /srv/nfs/wp_code
echo "/srv/nfs/wp_code 192.168.139.0/24(rw,sync,no_subtree_check,no_root_squash)" | sudo tee /etc/exports
sudo exportfs -ra
sudo systemctl enable --now nfs-kernel-server
sudo exportfs -v
```

Sur les 2 workers :

```bash
sudo apt update && sudo apt install -y nfs-common
# doit afficher /srv/nfs/wp_code
showmount -e 192.168.139.187
```

Attention : dans le `docker-compose.yml`, `addr=` doit être l'ip du manager.

### 4. Label, secrets et config (sur le manager)

```bash
cd ~/347-docker-swarm-wordpress

# mariadb ira toujours sur le manager
sudo docker node update --label-add db=true swarm-manager

# mots de passe (printf pour pas avoir de retour à la ligne)
printf '%s' 'MonMotDePasseRoot' | sudo docker secret create db_root_password -
printf '%s' 'MonMotDePasseWp'   | sudo docker secret create db_wp_password -

# config nginx
sudo docker config create nginx_conf nginx.conf
```

On ne peut pas modifier un secret ou une config. Il faut supprimer la stack, faire `docker secret rm` ou `docker config rm`, puis recréer.

### 5. Déployer la stack

```bash
sudo docker stack deploy --detach=false -c docker-compose.yml wp_stack
sudo docker stack services wp_stack
```

On doit avoir `db 1/1`, `wordpress 3/3` et `nginx 2/2`. Les fichiers wordpress apparaissent dans `/srv/nfs/wp_code`.

### 6. Nom de domaine

Ajouter cette ligne dans le fichier hosts du PC :
- Windows (bloc-notes en admin) : `C:\Windows\System32\drivers\etc\hosts`
- Mac / Linux : `/etc/hosts`

```
192.168.139.187   www.my-wordpress.ch
```

Sur Windows, faire ensuite `ipconfig /flushdns`. Après on va sur http://www.my-wordpress.ch et on fait l'installation de WordPress.

### 7. Swarmpit

```bash
sudo docker network create --driver overlay swarmpit_net
sudo docker stack deploy --detach=false -c swarmpit/docker-compose.yml swarmpit
```

Aller sur http://192.168.139.187:888. La première fois, on crée le compte admin.

## Vérifier que tout marche

```bash
sudo docker node ls                          # 3 noeuds Ready
sudo docker stack services wp_stack          # répliques
sudo docker stack ps wp_stack                # sur quel noeud tourne quoi
sudo docker service logs wp_stack_db --tail 20
sudo docker service logs wp_stack_wordpress --tail 20
sudo docker service logs wp_stack_nginx --tail 20
sudo docker secret ls
sudo docker config ls
sudo docker volume inspect wp_stack_wp_code_nfs   # doit montrer type nfs
curl -I http://www.my-wordpress.ch
```

Pour changer le nombre de répliques :

```bash
sudo docker service scale wp_stack_wordpress=6
sudo docker service scale wp_stack_wordpress=3
```

## Test de panne d'un worker

Sur le PC, on lance une requête par seconde sur le site :

```bash
while true; do curl -s -o /dev/null -w "%{http_code}\n" http://www.my-wordpress.ch; sleep 1; done
```

Ensuite on éteint un worker (ou `orb stop swarm-worker1` avec OrbStack), et on regarde sur le manager :

```bash
sudo docker node ls                         # le worker passe en Down
sudo docker service ps wp_stack_wordpress   # les répliques sont recréées sur les autres noeuds
```

Le site continue de répondre 200. Dans mon test, sur 75 requêtes une seule a échoué, juste au moment où j'ai coupé.

Quand le worker est rallumé, swarm ne redistribue pas tout seul les répliques, donc on force :

```bash
sudo docker service update --force wp_stack_wordpress
sudo docker service update --force wp_stack_nginx
```

Sauvegarde de la base :

```bash
sudo docker run --rm -v wp_stack_db_data_v12:/data -v "$PWD":/backup alpine \
  tar czf /backup/db_backup_$(date +%F).tar.gz -C /data .
```

## Tout supprimer

Sur le manager :

```bash
sudo docker stack rm wp_stack
sudo docker stack rm swarmpit

# attendre que les réseaux soient supprimés
while sudo docker network ls --format '{{.Name}}' | grep -qE '^(wp_stack|swarmpit)_'; do sleep 2; done

sudo docker volume rm wp_stack_db_data_v12 wp_stack_wp_code_nfs
sudo docker volume rm swarmpit_db_data swarmpit_influx_data
sudo docker secret rm db_root_password db_wp_password
sudo docker config rm nginx_conf
sudo docker network rm swarmpit_net

# vider le partage nfs
sudo rm -rf /srv/nfs/wp_code/*
```

Sur chaque worker (les volumes sont créés sur chaque noeud) :

```bash
sudo docker volume rm wp_stack_wp_code_nfs
sudo docker volume rm swarmpit_db_data swarmpit_influx_data 2>/dev/null
```

Pour supprimer complètement le swarm :

```bash
sudo docker swarm leave           # sur les workers
sudo docker swarm leave --force   # sur le manager
```

## Problèmes rencontrés

- `mariadb:12.0.1` n'existe pas sur Docker Hub (erreur "not found"). Le bon tag est `12.0.1-rc`.
- Avec `restart_policy: on-failure`, les conteneurs ne redémarraient pas après l'arrêt des VM, parce qu'ils s'arrêtaient avec le code 0. J'ai mis `condition: any`.
- Je m'étais trompé d'ip pour le nfs : j'avais mis celle de worker2 au lieu du manager.
- Le volume wordpress avait déjà été créé sans nfs, et docker réutilise un volume qui existe déjà. J'ai donc mis un nouveau nom de volume.
- Les secrets créés avec `echo` avaient un retour à la ligne, maintenant j'utilise `printf`.

## Limites

- Si un worker tombe, le site continue.
- Si le manager tombe, le site s'arrête, parce que la base, le nfs et la gestion du swarm sont dessus. 

## Utilisation de l'IA

J'ai utilisé une IA (Claude) pour m'aider à trouver les erreurs dans mon déploiement et pour la rédaction de la doc. Et un moment j'ai du m'aider de l'IA pour configurer la connexion par SSH de mes VM avec NetBird, car je ne savais pas encore comment je pouvais avec 3 vm sous linux sur mon mac, puis après avoir trouvé la solutions j'ai abandonné cela et me suis pris sérieusement sur mon ordi perso.
