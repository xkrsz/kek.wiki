# Routes
## API Routes
### `/api/summoner/champion-mastery/:region/:id`:
```js
response = {
  success: Boolean,
  championMastery: Object,
  createdAt: Date,
  updatedAt: Date
}
championMastery = {
  totalPoints: Number      // Summed points earned with every champion played
  rolesPoints: {           // Points earned playing each role (note that a champion can be assigned to multiple roles)
    Assassin: Number,
    Fighter: Number,
    Mage: Number,
    Marksman: Number,
    Support: Number,
    Tank: Number
  }
  champions: [Object]
champions = [{
  championId: Number,
  championLevel: Number,
  championPoints: Number,
  championPointsSinceLastLevel: Number,
  championPointsUntilNextLevel: Number,
  chestGranted: Boolean,
  highestGrade: String,
  championName: String
}]
```

## App routes
### `/summoner/:region/:key`

Summoner profile page showing all summoner data