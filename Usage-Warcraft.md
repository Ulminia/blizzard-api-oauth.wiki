Warcraft (wow source) type and url list

[source,php]
----
achievement				wow/achievement/'.$fields['id'];
auction					wow/auction/data/'.$fields['server'];
abilities				wow/battlepet/ability/'.$fields['id'];
species					wow/battlepet/species/'.$fields['id'];
stats					wow/battlepet/stats/'.$fields['id'];
realm_leaderboard		wow/challenge/'.$fields['server'];
region_leaderboard		wow/challenge/region
team					wow/arena/'.$fields['server'].'/'.$fields['size'].'/'.$fields['name'];
character				wow/character/'.$fields['server'].'/'.$fields['name'];
item					wow/item/'.$fields['id'];
item_set				wow/item/set/'.$fields['id'];
guild					wow/guild/'.$fields['server'].'/'.$fields['name'];
leaderboards			wow/leaderboard/'.$fields['size'];
quest					wow/quest/'.$fields['id'];
realmstatus				wow/realm/status
recipe					wow/recipe/'.$fields['id'];
spell					wow/spell/'.$fields['id'];
battlegroups			wow/data/battlegroups/
races					wow/data/character/races
classes					wow/data/character/classes
achievements			wow/data/character/achievements
guild_rewards			wow/data/guild/rewards
guild_perks				wow/data/guild/perks
guild_achievements		wow/data/guild/achievements
item_classes			wow/data/item/classes
talents					wow/data/talents
pet_types				wow/data/pet/types
----