start_game
---
```JSONC
{
  "type": "info",
  "cause": "start_game",
  "players": [
    {"intra_id": "yonshin", "photo_id": 0},
    {"intra_id": "yonshin", "photo_id": 0},
    {"intra_id": "yonshin", "photo_id": 0},
    {"intra_id": "yonshin", "photo_id": 0}
  ]
}
``````

start_session
---
```JSONC
{
  "type": "info",
  "cause": "start_session",
  "tag": "round_2_1",
  "players": [
    {"intra_id": "yonshin", "photo_id": 0},
    {"intra_id": "yonshin", "photo_id": 0}
  ]
}
``````

end_session
---
```JSONC
{
  "type": "info",
  "cause": "end_session",
  "play_time": 18.451750993728638, // sec
  "tag": "round_2_1", // 2'nd round 1'st session
  "result": [
    {
      "intra_id": "yonshin",
      "photo_id": 0,
      "score": 3,
      "hit": 3
    },
    {
      "intra_id": "minjungk",
      "photo_id": 0,
      "score": 0,
      "hit": 3
    }
  ]
}
``````

end_game
---
```JSONC
{
  "type": "info",
  "cause": "end_game"
}
```

end_game_confirm
---
```JSONC
{
  "type": "info",
  "cause": "end_game_confirm"
}
```