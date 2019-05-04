== Need upgrade i40e driver for diskless image ==
Download i40e driver source intel site.
1. compile this driver under the group image's kernel.
2. update the new i40e.ko file to group image's kernel driver file.
3. update <group name> image with "kxcat update <group name>" command
4. kxcat power reset <group name>