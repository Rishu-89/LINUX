## Docker Network Conflict Note

Docker creates a default bridge network:

```bash
docker0 -> 172.17.0.1/16
```

Initially configured:

```bash
172.17.0.50/16
```

This caused subnet overlap with Docker network.

Both routes matched:

| Interface | Network |
|---|---|
| docker0 | 172.17.0.0/16 |
| enp0s8 | 172.17.0.0/16 |

Traffic was routed through `docker0` instead of physical Ethernet.

Error observed:

```bash
From 172.17.0.1 Destination Host Unreachable
```

Fix:

```bash
172.17.0.50/24
```

Why `/24` works:
- Linux uses **Longest Prefix Match**
- `/24` is more specific than `/16`
- Traffic to `172.17.0.32` correctly uses `enp0s8`

Example:

| Route | Match |
|---|---|
| 172.17.0.0/16 | Broad match |
| 172.17.0.0/24 | More specific |

Linux always prefers the more specific route.

Check routing table:

```bash
ip route
```