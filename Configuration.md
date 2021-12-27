<br>**Bad configuration may result in unexpected errors!**<br>
## roles.yml
This file contains configuration for roles aka ranks. <br>
Here you can setup custom chat messages format for each role and more. <br>

Default configuration:
```
#----- Roles -----#
# Make sure roles are ordered by descending priority.
# For example admin role should be on top & default user on bottom.

# Default chat format
chatformat: "%player%: %message%"

# Custom chat format for each role
roles:
  admin:
    permission: "crucials.admin"
    chatformat: "§c[ADMIN] %player%§f: %message%"
  mod:
    permission: "crucials.mod"
    chatformat: "§b[MOD] %player%§f: %message%"
  vip:
    permission: "crucials.vip"
    chatformat: "§a[VIP] %player%§f: %message%"
```