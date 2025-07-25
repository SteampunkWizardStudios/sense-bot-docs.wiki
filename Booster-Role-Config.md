## Example Config
```json
{
  "mainGuild": {
    "id": "1338831179981262940",
    "insertBelowRoleId": "1338956410339332177",
    "approvalChannelId": "1339360831791431720"
  },
  "boosterGuilds": [
    { "id": "1338831179981262940", "enhancedRoleStyles": true },
    { "id": "1263256455180582992", "enhancedRoleStyles": false },
  ]
}

```

## Properties
- `mainGuild` represents the server where the custom roles will be created and used.
  - `id` is the server id
  - `insertBelowRoleId` is the id of a role which all custom roles will be created below in the role hierarchy
  - `approvalChannelId` is the id of a channel where pending edit requests will be reviewed
- `boosterGuilds` is an array that represents what servers can be boosted to qualify for a custom role.
  - `id` is the server id
  - `enhancedRoleStyles` controls whether boosting this server gives access to gradient and holographic roles.