# Arches v4 Data Model

## Differences from V3
* What we call groups in Arches v3 .arches file will now be stored as tile data in the tile table.
* Parenttileid will allow you to group tiledata. This allows for recursive relations within the tile table.
* For simplicity we also eliminated the card group table. Now cards that are grouped all have the same parentcardid in the card table. This also allows for recursive relationships within the card table.

## Data Model Notes
tiles - stores instances of business data as json object. Recursive relationship supports instances of groups within groups.

nodegroups - defines the sets of nodes that should be saved in a single tile record.  For example, NAME and NAME_TYPE.  Recursive relationship supports the ability to create nodegroups within nodegroups i.e. sub-branches of condition assessment.

cards - frames widgets necessary for capturing and editing tile data.  Expecting that each nodegroup will be associated to one card.  Cards have a recursive relationship to manage wizards… cards within cards.

Keeping the tables separate because cards represent UI elements and nodegroups represent grouped data.

## Visual Data Model
[[[images/Arches4_ERD_20160310.jpg]]](https://raw.githubusercontent.com/wiki/archesproject/arches/images/Arches4_ERD_20160310.jpg)
