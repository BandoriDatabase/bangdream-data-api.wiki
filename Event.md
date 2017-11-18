Returns the current game event.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
eventId|Integer|24
eventName|String|"イヴのホームパーティへようこそ"
eventType|String|"challenge"
enableFlag|Boolean|TRUE
bgmAssetBundleName|String|"sound/scenario/bgm/13\_shittori"
bgmFileName|String|"13\_Shittori"
assetBundleName|String|"home\_party\_2017"
startAt|Date (String)|1510293600000
endAt|Date (String)|1511092799000
aggregateEndAt|Date (String)|1511093399000
distributionStartAt|Date (String)|1511143200000
distributionEndAt|Date (String)|1512399600000
pointRewards|Object Array| 
rankingRewards|Object Array| 
detail|Object| 

## Point Rewards Object
An Object Array of game item rewards when accumulated enough event points. This is an individual object's data.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
rewardType|String|star
point|Integer|500
eventId|Integer|24
id|Integer|1364
rewardQuantity|Integer|50

## Rank Rewards Object
An Object Array of game item rewards when reached a ranking range. This is an individual object's data.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
fromRank|Integer|1001
rewardType|String|"practice\_ticket"
eventId|Integer|24
rewardId|Integer|4
toRank|Integer|2000
rewardQuantity|Integer|7

## Event Details Object
Game Event Details.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
eventId|Integer|24
musics|Object Array| 
characters|Object Array| 
attributes|Object Array| 
challengeCosts|Object Array| 
stories|Object Array| 

## Music Object
An Object Array which is only present during Challenge Events.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
musicId|Integer|81
eventId|Integer|24
seq|Integer|1
musicAchievements|Object Array| 
musicRankingRewards|Object Array| 

### Music Achievements
An Object Array of rewards when accomplished a task in a live.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
quantity|Integer|10000
resourceType|String|"coin"
musicId|Integer|81
eventId|Integer|24
achievementType|String|"full\_combo\_easy"

### Music Rank Rewards
An Object Array of rewards when reached a ranking range.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
quantity|Integer|1
fromRank|Integer|1
resourceType|String|"degree"
toRank|Integer|1
eventId|Integer|24
musicId|Integer|81
seq|Integer|253
resourceId|Integer|344

## Character Object
An Object Array which contains event characters.

*See: Character*

## Attribute Object
An Object Array which contains event attributes.

*See: Character*

## Challenge Costs Object
An Object Array which contains Challenge Live token fees.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
seq|Integer|1
cost|Integer|200
ratio|Integer|1
eventId|Integer|24

## Story Object
An Object Array which contains Event Story Data.

**Property Name**|**Key Type**|**Example**
:-----:|:-----:|:-----:
description|String|"イヴのフィンランドの友達が来日することになる。\nそれを知ったイヴは……？"
fullTitle|String|"オープニングシナリオ"
rewards|Object Array| 
eventId|Integer|24
displaySubtitle|String|"突然のメール"
assetBundleName|String|"event24-01"
displayTitle|String|"オープニング
bgAssetBundleName|String|"24\_0"
seq|String|"103"

#### Notes
* Data may vary depending on event type.
* `eventType` can be `story`, `challenge`, or `versus`(?)