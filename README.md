# VLAN Lab (Basic VLANs)

One switch (ESW1) is divided into three VLANs. Router R7 has one interface connected to each VLAN.
<img width="1052" height="741" alt="Screenshot 2026-12-17 223731" src="https://github.com/user-attachments/assets/5382822d-bdea-4e63-aff7-8ed1a7d7911b" />

| VLAN | Name        | Subnet         | Devices | R7 Interface        |
|------|-------------|----------------|---------|---------------------|
| 10   | Engineering | 10.0.0.0/26    | R1, R2  | f0/0 (10.0.0.3/26)  |
| 20   | HR          | 10.0.0.64/26   | R3, R4  | f0/1 (10.0.0.67/26) |
| 30   | Sales       | 10.0.0.128/26  | R5, R6  | f1/0 (10.0.0.131/26)|

## What is a VLAN?

A VLAN (Virtual LAN) splits one physical switch into multiple **separate logical networks**. Each VLAN is its own broadcast domain and subnet, so devices only communicate with other devices in the **same VLAN**.

## Syntax

**Create a VLAN (on the switch)**
```
vlan <vlan-id>
 name <vlan-name>
```

**Assign a port to a VLAN**
```
interface <interface>
 switchport mode access
 switchport access vlan <vlan-id>
```

## Example

Create VLAN 10 and put switch ports f0/0 and f0/1 (R1 and R2) in it:

```
ESW1(config)# vlan 10
ESW1(config-vlan)# name ENGINEERING
ESW1(config-vlan)# exit
ESW1(config)# interface range f0/0 - 1
ESW1(config-if-range)# switchport mode access
ESW1(config-if-range)# switchport access vlan 10
```

Repeat for VLAN 20 (R3, R4, and R7 f0/1) and VLAN 30 (R5, R6, and R7 f1/0).

## Verify

```
show vlan-switch brief
ping <broadcast-ip/ip-address>
```

Devices in the same VLAN can ping each other. Devices in different VLANs cannot.

## Pros and Cons

| Pros                                          | Cons                                         |
|-----------------------------------------------|----------------------------------------------|
| Smaller broadcast domains, better performance | Needs planning and extra configuration       |
| Better security by separating departments     | Wrong port/VLAN assignment breaks connectivity |
| Group devices logically, not by location      | Different VLANs cannot talk without a Layer 3 device |
| Easy to manage and scale                      | -                                            |
