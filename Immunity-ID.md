## Description
Immunity settings are as follows

| ID   | Description                         |
|------|-------------------------------------|
| 0    | No immunity                         |
| 1    | Bullet-proof                        |
| 2    | Fire-proof                          |
| 4    | Explosion-proof                     |
| 8    | Collision-proof (from vehicles) and no fall damage     |
| 16   | Melee-proof                         |
| 32   | Fall-proof  (not the same as fall damage)        |
| 64   | Immune to headshots & shotgun shots |
| 255  | Immune to all damage                |

## Combinations
To combine several immunity settings from 1 to 64 take the ID of each immunity setting and add them together. Explosion and fire immunity would be ID 6 since 2+4 = 6. Bullet, fire, and melee immunity would be ID 19 since 1+16+2 = 17. 