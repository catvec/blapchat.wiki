# Table Of Contents
- [Structure](#structure)

# Structure
The server component of the BlapChat platform follows this system design:

```
 -------------------------------------------
| Transports:                               |
|                                           |
|  --^-----^-----^--     --^-----^-----^--  |
| |  |     |     |  |   |  |     |     |  | |
| |  v     v     v  |   |  v     v     v  | |
| | HTTP Transport  |   | XMPP Transport  | |
| |        ^        |   |        ^        | |
|  --------|--------     --------|--------  |
|          v                     v          |
|          |                     |          |
|          |_____________________|          |
|                     |                     |
|             --------|--------             |
|            | Transporters... |||          |
|             --------|--------             |
|                     |                     |
|           Transporter.Transport()         |
|                     |                     |
|                     v                     |
|                     |                     |
 ---------------------|---------------------
                      |
 ---------------------|---------------------
| Handlers:           |                     |
|                     |                     |
|              -------|-------              |
|             |    Registry   |             |
|              -------|-------              |
|                                           |
|                     ^                     |
|                Loader.Load()              |
|                     |                     |
|                     |                     |
|              -------|------               |
|             | Resources... |||            |
|              -------|------               |
|                     |                     |
|                 implement                 |
|                     v                     |
|          ___________|_________            |
|         |           |          |          |
|  -------|-----      |   -------|----      |
| | Creators... |||   |  | Getters... |||   |
|  -------------      |   ------------      |
|              _______|__________           |
|             |         |        |          |
|      -------|-----    |  ------|------    |
|     | Updaters... ||| | | Deleters... ||| |
|      -------------    |  -------------    |
|                       |                   |
|                 ------|-----              |
|                | Loaders... |||           |
|                 ------------              |
 -------------------------------------------
```

Resource's will optionally implement the: Creator, Getter, Updater, and Deleter
interfaces.
