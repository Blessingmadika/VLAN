## Phase 1: VLAN Trunk Configuration & Inter-Switch Connectivity

### Objective

Configure an IEEE 802.1Q trunk link between Cisco Switch 1 (SW1) and Cisco Switch 2 (SW2) to enable communication between departmental VLANs across both switches.

The trunk connection is configured to carry only the required departmental VLANs while using VLAN 999 as the native VLAN to support network segmentation and improve Layer 2 security.
![image alt]( https://github.com/Blessingmadika/VLAN/blob/eef8084c6caf8446101aa9221f4cd9b5d36e5de9/Screenshot%202026-12-07%20183638.png  )

### VLAN Configuration

The following VLANs are created on both switches:

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | ADMINISTRATION | Administration department |
| 20 | IT_DEPARTMENT | IT department |
| 30 | FINANCE | Finance department |
| 999 | UNUSED_NATIVE | Native VLAN |

### Switch 1 (SW1) Configuration

```cisco
enable
configure terminal

vlan 10
name ADMINISTRATION
exit

vlan 20
name IT_DEPARTMENT
exit

vlan 30
name FINANCE
exit

vlan 999
name UNUSED_NATIVE
exit

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30
no shutdown
exit

end
write memory
```

### Switch 2 (SW2) Configuration

```cisco
enable
configure terminal

vlan 10
name ADMINISTRATION
exit

vlan 20
name IT_DEPARTMENT
exit

vlan 30
name FINANCE
exit

vlan 999
name UNUSED_NATIVE
exit

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30
no shutdown
exit

end
write memory
```
![image alt](https://github.com/Blessingmadika/VLAN/blob/bb7124f9af74a76ac38df9f4becc5ff39aacbb4e/Screenshot%202026-12-07%20183900.png)
![image alt](https://github.com/Blessingmadika/VLAN/blob/bb7124f9af74a76ac38df9f4becc5ff39aacbb4e/Screenshot%202026-12-07%20184008.png)

### Trunk Verification

The following Cisco IOS commands are used to verify the trunk configuration:

**1. Verify trunk operational status**

```cisco
show interfaces trunk
```

**2. Verify VLAN creation**

```cisco
show vlan brief
```

**3. Verify switch interface configuration**

```cisco
show running-config
```

### Expected Trunk Configuration

| Parameter | Expected Configuration |
|---|---|
| Interface | GigabitEthernet 0/1 |
| Trunk Mode | On |
| Encapsulation | IEEE 802.1Q |
| Operational Status | Trunking |
| Native VLAN | 999 |
| Allowed VLANs | 10, 20, 30 |
![image alt](https://github.com/Blessingmadika/VLAN/blob/bb7124f9af74a76ac38df9f4becc5ff39aacbb4e/Screenshot%202026-12-07%20184148.png)
![image alt](https://github.com/Blessingmadika/VLAN/blob/1bff2724ecf4b46f3ff7f02470746e3917616966/Screenshot%202026-12-07%20184319.png)
![image alt](https://github.com/Blessingmadika/VLAN/blob/1bff2724ecf4b46f3ff7f02470746e3917616966/Screenshot%202026-12-07%20184438.png)
### Network Security Considerations

- Only required departmental VLANs are permitted across the trunk.
- VLAN 999 is configured as the native VLAN.
- VLAN 999 is not included in the allowed departmental VLAN list.
- Both switches use matching native VLAN configurations.
- Unused switch ports are intended to be disabled and assigned to the unused VLAN.

### Phase 2 Outcome

The intended outcome is an operational 802.1Q trunk between SW1 and SW2, allowing VLAN 10, VLAN 20 and VLAN 30 traffic to traverse the inter-switch connection.

This configuration establishes the foundation for the next implementation phase: **Router-on-a-Stick Inter-VLAN Routing**.

### Skills Demonstrated

- Cisco IOS CLI configuration
- VLAN creation and management
- IEEE 802.1Q trunking
- Native VLAN configuration
- Allowed VLAN management
- Layer 2 switching
- Network segmentation
- Switch configuration verification
