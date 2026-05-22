# Access NC from Ubuntu VM using VirtualBox

## VirtualBox Network Configuration

1. Open VirtualBox
2. VM Settings → Network
3. Enable Adapter 2
4. Configure:
   - Attached to: `Bridged Adapter`
   - Select physical Ethernet adapter
   - Promiscuous Mode: `Allow All`
   - Cable Connected: ✅

---

# After Launching Ubuntu VM

## Check Interfaces

```bash
ip addr
```

Find bridged adapter (example: `enp0s8`)

---

## Assign Static IP

```bash
sudo ip addr flush dev enp0s8
sudo ip addr add 172.17.0.50/24 dev enp0s8
sudo ip link set enp0s8 up
```

---

## Verify IP

```bash
ip addr show enp0s8
```

Expected output:

```bash
inet 172.17.0.50/24
```

---

## Check Routes

```bash
ip route
```

Expected route:

```bash
172.17.0.0/24 dev enp0s8
```

---

## Ping NC

```bash
ping 172.17.0.32
```

Successful output:

```bash
64 bytes from 172.17.0.32
```

---

## SSH into NC

```bash
ssh mtc@172.17.0.32
```

OR

```bash
ssh root@172.17.0.32
```


# Notes

- Windows company laptop may block Ethernet IP changes
- Using Ubuntu VM with Bridged Adapter bypasses this limitation
- Ubuntu VM must be in same subnet as NC
- Docker network conflicts can happen with `/16` subnet
- Use `/24` subnet to avoid routing conflicts