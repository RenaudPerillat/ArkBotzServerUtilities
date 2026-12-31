# Connecter Claude au DevKit d'ARK (ASA)

## Le principe

Claude Code tourne sur le même PC que le DevKit. Il écrit de petits scripts Python, et le DevKit ouvert les exécute. Claude peut ainsi lire et modifier les Blueprints, compiler, enregistrer, lancer Play et lire le journal.

Tout passe par une fonction d'Unreal, l'**exécution Python à distance**. Rien à installer dans le DevKit, et la connexion reste sur le PC.

## Ce qu'il faut

- Le DevKit d'ARK installé, avec ton mod déjà créé.
- Claude Code (application Claude, partie **Code**) sur ce même PC.

## Mise en place

1. **Ouvre ton mod dans le DevKit** et attends la fin du chargement.
2. **Vérifie le réglage** : Édition > Paramètres du projet > Plugins > Python, l'option d'exécution à distance (Enable Remote Execution) doit être cochée. Elle l'était déjà chez nous. Si tu la coches, redémarre le DevKit.
3. **Dans Claude Code, ouvre le dossier de ton mod** : `...\ARKDevkit\Projects\ShooterGame\Mods\TonMod`
4. **Donne ce fichier à Claude** avec le message ci-dessous.
5. **Si le pare-feu Windows pose une question** pour Python, l'accès public n'est pas nécessaire : tout reste sur le PC.

## Message à donner à Claude

```text
Lis ce guide en entier. Crée le script run_in_editor.py dans ton dossier de travail
temporaire, pas dans mon mod. Trouve le python.exe de mon DevKit, puis lance le test
de connexion en lecture seule. Dis-moi si ça marche avant de modifier quoi que ce soit.
Respecte les règles de travail du guide. Réponds en français simple.
Mon mod s'appelle : ArkBotzServerUtilities
```

## Pour Claude : le script `run_in_editor.py`

```python
"""Execute un fichier Python dans l'editeur ARK DevKit ouvert, sur ce PC seulement."""
import pathlib, socket, sys, time

# A lancer avec le python.exe du DevKit : le dossier Engine est deduit de son emplacement
ENGINE = pathlib.Path(sys.executable).resolve().parents[4]
sys.path.insert(0, str(ENGINE / "Plugins/Experimental/PythonScriptPlugin/Content/Python"))
import remote_execution as r


def locales():
    noms = socket.getaddrinfo(socket.gethostname(), None, socket.AF_INET)
    return sorted({i[4][0] for i in noms} | {"127.0.0.1"})


def init_socket(self):
    # ecoute sur toutes les cartes reseau, emission sur celle choisie ; TTL 0 = ne sort pas du PC
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM, socket.IPPROTO_UDP)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    groupe, port = self._config.multicast_group_endpoint
    s.bind(("0.0.0.0", port))
    s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_LOOP, 1)
    s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_TTL, 0)
    s.setsockopt(socket.IPPROTO_IP, socket.IP_MULTICAST_IF, socket.inet_aton(self._config.multicast_bind_address))
    for ip in locales():
        try:
            s.setsockopt(socket.IPPROTO_IP, socket.IP_ADD_MEMBERSHIP, socket.inet_aton(groupe) + socket.inet_aton(ip))
        except OSError:
            pass
    s.settimeout(0.1)
    self._broadcast_socket = s


r._RemoteExecutionBroadcastConnection._init_broadcast_socket = init_socket
code = open(sys.argv[1], encoding="utf-8").read()
for ip in locales():
    cfg = r.RemoteExecutionConfig()
    cfg.multicast_bind_address = ip
    x = r.RemoteExecution(cfg)
    x.start()
    try:
        fin = time.time() + 4
        while not x.remote_nodes and time.time() < fin:
            time.sleep(0.2)
        nodes = [n for n in x.remote_nodes if n.get("project_name") == "ShooterGame"]
        if not nodes:
            continue
        if len(nodes) > 1:
            sys.exit("Plusieurs editeurs ouverts : n'en garder qu'un")
        x.open_command_connection(nodes[0]["node_id"])
        res = x.run_command(code, unattended=True, exec_mode=r.MODE_EXEC_FILE)
        print("success:", res["success"])
        for ligne in res["output"]:
            print(ligne["output"].rstrip())
        if not res["success"]:
            print(res["result"])
        sys.exit(0 if res["success"] else 1)
    finally:
        x.stop()
sys.exit("Aucun editeur trouve : DevKit ferme, encore en chargement, ou execution a distance desactivee")
```

## Pour Claude : le test de connexion `test.py` (lecture seule)

```python
import unreal
print("Unreal", unreal.SystemLibrary.get_engine_version())
print("Play en cours :", unreal.get_editor_subsystem(unreal.LevelEditorSubsystem).is_in_play_in_editor())
print("Non enregistres :", [str(p.get_name()) for p in unreal.EditorLoadingAndSavingUtils.get_dirty_content_packages()])
```

À lancer dans PowerShell, en adaptant le chemin du DevKit :

```powershell
& "E:\ARKDevkit\Engine\Binaries\ThirdParty\Python3\Win64\python.exe" -B run_in_editor.py test.py
```

Résultat attendu : `success: True`, la version d'Unreal, puis l'état de Play.

## Pour Claude : ce qui sert le plus

- `unreal.BlueprintEditorLibrary`, `unreal.BlueprintGraphEditor` et `unreal.BlueprintGraphPinLibrary` : lire et modifier les graphes, relier les broches, compiler.
- `unreal.EditorAssetLibrary` : charger, copier et enregistrer les fichiers du mod.
- `unreal.EditorUtilityLibrary.add_source_widget` : construire une fenêtre (Widget Blueprint).
- `Projects\ShooterGame\Saved\Logs\ShooterGame.log` : le journal, à lire après chaque essai.
- Les noms des nœuds dépendent de la langue de l'éditeur. Vérifier qu'une fonction existe avant de l'utiliser.

## Règles de travail (apprises en faisant planter l'éditeur)

1. **Copier le dossier du mod avant chaque modification.**
2. **Ne rien modifier pendant Play.** Vérifier l'état au début de chaque script.
3. **Lire avant d'écrire**, compiler, vérifier les erreurs, enregistrer, puis relire les liaisons.
4. **Ne modifier que son propre mod**, jamais les fichiers d'ARK dans `/Game`.
5. **Ne pas envoyer de commandes d'arme ou de RPC depuis Python pendant Play** : plantage constaté chez nous.
6. **Ne pas fermer de force les fenêtres d'ARK**, comme l'inventaire : plantage juste après chez nous.
7. **Modifier `GameUserSettings.ini` avec le DevKit fermé**, sinon il réécrit le fichier.
8. **Ne pas arrêter un serveur WebSocket d'essai tant que le DevKit est ouvert** après un Play : plantage constaté.
9. **Jamais de mot de passe ni de jeton dans le mod**, dans GitHub ou dans une conversation.
10. **Le joueur teste en jeu** : une compilation sans erreur ne prouve pas que ça marche.

## Si ça ne marche pas

| Message | À vérifier |
|---|---|
| Aucun editeur trouve | DevKit ouvert et chargé ? Réglage Python coché ? VPN actif ? |
| Plusieurs editeurs ouverts | N'en garder qu'un seul |
| No module named remote_execution | Le script doit être lancé avec le python.exe du DevKit |

## À savoir

Avec cet accès, Claude peut tout faire dans l'éditeur, y compris supprimer des fichiers. Garde les demandes d'autorisation au début, et une sauvegarde sur un dépôt GitHub privé.
