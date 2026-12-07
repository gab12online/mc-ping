# mc-ping

🇬🇧 Tiny, dependency-free Python tool to check a **Minecraft Java** server: online/offline, version, players, MOTD and latency.
🇫🇷 Petit outil Python sans dépendance pour vérifier un serveur **Minecraft Java** : en ligne/hors ligne, version, joueurs, MOTD et latence.

## Usage / Utilisation

```bash
python3 mc_ping.py play.example.com          # default port 25565
python3 mc_ping.py play.example.com 25570    # custom port
python3 mc_ping.py play.example.com --json   # raw JSON
```

Example output / Exemple :

```
play.example.com:25565  online  42.3 ms
version : 1.21
players : 3/20
motd    : Welcome!
```

Exit code `0` = online, `1` = offline/unreachable — handy for scripts and monitoring.
Code retour `0` = en ligne, `1` = hors ligne — pratique pour des scripts ou du monitoring.

## As a module / Comme module

```python
from mc_ping import ping
status = ping("play.example.com", 25565)
print(status["players"]["online"], status["latency_ms"])
```

Requires Python 3.8+. Java Edition only (Server List Ping protocol).

## License

MIT
