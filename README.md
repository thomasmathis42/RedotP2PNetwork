# RedotP2PNetwork

**Add online multiplayer to your Redot game, with one player hosting and the others joining.**

RedotP2PNetwork is a port of [GodotP2PNetwork](https://github.com/DawnGroveStudios/GodotP2PNetwork) by DawnGrove
Studios. It works with Redot 26.2 and 26.3, and adds checks on everything other players send.

The current version is `0.1.0-dev`. This is an early version, so try it in a test project first.

## Features

- **Host and join:** connect players over ENet, WebSocket, or Steam with the same few calls.
- **Lobby and chat:** see who's in the game and send messages. The player list updates by itself.
- **Your own messages:** choose what players can send, how big it can be, and how often.
- **Shared state:** keep game data and objects in step, with the host in charge.
- **Bans:** block players by address or ID. This is off until you turn it on.

## Install

1. Get the ZIP from the [Releases page](https://github.com/thomasmathis42/RedotP2PNetwork/releases).
2. Extract it into your project's folder, so you end up with `addons/redot_p2p_network`.
3. Open the project and turn on **RedotP2PNetwork** under **Project > Project Settings > Plugins**.

This adds two autoloads, `P2PNetwork` and `P2PLobby`, which you can use from any script. If your project already
has autoloads with those names, they're left alone and the addon won't work until you rename them.

## Try it on one PC

Add this script to a node in your main scene:

```gdscript
extends Node


func _ready() -> void:
    P2PLobby.lobby_joined.connect(_on_lobby_joined)
    P2PLobby.chat_message_received.connect(_on_chat)


func _unhandled_key_input(event: InputEvent) -> void:
    if event.is_echo() or not event.is_pressed():
        return
    match event.keycode:
        KEY_H:
            if P2PNetwork.host_enet(7777) == OK:
                P2PLobby.create_lobby(LobbyData.new(0, "My game"))
        KEY_J:
            P2PNetwork.join_enet("127.0.0.1", 7777)


func _on_lobby_joined(_lobby_id: int) -> void:
    P2PLobby.send_message("Hello from player %d" % P2PLobby.get_id())


func _on_chat(player_id: int, message: String) -> void:
    print("%d: %s" % [player_id, message])
```

1. Turn on **Debug > Customize Run Instances > Enable Multiple Instances** and set it to 2.
2. Run the game.
3. Press **H** in one window to host, then **J** in the other to join.

Both windows print the joining player's hello. The host is always player 1.

To play between two PCs, replace `127.0.0.1` with the host's address and allow the game through the host's
firewall. Over the internet, the host's router also has to forward UDP port 7777.

## Send your own messages

Register each message in every copy of the game before you send it. Anything you haven't registered is refused.

```gdscript
extends Node

const CHARACTERS: Array[String] = ["knight", "wizard"]


func _ready() -> void:
    # Up to 64 bytes. Players can send it to the host, but the host can't send it to players.
    P2PNetwork.register_message("game.pick", _on_pick, 64, true, false)


func pick(character: String) -> void:
    P2PNetwork.send_message("game.pick", character.to_utf8_buffer())


func _on_pick(player_id: int, payload: PackedByteArray) -> void:
    var character: String = payload.get_string_from_utf8()
    if character not in CHARACTERS:
        return
    print("Player %d picked %s" % [player_id, character])
```

Call `pick()` from a player who has joined, and the function runs on the host. The addon checks the size, the
sender, and how often it's sent. Your game still has to check that the content makes sense, as `_on_pick` does here.

## Ways to connect

| Connection | Status |
|---|---|
| ENet | Tested between two copies of a game on one Windows PC |
| WebSocket | Tested the same way, without encryption. Between PCs it needs a TLS certificate, which hasn't been tested. |
| Steam | Needs [RedotSteam](https://github.com/thomasmathis42/redot-steam). Not tested with live Steam accounts yet. |
| WebRTC | You have to supply the WebRTC library and the servers it needs. Not tested yet. |

[Ways to connect](docs/transports.md) explains how to set each one up.

## Before you release a game

- ENet doesn't encrypt anything or check who players are. Add your own sign-in before you put a game on the
  internet.
- The host is in charge, so a player who hosts can still cheat.
- There's no public list of games to join. Players need the host's address, or their Steam ID for Steam.
- Bans are forgotten when the game closes, unless your game saves them.

The [threat model](docs/security/threat-model.md) covers what the addon protects against and what it doesn't.

## Moving from GodotP2PNetwork

Most names are the same, but calls that let one player run any function on another player's PC are refused. Games
using this version can't connect to games using the original. See the
[migration guide](docs/migration-from-godotp2pnetwork.md) and the
[list of what changed](docs/compatibility/upstream-api.md).

## Help and testing

- Open this repository as a Redot project to run the example, with buttons for ENet, WebSocket, and chat.
- Found a security problem? See [SECURITY.md](SECURITY.md).
- To run the tests or make a change, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits and license

RedotP2PNetwork is based on [GodotP2PNetwork](https://github.com/DawnGroveStudios/GodotP2PNetwork), created by
DawnGrove Studios. It isn't affiliated with or endorsed by DawnGrove Studios, Valve, or Redot Engine.

Both projects use the [MIT License](LICENSE). [NOTICE.md](NOTICE.md) lists the version it started from.
