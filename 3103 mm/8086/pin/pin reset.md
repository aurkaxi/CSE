
- **RESET:** When it is HIGH, it stops all activities until the signal goes LOW. When the RESET is LOW, the 8086 initializes the system as follows:

| **Component** | **Content** |
| ------------- | ----------- |
| Flags         | Clear       |
| IP            | `0000H`     |
| CS            | `FFFFH`     |
| DS            | `0000H`     |
| SS            | `0000H`     |
| ES            | `0000H`     |

