# 🎛️ Admin Commands

When you create a TF2-QuickServer server, you automatically become a **Sourcemod Admin** on that server and receive the **RCON password**.

As an admin, you have access to several in-game commands to manage your server.

---

## 🔍 Command Index

* [!map <map>](#map-map)
* [!admin](#admin)
* [/rcon exec <cfg_name>](#rcon-exec-cfg_name)
* [/rcon mp_tournament_restart](#rcon-mp_tournament_restart)
* [!addadmin <playerName> <flags>](#addadmin-playername-flags)
* [!terminate](#terminate)

---

## 📖 Useful In-Game Admin Commands

### `!map <map>`

Changes the current map to the specified one.

**Example:**

```
!map cp_process_final
```

**Note:**
If you want to change to a map the server doesn't currently have, but it exists on the FastDL server, you can use:

```
/rcon changelevel <exact map name>
```

If the map exists on FastDL, the server will download and switch to it automatically.

---

### `!admin`

Opens the **Sourcemod Admin Panel**, which lets you:

* Execute config files (CFGs)
* Change maps
* Manage players
* Control server settings

This is the easiest way to perform admin actions if you don’t remember specific commands.

---

### `/rcon exec <cfg_name>`

Executes a config file by name.

**Example:**

```
/rcon exec fbtf_6v6_rules
```

If you're unsure of the config name, use `!admin` and navigate to **Server Commands → Exec CFG**.

---

### `/rcon mp_tournament_restart`

Restarts a competitive match while keeping players and settings intact.

Use this at the start of scrims or official matches.

---

### `!addadmin <playerName> <flags>`

Adds another player as an admin on your server.

**Example:**

```
!addadmin sonikro z
```

This grants the player **Z-level (RCON-level) admin privileges**.
Use this to give trusted teammates admin access for map changes, executing configs, and other server controls.

---

### `!terminate`

Immediately deletes your server directly from the in-game chat.

**Important:**

* This command can **only be executed by the creator of the server**.
* It is a quick shortcut to shut down your server without needing to use Discord commands.

Use this when your match or session is finished to help free resources and reduce unnecessary hosting costs.

---

## 📌 Important Notes

* Admin privileges only apply to the server you created.
* Servers auto-reset and permissions clear when a new server is launched.
* Always use admin commands responsibly — misuse can lead to restrictions on your account.

---

That covers the essential admin tools for managing your TF2-QuickServer!# 🎛️ Admin Commands

When you create a TF2-QuickServer server, you automatically become a **Sourcemod Admin** on that server and receive the **RCON password**.

As an admin, you have access to several in-game commands to manage your server.

---

## 🔍 Command Index

* [`[!map <map>](https://chatgpt.com/c/685d58d7-2bdc-8001-89bc-af0fcd311608#map-map)`](#map-map)
* [`[!admin](https://chatgpt.com/c/685d58d7-2bdc-8001-89bc-af0fcd311608#admin)`](#admin)
* [`[/rcon exec <cfg_name>](https://chatgpt.com/c/685d58d7-2bdc-8001-89bc-af0fcd311608#rcon-exec-cfg_name)`](#rcon-exec-cfg_name)
* [`[/rcon mp_tournament_restart](https://chatgpt.com/c/685d58d7-2bdc-8001-89bc-af0fcd311608#rcon-mp_tournament_restart)`](#rcon-mp_tournament_restart)
* [`[!addadmin <playerName> <flags>](https://chatgpt.com/c/685d58d7-2bdc-8001-89bc-af0fcd311608#addadmin-playername-flags)`](#addadmin-playername-flags)
* [`[!terminate](https://chatgpt.com/c/685d58d7-2bdc-8001-89bc-af0fcd311608#terminate)`](#terminate)

---

## 📖 Useful In-Game Admin Commands

### `!map <map>`

Changes the current map to the specified one.

**Example:**

```
!map cp_process_final
```

**Note:**
If you want to change to a map the server doesn't currently have, but it exists on the FastDL server, you can use:

```
/rcon changelevel <exact map name>
```

If the map exists on FastDL, the server will download and switch to it automatically.

---

### `!admin`

Opens the **Sourcemod Admin Panel**, which lets you:

* Execute config files (CFGs)
* Change maps
* Manage players
* Control server settings

This is the easiest way to perform admin actions if you don’t remember specific commands.

---

### `/rcon exec <cfg_name>`

Executes a config file by name.

**Example:**

```
/rcon exec fbtf_6v6_rules
```

If you're unsure of the config name, use `!admin` and navigate to **Server Commands → Exec CFG**.

---

### `/rcon mp_tournament_restart`

Restarts a competitive match while keeping players and settings intact.

Use this at the start of scrims or official matches.

---

### `!addadmin <playerName> <flags>`

Adds another player as an admin on your server.

**Example:**

```
!addadmin sonikro z
```

This grants the player **Z-level (RCON-level) admin privileges**.
Use this to give trusted teammates admin access for map changes, executing configs, and other server controls.

---

### `!terminate`

Immediately deletes your server directly from the in-game chat.

**Important:**

* This command can **only be executed by the creator of the server**.
* It is a quick shortcut to shut down your server without needing to use Discord commands.

Use this when your match or session is finished to help free resources and reduce unnecessary hosting costs.

---

## 📌 Important Notes

* Admin privileges only apply to the server you created.
* Servers auto-reset and permissions clear when a new server is launched.
* Always use admin commands responsibly — misuse can lead to restrictions on your account.

---

That covers the essential admin tools for managing your TF2-QuickServer!