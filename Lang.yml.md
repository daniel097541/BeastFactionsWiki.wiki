## Configuring the lang.yml file
There is a full, & color-coded version of the lang.yml.
This file will contain almost all the customizable messages of the plugin grouped by command, however there are other messages that cant appear here.

```yaml
Commands:
  command-disabled: '&cThe command is disabled by an administrator!'
  unknown-command: '&cThe command does not exist!'
  Faction-help-Command:
    enabled: true
    page-1:
    - ' '
    - ' '
    - '&7«««««&8«« &6Beast Factions Help &ePage: 1 &8»»&7»»»»»'
    - ' '
    - ' '
    - '&7» &7Create a faction: '
    - '   &6/f create &c<faction_name>'
    - ' '
    - '&7» &7Disband your faction: '
    - '   &6/f disband'
    - ' '
    - '&7» &7Leave your faction: '
    - '   &6/f leave'
    - ' '
    - '&7» &7Invite a player to your faction: '
    - '   &6/f invite &c<player_name>'
    - ' '
    - '&7» &7Cancel an invitation of a player: '
    - '   &6/f invite cancel &c<player_name>'
    - ' '
    - '&7» &7Accept an invitation to a faction: '
    - '   &6/f accept &c<faction_name>'
    - ' '
    - '&7» &7Kick a player from your faction: '
    - '   &6/f kick &c<player_name>'
    - ' '
    - ' '
    page-2:
    - ' '
    - ' '
    - '&7«««««&8«« &6Beast Factions Help &ePage: 2 &8»»&7»»»»»'
    - ' '
    - ' '
    - '&7» &7Claim for &ayour &cfaction: '
    - '   &6/f claim'
    - ' '
    - '&7» &7Claim for &ayour &cfaction in a radius: '
    - '   &6/f claim &c<radius>'
    - ' '
    - '&7» &7Claim for &eother &cfaction: '
    - '   &6/f claim &c<faction_name>'
    - ' '
    - '&7» &7Claim for &eother &cfaction in a radius: '
    - '   &6/f claim &c<faction_name> &c<radius>'
    - ' '
    - '&7» &7Start/stop autoclaiming: '
    - '   &6/f autoclaim'
    - ' '
    - '&7» &7Unclaim for &ayour &cfaction: '
    - '   &6/f unclaim'
    - ' '
    - '&7» &7Unclaim for &ayour &cfaction in a radius: '
    - '   &6/f unclaim &c<radius>'
    - ' '
    - '&7» &7Unclaim for &eothers &cfaction in a radius: '
    - '   &6/f unclaim &c<radius> <faction_name>'
    - ' '
    - ' '
    page-3:
    - ' '
    - ' '
    - '&7«««««&8«« &6Beast Factions Help &ePage: 3 &8»»&7»»»»»'
    - ' '
    - ' '
    - '&7» &7See a factions information: '
    - '   &6/f show &c<faction/player_name>'
    - ' '
    - '&7» &7See your actual power: '
    - '   &6/f power'
    - ' '
    - '&7» &7See the actual power of a player: '
    - '   &6/f power &c<player_name>'
    - ' '
    - '&7» &7Use faction fly: '
    - '   &6/f fly'
    - ' '
    - '&7» &7Set your factions home: '
    - '   &6/f sethome'
    - ' '
    - '&7» &7Go to your factions home: '
    - '   &6/f home'
    - ' '
    - ' '
    page-4:
    - ' '
    - ' '
    - '&7«««««&8«« &6Beast Factions Help &ePage: 4 &8»»&7»»»»»'
    - ' '
    - ' '
    - '&7» &7Create a new role: '
    - '   &6/f role create &c<role_name> &c<role_prefix> &c<default> &c<priority>'
    - '   &7Example: &e/f role create &dnew_role &bTheNew &3false &b1'
    - ' '
    - '&7» &7Remove a role: '
    - '   &6/f role remove &c<role_name>'
    - ' '
    - '&7» &7Set the role of a player: '
    - '   &6/f role set &c<player_name> &c<role_name>'
    - ' '
    - '&7» &7Change the prefix of a player: '
    - '   &6/f role changeprefix &c<role_name> &c<new_prefix>'
    - ' '
    - '&7» &7Change the priority of a role: '
    - '   &6/f role priority &c<role_name> &c<new_priority>'
    - ' '
    - '&7» &7See a list of roles with their permissions: '
    - '   &6/f role list'
    - ' '
    - ' '
    page-5:
    - ' '
    - ' '
    - '&7«««««&8«« &6Beast Factions Help &ePage: 5 &8»»&7»»»»»'
    - ' '
    - ' '
    - '&7» &7Create a new warp: '
    - '   &6/f warp create &c<warp_name>'
    - ' '
    - '&7» &7Remove a warp: '
    - '   &6/f warp remove &c<warp_name>'
    - ' '
    - '&7» &7Update the location of a warp: '
    - '   &6/f warp update &c<warp_name>'
    - ' '
    - '&7» &7See the limits of the chunk you are at: '
    - '   &6/f seechunk'
    - ' '
    - '&7» &7See what factions own each corner of the current world: '
    - '   &6/f corner'
    - ' '
    - '&7» &7See what factions own each corner of selected world: '
    - '   &6/f corner &c<world_name>'
    - ' '
    - ' '
    page-6:
    - ' '
    - ' '
    - '&7«««««&8«« &6Beast Factions Help &ePage: 6 &8»»&7»»»»»'
    - ' '
    - ' '
    - '&7» &7Send a relation request to a faction: '
    - '   &6/f rel &c<faction_name> <relation>'
    - ' '
    - '&7» &7See what relation you have with a faction: '
    - '   &6/f rel &c<faction_name>'
    - ' '
    - '&7» &7Accept a relation request from a faction: '
    - '   &6/f rel accept &c<faction_name>'
    - ' '
    - '&7» &7Deny a relation request from a faction: '
    - '   &6/f rel deny &c<faction_name>'
    - ' '
    - '&7» &7See near players of your faction: '
    - '   &6/f near'
    - ' '
    - '&7» &7See the current map: '
    - '   &6/f map'
    - ' '
    - ' '
  Faction-claim-Command:
    enabled: true
    format: '&eUse &7/f claim  &eto claim a chunk for your faction!'
    not-enough-power: '&cYou dont have enought power to claim this land!'
    chunk-already-claimed: '&eYour faction already owns this land!'
    faction-has-enough-power: '{faction_name_color_formatted} &eHas enought power
      to keep this land!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour role does not have the permission to claim land!'
    success-message: '&eYou claimed land for your faction from: {faction_name_color_formatted}
      &e!'
    broadcast-to-faction-players: true
    claimed-for-others: '&eYou claimed this land for: &7{faction_name}'
    broadcast-message: '&a{player_name} &eclaimed land for your &afaction&e from:
      {faction_name_color_formatted} &e!'
  Faction-weclaim-Command:
    enabled: true
    format: '&eUse &7/f weclaim  &eto claim your world edit selection!'
    we-not-installed: '&cYour server doesnt have world edit installed!'
    invalid-selection: "&cYour world edit selection is invalid! You must select chunk\
      \ corners with the axe! \n&eHelpful tip: &7use /f seechunk"
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour dont have the permission to use worldedit claim!'
  Faction-claimat-Command:
    enabled: true
    no-permission-message: '&cYou dont have permission!'
    claimed: '&eYou claimed this land for your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
  Faction-autoclaim-Command:
    enabled: false
    format: '&eUse &7/f autoclaim  &eto start autoclaiming!'
    not-enough-power-to-autoclaim: '&cYou dont have enought power to autoclaim!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour role does not have the permission to claim land!'
    start-autoclaiming: '&aYou started autoclaiming!'
    stop-autoclaiming: '&cYou stopped autoclaiming!'
  Faction-multiclaim-Command:
    enabled: true
    format: '&eUse &7/f multiclaim <radius>  &eto claim in a radius!'
    not-enough-power: '&cYou dont have enought power to claim!'
    faction-does-not-exist: '&cThere is no faction called: &7{faction_name}'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour role does not have the permission to multiclaim
      land!'
    multi-claim-started: '&eThe multiclaim proccess has started please wait until
      it finishes!'
    multi-claimed: '&eYou claimed: &a{claimed} &echunks for your &afaction'
    multi-claimed-for-others: '&eYou claimed &7{claims} &echunks for: &7{faction_name}'
    max-radius-exceeded: '&cThe max radius to multiclaim is: &7{max_radius}'
    multiclaim-cancelled-for-safety: '&cThe multiclaim proccess was cancelled due
      an excesive radius! The max allowed radius is 100 chunks otherwise your server
      could crash, this is a prevention made by BrutalThaBeast after experimenting
      high cpu peaks!'
  Faction-unclaim-Command:
    enabled: true
    format: '&eUse &7/f unclaim  &eto unclaim a chunk from your faction!'
    not-your-land: '&cThis land is not claimed by your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour role does not have the permission to unclaim land!'
    land-unclaimed: '&eYou unclaimed this land of your faction!'
    broadcast-to-faction-players: true
    unclaimed-all-land: '&eAll of your &afactions &eland was unclaimed!'
    unclaimed-all-land-others: '&eAll of: &7{faction_name}&e was unclaimed!'
    unclaimed-others-land: '&eYou unclaimed this land from: &7{faction_name}'
    confirm-button: '&eUse &7/f unclaimall &eagain to confirm or click here: &7[ &aCONFIRM
      &7]'
    broadcast-message: '&a{player_name} &eunclaimed land from your &afaction&e at:
      {location} &e!'
  Faction-unclaimall-Command:
    enabled: true
    format: '&eUse &7/f unclaimall  &eto unclaim all the land of your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour role does not have the permission to unclaim land!'
    unclaimed-all-land: '&eAll of your &afactions &eland was unclaimed!'
    unclaimed-all-land-others: '&eAll of: &7{faction_name}&e was unclaimed!'
    confirm-button: '&eUse &7/f unclaimall &eagain to confirm or click here: &7[ &aCONFIRM
      &7]'
    broadcast-message: '&a{player_name} &eunclaimed land from your &afaction&e at:
      {location} &e!'
  Faction-multiunclaim-Command:
    enabled: true
    format: '&eUse &7/f multiunclaim <radius>  &eto unclaim in a radius!'
    faction-does-not-exist: '&cThere is no faction called: &7{faction_name}'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYour dont have the permission to multiunclaim land!'
    multi-unclaimed: '&eYou unclaimed: &a{claimed} &echunks of your &afaction'
    multi-unclaimed-for-others: '&eYou claimed &7{claims} &echunks for: &7{faction_name}'
    max-radius-exceeded: '&cThe max radius to multiunclaim is: &7{max_radius}'
    multiunclaim-cancelled-for-safety: '&cThe multiunclaim proccess was cancelled
      due an excesive radius! The max allowed radius is 100 chunks otherwise your
      server could crash, this is a prevention made by BrutalThaBeast after experimenting
      high cpu peaks!'
  Faction-create-Command:
    enabled: true
    format: '&eUse &7/f save <faction_name> &eto save a faction!'
    faction-already-exists: '&cThere is a faction called &7{faction_name} &calready!'
    you-already-have-faction: '&cYou already have a faction, leave it with &7/f leave'
    wrong-name-format: '&cThe name of the faction must have a min of &74 &ccharacters
      and a max of &716 &c!'
    success-message: '&eYou created a new faction called: &a{faction_name}'
  Faction-invite-Command:
    enabled: true
    format: '&eUse &7/f invite <player_name> &eto invite a player!'
    you-dont-have-faction: '&cYou dont have a faction!'
    invitation-cancel-format: '&eUse &7/f invite cancel <player_name> &eto cancel
      a invitation of a player to your faction!'
    offline-player: '&cThe player &7{player_name} &cis offline!'
    no-permission-message: '&cYou dont have the permission to invite players to your
      faction!'
    player-is-in-your-faction: '&eThe player &7{player_name}&e is already in your
      faction!'
    already-invited: '&eThe player &7{player_name}&e is already invited to your faction!'
    not-invited: '&eThe player &7{player_name}&e is not invited to your faction!'
    player-invited: '&eYou sent an invitation to &7{player_name} &eto your faction!
      Cancel it with &7/f invite cancel {player_name}'
    invitation-cancelled: '&eYou cancelled the invitation to your faction of: &7{player_name}'
    broadcast-invited: '&a{sender_name} &einvited &7{player_name} &eto your faction!'
    you-were-invited: '&eYou were invited to the faction: &7{faction_name} &eby &7{player_name}
      &eAccept the invitation with &7/f accept {faction_name}'
    invitation-cancelled-receiver: '&eThe invitation to: &7{faction_name} &ewas cancelled
      by: &7{player_name}'
    player-already-has-faction: '&cThe player &7{player_name} &cis already in a faction!'
    max-players-reached: '&cYour faction cant invite more players, you reached the
      max allowed!'
    click-to-join-button: '&eClick here to join ->  &7[ &aJOIN &7]'
  Faction-kick-Command:
    enabled: true
    format: '&eUse &7/f kick <player_name> &eto kick a player from your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
    player-does-not-exist: '&cThe player does not exist!'
    no-permission-message: '&cYou dont have the permission to kick players from your
      faction!'
    player-is-not-in-your-faction: '&eThe player &7{player_name}&e is not in your
      faction!'
    you-got-kicked: '&eYou were kicked by &7{player_name} &efrom &7{faction_name}'
    kicked-player: '&eYou kicked &7{player_name} &efrom your faction!'
    cant-kick-that-member: '&cYou cant kick a player with a higher role than yours!'
  Faction-accept-Command:
    enabled: true
    you-are-not-invited: '&eYou are not invited to that faction!'
    you-accepted-the-invitation: '&eYou accepted the invitation to: &a{faction_name}
      &e!!'
    format: '&eUse &7/f accept <faction_name> &eto join to the faction that invited
      you!'
  Faction-show-Command:
    enabled: true
    format: '&eUse &7/f show &eto see your faction details!'
    you-dont-have-faction: '&cYou dont have a faction!'
    faction-does-not-exist: '&cThere is no faction called: &7{faction_name}&c!'
    show-message:
    - ' '
    - '&eFaction: {faction_name_color_formatted}'
    - ' '
    - '  &eCan be overclaimed: {overclaimeable}'
    - '  &eLand &7/ &ePower &7/ &eMaxPower: {land_pow_maxpow}'
    - '  &eMoney in bank: &7{faction_money} &a$'
    - '  &ePower: &7{faction_power}'
    - '  &eMax Power: &7{max_power}'
    - '  &eOwner: &7{faction_owner}'
    - '  &eClaims: &7{faction_claims}'
    - '  &eRelation with your faction: &7{relation_to_you}'
    - '  &eOnline members: &7{online_count}'
    - '  &ePlayers: &7{players}'
    - ' '
  Faction-power-Command:
    enabled: true
    format: '&eUse &7/f power &eto see your power!'
    does-not-exist: '&cThe player &7{player_name} &cdoes not exist!'
    your-power: '&ePower: &a{power}&7/&7{max_power}'
    others-power: '&ePower of &7{player_name}&e: &a{power}&7/&7{max_power}'
  Faction-leave-Command:
    enabled: true
    format: '&eUse &7/f leave &eto leave your faction!'
    you-are-the-owner: '&cYou are the owner of the faction! You should give the ownership
      to other player with: &7/f owner <player_name>'
    you-dont-have-faction: '&cYou dont have a faction so you cant leave it!'
    success-message: '&eYou left your faction!'
  Faction-disband-Command:
    enabled: true
    format: '&eUse &7/f disband &eto remove your faction!'
    no-permission-message: '&cYou cant disband your faction!'
    you-dont-have-faction: '&cYou dont have a faction so you cant disband it!'
    success-message: '&eYou disbanded your faction!'
    broadcast-to-members: true
    broadcast-to-whole-server: true
    broadcast-members-message: '&eYour faction was disbanded!'
    broadcast-whole-server-message: '&eThe faction &7{faction_name} &ewas disbanded
      by: &7{player_name} &e!'
    click-to-confirm-disband-message: '&eTo confirm write &7/f disband &eagain or
      click here -> &7[ &cDISBAND &7]'
  Faction-listpermissions-Command:
    enabled: true
    format: '&eUse &7/f listpermissions &eto see available faction permissions!'
    description:
      TNTBANK: '&eAllos players to use tntbank command!'
      BREAK_BLOCKS: '&eAllows players to break blocks in your land!'
      BUILD: '&eAllows players to build in your land!'
      MULTIUNCLAIM: '&eAllows players to multiunclaim land from your faction!'
      MULTICLAIM: '&eAllows players to multiclaim land for your faction!'
      CHANGEROLEPREFIX: '&eAllows players to change the role prefixes of your faction
        roles!'
      SETROLE: '&eAllows players to change other players role!'
      MANAGEPERMISSIONS: '&eAllows players to manage permissions in your faction!'
      CREATEROLE: '&eAllows players to create new roles for your faction!'
      HOME: '&eAllows players to use the command: &7/f home'
      SETHOME: '&eAllows players to use the command: &7/f sethome'
      FLY: '&eAllows your players to fly inside your faction!'
      KICK: '&eAllows players to kick other players from your faction!'
      INVITE: '&eAllows players to invite other players to your faction!'
      AUTOCLAIM: '&eAllows players to use the command: &7/f autoclaim &7( &6needs
        the CLAIM permission &7)'
      CLAIM: '&eAllows players to claim land for your faction!'
      UNCLAIM: '&eAllows players to unclaim land for your faction! &4WARNING'
      UNCLAIMALL: '&eAllows players to unclaim all the land of your faction! &4WARNING'
      ALL: '&eAllows players to do anything they want! &4WARNING'
      USEWARPS: '&eAllows players to use the command: &7/f warp!'
      CREATEWARPS: '&eAllows players to create new warps!'
      DELETEWARPS: '&eAllows players to delete warps!'
      UPDATEWARPS: '&eAllows players to update the location of existing warps!'
      DISBAND: '&eAllows players to disband your faction! &4WARNING'
      CHANGE_TAG: '&eAllows players to change the name of your faction!'
      MANAGE_RELATIONS: '&eAllows players to manage relations with other factions!'
      NEAR_COMMAND: '&eAllows players to use the command: &7/f near'
      RENAME: '&eAllows players to change the name of your faction!'
      SEE_TOP_PROGRESS: '&eAllows players to see the progress of your faction in top!'
      WITHDRAW_MONEY: '&eAllows players to withdraw money from your factions bank!
        &4WARNING'
      DEPOSIT_MONEY: '&eAllows players to deposit money in your factions bank!'
    header-general-perms: '&eList of general permissions: '
    format-permission: '&7( &c{perm} &7)'
    header-faction-perms: '&6List of permissions of your faction: '
  Faction-fly-Command:
    enabled: true
    format: '&eUse &7/f fly &eto start flying in your land!'
    you-dont-have-faction: '&cYou dont have a faction!'
    nearby-players: '&cYou cant enable flight mode when there are nearby players!'
    no-permission-message: '&cYou dont have the permission to fly in your faction!'
    flight-mode-enabled: '&eFlight enabled!'
    flight-mode-disabled: '&cFlight disabled!'
    you-are-not-in-your-faction-land: '&cYou are outside your faction land!'
    chat-button-start-flying: '&7[ &a&cSTART FLYING &7]'
    chat-button-stop-flying: '&7[ &c&cSTOP FLYING &7]'
  Faction-sethome-Command:
    enabled: true
    format: '&eUse &7/f sethome &eto set the home of your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
    not-your-faction: '&cThis land is not claimed by your faction!'
    no-permission-message: '&cYou dont have the permission to set the home your faction!'
    home-set: '&eYou set the home of your faction!'
    broadcast-home-set: true
    broadcast-message: '&a{player_name} &eset the home of your faction!'
  Faction-home-Command:
    enabled: true
    format: '&eUse &7/f home &eto teleport to the home of your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have the permission to teleport to the home
      your faction!'
    home-not-set: '&cYour faction has not the home set yet!'
    warmup-cancelled: '&cYou moved! Warm up cancelled!'
    warmup: 5
    starting-warmup: '&eYou will be teleported in: &7{time} &es !'
    done: '&eYou were teleported to your factions home!'
  Faction-list-Command:
    enabled: true
    format: '&eUse &7/f list <page> &eto see the list of factions!'
    number-of-factions-per-page: 10
    header: '&7<<<<&8<<  &e Faction list &dPage: &7{page}  &8>>&7>>>>'
    format-message: '   &7{index} &8- {faction_name_color_formatted} &7>>  &eOnline
      members: &7{count}'
  Faction-role-Command:
    enabled: true
    you-dont-have-faction: '&cYou dont have a faction!'
    format-set: '&eUse &7/f role set <player> <role> &eto change the role of a player!'
    format-remove: '&eUse &7/f role remove <role_name> &eto remove a role!'
    format-create: '&eUse &7/f role create <role_name> <role_prefix> <true/false>
      <priority> &eto save a new role!'
    format-changeprefix: '&eUse &7/f role changeprefix <role_name> <new_prefix> &eto
      change the roles display name!'
    format-priority: '&eUse &7/f role priority <role_name> <new_priority> &eto change
      the roles priority!'
    only-owner-can-change-priority: '&cOnly the owner of the faction can change a
      roles priority!'
    role-priority-changed: '&eThe priority of {role_display_name} &echanged from:
      &7{role_old_priority} &eto &a{role_new_priority} &e!'
    no-permission-message: '&cYou dont have permission!'
    not-in-your-faction: '&cThat player is not in your faction!'
    cant-change-players-role: '&cYou cant change the role of a player with a higher
      role than yours!'
    role-does-not-exist: '&cThe role does not exist!'
    see-role: '&eYour role is: {role_name}  &eand has this permissions: &7{permissions}'
    there-is-a-default-role-already: '&cThere is already a default role in your faction!'
    roles-format-header: '&6Your custom faction roles:'
    roles-format-message:
    - ' '
    - ' '
    - '  &7> &c{role_name}'
    - '    &7Display Name &c{role_display_name}'
    - '    &7Permissions &c{role_permissions}'
    - '    &7Default &c{default}'
    - '    &7Priority &c{priority}'
    - ' '
    role-set: '&eYou changed the role of: &a{player_name} &eto: &7{role}'
    changed-your-role: '&eYour role was changed by: &a{player_name} &eto: &7{role}'
    role-created: '&eYou created a new faction role: {role_display_name} !'
    role-removed: '&eYou removed the role: {role_display_name} !'
    role-prefix-changed: '&eYou changed the prefix from: {role_old_display_name}  &eto
      {role_new_display_name}'
    cant-manage-permissions-of-this-role: '&cYou cant manage the permissions of a
      higher role than yours!'
    cant-manage-permissions-of-this-player: '&cYou cant manage the permissions of
      a player with a higher role than yours!'
  Faction-permission-Command:
    enabled: true
    you-dont-have-faction: '&cYou dont have faction!'
    cant-manage-permissions-of-this-player: '&cYou cant manage the permissions of
      this player!'
    no-permission-message: '&cYou dont have permission!'
    permission-removed-from-player: '&eYou removed the permission: &7{permission}
      &efrom player: &7{player_name}!'
    permission-removed-from-role: '&eYou removed the permission: &7{permission} &efrom
      role: &7{role_name}!'
    permission-added-to-player: '&eYou added the permission: &7{permission} &eto player:
      &7{player_name}!'
    permission-added-to-role: '&eYou added the permission: &7{permission} &eto role:
      &7{role_name}!'
    doesnt-have-permission-as-player: '&cThe player doesnt have that permission!'
    doesnt-have-permission-as-role: '&cThe role doesnt have that permission!'
    already-has-permission-as-player: '&cThe player already has that permission!'
    already-has-permission-as-role: '&cThe role already has that permission!'
    the-role-does-not-exist: '&cThe role does not exist!'
    the-permission-does-not-exist: '&cThe permission does not exist!'
    player-not-in-your-faction: '&cThe player is not in your faction!'
    format-removefromplayer: '&eUse: &7/f permissions removefromplayer <player> <permission>
      &eTo remove a permission of a player!'
    format-removefromrole: '&eUse: &7/f permissions removefromrole <role> <permission>
      &eTo remove a permission of a role!'
    format-addtoplayer: '&eUse: &7/f permissions addtoplayer <player> <permission>
      &eTo add a permission to a player!'
    format-addtorole: '&eUse: &7/f permissions addtorole <role> <permission> &eTo
      add a permission to a role!'
    format-add-to-relation: '&eUse: &7/f permissions addtorelation <relation> <permission>
      &eTo add a permission to a relation!'
    format-remove-from-relation: '&eUse: &7/f permissions removefromrelation <relation>
      <permission> &eTo remove a permission from a relation!'
    relation-does-not-exist: '&cThe relation &e{relation_name} &cdoes not exist!'
    relation-already-has-permission: '&cThe relation &e{relation_name} &calready has
      the permission: &e{permission}'
    permission-added-to-relation: '&eYou added the permission: &7{permission} &eto
      the relation: {relation_name}'
    relation-doesnt-have-permission: '&cThe relation &e{relation_name} &cdoesnt have
      the permission: &e{permission}'
    permission-removed-from-relation: '&eYou removed the permission: &7{permission}
      &efrom the relation: {relation_name}'
    show-permissions:
    - ' '
    - ' '
    - '&7<<<< &8<< &6Permissions of: &e{player} &8>> &7>>>>'
    - ' '
    - '  &d**** &7Permissions of player:'
    - '     &e{permissions_as_player}'
    - ' '
    - '  &d**** &7Permissions inherited from role:'
    - '     &e{permissions_as_role}'
    - ' '
    - ' '
    player-does-not-exist: '&cThe player &7{player_name} &cdoes not exist!'
  Faction-warp-Command:
    enabled: true
    you-dont-have-faction: '&cYou dont have faction!'
    no-permission-message: '&cYou dont have permission!'
    not-your-faction: '&cThis land is not claimed by your faction!'
    format-remove: '&eUse: &7/f warp remove/delete <warp_name> &eto delete a warp!'
    format-update: '&eUse: &7/f warp update/set <warp_name> &eto update the location
      of an existing warp!'
    format-save: '&eUse: &7/f warp save <warp_name> &eto save a warp at your location!'
    warp-does-not-exist: '&cWarp does not exist!'
    starting-warp-warmup: '&eTeleporting to warp in: &7{time} &eseconds!'
    warps-warmup: 5
    warp-updated: '&eYou updated the location of the warp!'
    warp-removed: '&eYou removed the warp!'
    warp-created: '&aYou created a warp!'
    warp-already-exists: '&cThere is a warp with that name already!'
    teleported-to-warp: '&eYou were teleported to warp: &7{warp_name}'
    warmup-cancelled: '&cWarm-Up cancelled! You moved!'
    warmup-running: '&cWarm-Up running! Wait please!'
    list-command-header: '&7<<<< &8<< &6Warps of &e{faction_name}&6: &8>> &7>>>>'
    warp-list-format: '&7- &6{warp_name}   &8[ &eClick to teleport &8]'
    text-hover-on-chat: '&7Location: &6{location}'
    no-available-warps: '&cYour faction doesnt have any warp!'
  Faction-tag-Command:
    enabled: true
    format: '&eUse &7/f tag <new_faction_name> &eto change the name of your faction!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have the permission to change the name of your
      faction!'
    faction-already-exists: '&cThere is a faction with that name already !'
    faction-renamed: '&eYour faction was renamed to: &a{faction_name}'
    broadcast: true
  Faction-relation-Command:
    enabled: true
    format: '&eUse &7/f relation <faction_name>/<player_name> &eto see the relation
      with that faction/player!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have the permission to manage relations!'
    relation-not-found: '6cThere is not a relation called: &7{relation_name}'
    target-not-found: '&cThere is not a player/faction called: &7{target_name}'
    relation-with-your-faction: '&eRelation with your faction: {rel_name}'
    relation-accepted: '&eYour faction is now {relation} &eto {faction_name} &e!'
    already-requested: '&cThere is a request sent to that faction already!'
    already-have-that-relation: '&cYour faction already has that relation with the
      target faction!'
    you-cant-use-your-faction-as-target: '&cYou are trying to use your faction as
      target!'
    cant-use-that-relation: '&cYou tried to use a forbidden relation!'
    no-request-pending: '&cThere is no pending request from that faction!'
    target-player-has-no-faction: '&cThe player does not have faction!'
    request-message-to-sender: '&eYour faction sent a request to be {relation_name}
      &eto: &7{faction_name}'
    request-message-to-target: '&eYour faction received a request to be {relation_name}
      &efrom: &7{faction_name}'
    chat-button-accept-request: '&7[ &eClick here to &aACCEPT &7]'
    chat-button-deny-request: '&7[ &eClick here to &cDENY &7]'
    request-denied: '&7{faction_name} &edenied your request to be: {relation_name}
      &e!'
    you-denied-a-request: '&eYou denied a request from: &7{faction_name} &eto be:
      {relation_name}'
  Faction-top-Command:
    enabled: true
    format: '&eUse &7/f top <page> &eto see the factions top!'
    page-size: 10
    header: '&7<<<< &8<< &6Factions top page: &e{actual_page} &6of &7{max_pages} &8>>
      &7>>>>'
    hover-message:
    - '&7<<< &6Top Details for: &c{faction_name} &7>>>'
    - ' '
    - '&c➠ &7Top position: &e{top_position}'
    - '&c➠ &7Faction owner: &e{faction_owner_name}'
    - '&c➠ &7Total value: &e{faction_total_value} &a$'
    - '&c➠ &7Players money: &e{faction_players_total_money} &a$'
    - '&c➠ &7Richest player: &e{richest_player_name}'
    - ' '
    - ' '
    - '  &d➠➠➠ &eSpawners '
    - '  &7➠ &cTotal: &e{spawners_total_value} &a$'
    - ' '
    - '     &7➠ &eCREEPER spawners: &c{amount_of_CREEPER_spawners}'
    - '     &7➠ &eSKELETON spawners: &c{amount_of_SKELETON_spawners}'
    - '     &7➠ &eSPIDER spawners: &c{amount_of_SPIDER_spawners}'
    - '     &7➠ &eZOMBIE spawners: &c{amount_of_ZOMBIE_spawners}'
    - '     &7➠ &ePIG_ZOMBIE spawners: &c{amount_of_PIG_ZOMBIE_spawners}'
    - '     &7➠ &eENDERMAN spawners: &c{amount_of_ENDERMAN_spawners}'
    - '     &7➠ &eBLAZE spawners: &c{amount_of_BLAZE_spawners}'
    - '     &7➠ &ePIG spawners: &c{amount_of_PIG_spawners}'
    - '     &7➠ &eCOW spawners: &c{amount_of_COW_spawners}'
    - '     &7➠ &eIRON_GOLEM spawners: &c{amount_of_IRON_GOLEM_spawners}'
    - '     &7➠ &eVILLAGER spawners: &c{amount_of_VILLAGER_spawners}'
    - ' '
    - ' '
    - '  &d➠➠➠ &6Blocks '
    - '  &7➠ &cTotal: &e{blocks_total_value} &a$'
    - ' '
    - '     &7➠ &eGOLD_BLOCK blocks: &c{amount_of_GOLD_BLOCK_blocks}'
    - '     &7➠ &eCHEST blocks: &c{amount_of_CHEST_blocks}'
    - '     &7➠ &eDIAMOND_BLOCK blocks: &c{amount_of_DIAMOND_BLOCK_blocks}'
    - '     &7➠ &eBEACON blocks: &c{amount_of_BEACON_blocks}'
    - '     &7➠ &eTRAPPED_CHEST blocks: &c{amount_of_TRAPPED_CHEST_blocks}'
    - '     &7➠ &eHOPPER blocks: &c{amount_of_HOPPER_blocks}'
    - ' '
    top-slot-format: '&6{position} &7- &e{faction_name} &e - &7{value} &a$'
    set-price-block-format: '&eUse: &7/f top setvalue<block> <value> &eTo set the
      value of a block!'
    set-price-spawner-format: '&eUse: &7/f top setvalue SPAWNER <spawner_type> <value>
      &eTo set the value of a spawner!'
    value-set-to-block: '&eYou set the value of &7{block} &eto &a{value} $ &ein the
      top!'
    value-set-to-spawner: '&eYou set the value of the &7{spawner} &espawners to: &a{value}
      $ &ein the top!'
    block-not-found: '&cThere is no block or spawner called: &7{block}'
    no-permission-message: '&cYou dont have permission to set top values!'
    not-a-spawner-type: '&cIntroduce a valid spawner type!'
    not-a-material: '&cIntroduce a valid block type!'
    progress-format: '&eTop progress is saved in records every day! To see the snapshot
      of your top status from 3 days ago, use: &7/f top progress 3'
    records-list-header: '&e➠➠➠➠ &bAvailable top progress records: '
    records-list-format: '   &d➠➠➠ &7{index} ➠ &e{date}'
    no-records: '&cThere are no records yet!'
    saved: '&aYou saved the top progress of all factions!'
    hover-message-format: '&7[ &aHOVER HERE TO SEE &7]'
    no-record-available: '&cThere are no record available from the day you requested,
      type: &7/f top progress recordlist &cto see the list of available records!'
    progress-header-message: '&7<<<<< &8<<< &eTop progress &8>>> &7>>>>>'
    actual-status-header-message: '&c➠➠➠➠ &eActual status of your faction in top:'
    old-status-header-message: '&c➠➠➠➠ &eStatus of you faction at &b{date} &e:'
  Faction-chat-Command:
    enabled: true
    format: '&eUse &7/f c <relation_name> &eTo change between the different chats!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have the permission to change the name of your
      faction!'
    unknown-chat-mode: '&cThat is not a chat mode!'
    relation-has-not-chat-mode: '&cThis relation has not its own chat!'
    chat-mode-changed: '&eYou changed your chat mode to: {chat_mode}'
  Faction-map-Command:
    enabled: true
    auto-update-map-enabled: '&eYou enabled the auto updating map!'
    auto-update-map-disabled: '&cYou disabled the auto updating map!'
  Faction-bypass-Command:
    enabled: true
    no-permission-message: '&cYou dont have permission!'
    bypass-mode-enabled: '&eNow you are admin bypassing!'
    bypass-mode-disabled: '&cYou are no longer admin bypassing!'
  Faction-powerboost-Command:
    enabled: true
    no-permission-message: '&cYou dont have permission!'
    format: '&eUse: &7/f powerboost <player> <amount> &eto increase the power of a
      player over the limit!'
    player-offline: '&cThere is no player called: &7{player_name} &c!'
    success-message: '&ePower of &7{player_name} &eincreased to: &7{amount}'
  Faction-near-Command:
    enabled: true
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have permission!'
    format: '&eUse: &7/f near &eto see what players of your faction are near!'
    player-format: '&a{player_name} &eis &7{blocks} &eblocks away!'
    no-near-players: '&cThere are no near players!'
  Faction-rename-Command:
    enabled: true
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have permission!'
    format: '&eUse: &7/f rename <new_name> &eto rename your faction!'
    faction-already-exists: '&cThere is a faction called: &7{faction_name} &calready!'
    faction-renamed: '&eYou renamed your faction to: &a{faction_name} &e!'
  Faction-seechunk-Command:
    enabled: true
    started-seeing-chunk: '&eYou started seeing this chunk limits!'
    stopped-seeing-chunk: '&cYou stopped seeing this chunk limits!'
  Faction-corners-Command:
    enabled: true
    format: '&eUse &7/f corners <world> &eTo see what faction has claimed the corners
      of that world!'
    world-not-found: '&cThere is no world called: &7{world_name}'
    header-message: '&b➠➠➠➠➠➠ &eCorners of &7{world_name}'
    format-message: '&b     ➠➠ &e{location} &7➠ {faction_name_color_formatted}'
  Faction-money-Command:
    enabled: true
    format: '&eUse &7/f money &eTo see how much money your factions bank has!'
    format-withdraw: '&eUse: &7/f money withdraw <amount> &eto take money from your
      factions bank!'
    format-deposit: '&eUse: &7/f money deposit <amount> &eto take money from your
      factions bank!'
    format-paytaxes: '&eUse: &7/f money paytaxes <amount> &eto request your faction
      members to pay their taxes!'
    vault-not-installed: '&cFactions economy is disabled because Vault is not installed!'
    you-dont-have-faction: '&cYou dont have a faction!'
    no-permission-message: '&cYou dont have permission!'
    money-message: '&eYour faction has: &7{amount} &a$'
    money-message-others: '&7{faction_name} &ehas: &7{amount} &a$'
    faction-does-not-exist: '&cThere is not a faction called: &7{faction_name}'
    bank-has-not-enough-money: '&cThe bank of your faction has not enough money!'
    withdrew-money: '&eYou withdrew &7{amount} &a$ &efrom your faction´s bank!'
    you-dont-have-enough-money: '&cYou dont have enough money to deposit!'
    deposited-money: '&eYou deposited &7{amount} &a$ &einto your faction´s bank!'
  Faction-warn-Command:
    enabled: true
    no-permission-message: '&cYou dont have permission!'
    format: '&eUse &7/f warn <faction_name> &eTo warn a faction!'
    faction-does-not-exist: '&cThere is no faction called: &7{faction_name}'
    faction-warned: '&eYou warned the faction: &7{faction_name}'
    you-were-warned: '&4WARNING!! &eAn admin warned to your faction! Dont make him
      get angry again or you could be disbanded!'
  Faction-migrate-Command:
    enabled: true
    no-permission-message: '&cYou dont have permission!'
    server-must-be-empty: '&cThe server must be empty to start data migration! You
      are the only one who can be online!'
    converting-data-to-sql: '&eThe data from YML files is being stored in your Database!'
    cant-connect-to-database: '&cWe coundt connect to your database, Check the database
      details in MySQL.yml config!'
    convert-data-to-yml: '&eThe data from MySQL is being stored as YML files in the
      plugin folder!'
    factions-data-migrated: '&aFactions Data has been migrated!'
    players-data-migrated: '&aPlayers Data has been migrated!'
    claims-data-migrated: '&aClaims Data has been migrated!'
    top-data-migrated: '&aTop Data has been migrated!'
    top-progress-data-migrated: '&aTop Progress Data has been migrated!'
  Faction-tntbank-Command:
    enabled: true
    format-deposit: '&eUse: &7/f tnt deposit/add <amount> &eTo deposit the tnt from
      your inventory!'
    format-withdraw: '&eUse: &7/f tnt withdraw/take <amount> &eTo take a certain amount
      of tnt from the bank!'
    no-permission-message: '&cYou dont have permission!'
    you-dont-have-tnt: '&cYou dont have enough tnt in your inventory!'
    bank-is-empty: '&cThe bank is empty!'
    you-deposited-tnt: '&eYou deposited &a{amount} &etnt in the bank!'
    you-withdrew-tnt: '&eYou withdrew &a{amount} &etnt from the bank!'
    no-free-slots: '&eYou dont have free slots!'
    invalid-amount: '&cIntroduce a valid amount of tnt!'
    bank-status: '&eThe tnt bank of your faction contains: &7{amount} &4TNT!'

```