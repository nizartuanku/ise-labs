# Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| The phone authenticated but behaves like a PC | The voice attribute is missing | Enable Voice Domain Permission in the phone's authorization profile, then check the host mode |
| Only one session appears on the port | The host mode does not allow two domains | Check authentication host-mode on the interface |
| The phone has no voice VLAN | The port has no voice VLAN configured | Check switchport voice vlan on the interface |

---
*Always confirm behavior against the guide for your exact ISE version.*
