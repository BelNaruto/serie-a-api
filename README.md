# Serie A API Documentation

## Overview

The **Serie A API** provides comprehensive access to Italian Serie A football data from ESPN. This unofficial API delivers real-time scores, team information, player statistics, standings, schedules, and more.

**Base URL:** `https://serie-a-api1.p.rapidapi.com`

**API Type:** RESTful API  
**Data Format:** JSON  


---

## Table of Contents

1. [Authentication](#authentication)
2. [Response Format](#response-format)
3. [Error Handling](#error-handling)
4. [Endpoints](#endpoints)
   - [General](#general)
   - [Games & Matches](#games--matches)
   - [Teams](#teams)
   - [Players](#players)
   - [League Information](#league-information)
5. [Rate Limiting](#rate-limiting)
6. [Code Examples](#code-examples)

---

## Authentication

This API is available on RapidAPI. You'll need to:

1. Sign up for a RapidAPI account at [rapidapi.com](https://rapidapi.com)
2. Subscribe to the [Serie A API](https://rapidapi.com/belchiorarkad-FqvHs2EDOtP/api/serie-a-api1)
3. Include your RapidAPI key in every request header:

```
X-RapidAPI-Key: YOUR_API_KEY
X-RapidAPI-Host: serie-a-api1.p.rapidapi.com
```

---

## Response Format

All successful responses follow this structure:

```json
{
  "success": true,
  "data": {
    // Response data here
  }
}
```

All responses are cached for 2 minutes to improve performance.

---

## Error Handling

### Error Response Format

```json
{
  "success": false,
  "error": {
    "message": "Error description",
    "code": "ERROR_CODE"
  }
}
```

### Common Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | MISSING_PARAMETER | Required parameter is missing |
| 400 | INVALID_PARAMETER | Parameter value is invalid |
| 404 | NOT_FOUND | Resource not found |
| 500 | UNKNOWN | Internal server error |

---

## Endpoints

### General

#### Root Endpoint

```
GET /
```

Returns API information.

**Response:**
```json
{
  "message": "Unofficial Serie A League Sport API - ESPN"
}
```

---

### Games & Matches

#### 1. Get Play-by-Play

```
GET /pbp
```

Get detailed play-by-play information for a specific game.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| gameId | string | Yes | Unique game identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/pbp?gameId=12345" \
  -H "X-RapidAPI-Key: YOUR_API_KEY" \
  -H "X-RapidAPI-Host: serie-a-api1.p.rapidapi.com"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "gameId": "12345",
    "plays": [
      {
        "time": "1'",
        "type": "kickoff",
        "description": "Match begins"
      }
    ]
  }
}
```

---

#### 2. Get Box Score

```
GET /boxscore
```

Get comprehensive box score statistics for a completed game.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| gameId | string | Yes | Unique game identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/boxscore?gameId=12345" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "gameId": "12345",
    "teams": {
      "home": {
        "name": "AC Milan",
        "score": 2,
        "statistics": {
          "possession": "58%",
          "shots": 15,
          "shotsOnTarget": 7
        }
      },
      "away": {
        "name": "Juventus",
        "score": 1,
        "statistics": {
          "possession": "42%",
          "shots": 10,
          "shotsOnTarget": 4
        }
      }
    }
  }
}
```

---

#### 3. Get Game Summary

```
GET /summary
```

Get a summary of game events, goals, cards, and substitutions.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| gameId | string | Yes | Unique game identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/summary?gameId=12345" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 4. Get Schedule

```
GET /schedule
```

Get the match schedule for a specific date.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| year | string | Yes | Year (YYYY) | - |
| month | string | No | Month (MM) | 01 |
| day | string | No | Day (DD) | 01 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/schedule?year=2024&month=11&day=15" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "date": "2024-11-15",
    "matches": [
      {
        "id": "12345",
        "homeTeam": "Inter Milan",
        "awayTeam": "Napoli",
        "time": "20:45",
        "venue": "San Siro"
      }
    ]
  }
}
```

**Note:** If the link in the response doesn't contain the base URL, remember that the base URL is `https://espn.com`

---

#### 5. Get Scoreboard

```
GET /scoreboard
```

Get live scores and game results for a specific date.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| year | string | Yes | Year (YYYY) | - |
| month | string | No | Month (MM) | 01 |
| day | string | No | Day (DD) | 01 |
| limit | number | No | Number of results | 100 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/scoreboard?year=2024&month=11&day=15&limit=50" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

### Teams

#### 6. Get Team List

```
GET /team/list
```

Get a list of all Serie A teams.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| limit | number | No | Number of teams to return | 400 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/list?limit=20" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "teams": [
      {
        "id": "110",
        "name": "AC Milan",
        "abbreviation": "MIL",
        "logo": "https://..."
      },
      {
        "id": "111",
        "name": "Inter Milan",
        "abbreviation": "INT",
        "logo": "https://..."
      }
    ]
  }
}
```

---

#### 7. Get Team Info

```
GET /team/info
```

Get detailed information about a specific team.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| teamId | string | Yes | Unique team identifier (e.g., "110") |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/info?teamId=110" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "id": "110",
    "name": "AC Milan",
    "founded": "1899",
    "stadium": "San Siro",
    "capacity": 75923,
    "manager": "Stefano Pioli",
    "location": "Milan, Italy"
  }
}
```

---

#### 8. Get Team Roster

```
GET /team/roster
```

Get the current roster of players for a team.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| teamId | string | Yes | Unique team identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/roster?teamId=110" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 9. Get Team Performance

```
GET /team/perfomance
```

Get team performance metrics and statistics.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| teamId | string | Yes | Unique team identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/perfomance?teamId=110" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 10. Get Team Statistics - Discipline

```
GET /team/statistic/discipline
```

Get team discipline statistics (cards, fouls, etc.).

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| teamId | string | Yes | Unique team identifier | - |
| season | string | No | Season year | 2023 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/statistic/discipline?teamId=110&season=2024" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "teamId": "110",
    "season": "2024",
    "yellowCards": 45,
    "redCards": 3,
    "foulsCommitted": 287,
    "foulsDrawn": 312
  }
}
```

---

#### 11. Get Team Statistics - Scoring

```
GET /team/statistic/scoring
```

Get team scoring statistics.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| teamId | string | Yes | Unique team identifier | - |
| season | string | Yes | Season year | 2023 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/statistic/scoring?teamId=110&season=2024" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 12. Get Team Transfers

```
GET /team/transfers
```

Get team transfer history.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| teamId | string | Yes | Unique team identifier | - |
| season | string | Yes | Season year | 2023 |
| limit | string | No | Number of results | 100 |
| page | string | No | Page number | 1 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/transfers?teamId=110&season=2024&limit=20&page=1" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 13. Get Team Results

```
GET /team/results
```

Get team match results for a specific season.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| teamId | string | Yes | Unique team identifier | - |
| season | string | Yes | Season year | 2019 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/team/results?teamId=110&season=2024" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

### Players

#### 14. Get Player Overview

```
GET /player/overview
```

Get general overview of a player.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| playerId | string | Yes | Unique player identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/player/overview?playerId=45678" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 15. Get Player Biography

```
GET /player/bio
```

Get detailed biographical information about a player.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| playerId | string | Yes | Unique player identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/player/bio?playerId=45678" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "id": "45678",
    "name": "Rafael Leão",
    "birthDate": "1999-06-10",
    "nationality": "Portugal",
    "position": "Forward",
    "height": "188 cm",
    "weight": "84 kg"
  }
}
```

---

#### 16. Get Player Statistics

```
GET /player/statistic
```

Get comprehensive statistics for a player.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| playerId | string | Yes | Unique player identifier |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/player/statistic?playerId=45678" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "playerId": "45678",
    "appearances": 28,
    "goals": 12,
    "assists": 8,
    "yellowCards": 3,
    "redCards": 0,
    "minutesPlayed": 2340
  }
}
```

---

#### 17. Get Player Seasons

```
GET /player/season
```

Get season history for a player.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| playerId | string | Yes | Unique player identifier | - |
| page | string | No | Page number | 1 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/player/season?playerId=45678&page=1" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 18. Get Player Leagues

```
GET /player/leagues
```

Get all leagues a player has participated in.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| playerId | string | Yes | Unique player identifier | - |
| page | string | No | Page number | 1 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/player/leagues?playerId=45678" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

### League Information

#### 19. Get Standings

```
GET /standings
```

Get current league standings.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| year | string | Yes | Season year | - |
| group | string | No | Group type: `league`, `conference`, or `division` | league |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/standings?year=2024&group=league" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "season": "2024",
    "standings": [
      {
        "rank": 1,
        "team": "Inter Milan",
        "played": 12,
        "won": 9,
        "drawn": 2,
        "lost": 1,
        "points": 29,
        "goalsFor": 28,
        "goalsAgainst": 10
      }
    ]
  }
}
```

---

#### 20. Get Tables

```
GET /tables
```

Get league tables for a specific season.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| season | string | Yes | Season year | 2023 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/tables?season=2024" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

---

#### 21. Get News

```
GET /news
```

Get latest Serie A news and articles.

**Parameters:**

| Parameter | Type | Required | Description | Default |
|-----------|------|----------|-------------|---------|
| limit | string | No | Number of articles | 23 |

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/news?limit=10" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "articles": [
      {
        "id": "1",
        "title": "Inter Milan extends lead at top",
        "description": "Inter secured another victory...",
        "published": "2024-11-15T18:30:00Z",
        "url": "https://espn.com/..."
      }
    ]
  }
}
```

---

#### 22. Get Injuries

```
GET /injuries
```

Get current injury reports for all teams.

**Example Request:**
```bash
curl -X GET "https://serie-a-api1.p.rapidapi.com/api/injuries" \
  -H "X-RapidAPI-Key: YOUR_API_KEY"
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "injuries": [
      {
        "player": "Player Name",
        "team": "AC Milan",
        "injury": "Hamstring strain",
        "status": "Out",
        "expectedReturn": "2024-12-01"
      }
    ]
  }
}
```

---

## Rate Limiting

- API responses are cached for 2 minutes
- Rate limits may apply based on your RapidAPI subscription tier
- Check your RapidAPI dashboard for specific limits

---

## Code Examples

### JavaScript (Fetch API)

```javascript
const options = {
  method: 'GET',
  headers: {
    'X-RapidAPI-Key': 'YOUR_API_KEY',
    'X-RapidAPI-Host': 'serie-a-api1.p.rapidapi.com'
  }
};

fetch('https://serie-a-api1.p.rapidapi.com/api/team/info?teamId=110', options)
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(err => console.error(err));
```

### JavaScript (Axios)

```javascript
const axios = require('axios');

const options = {
  method: 'GET',
  url: 'https://serie-a-api1.p.rapidapi.com/api/standings',
  params: {year: '2024', group: 'league'},
  headers: {
    'X-RapidAPI-Key': 'YOUR_API_KEY',
    'X-RapidAPI-Host': 'serie-a-api1.p.rapidapi.com'
  }
};

axios.request(options)
  .then(response => console.log(response.data))
  .catch(error => console.error(error));
```

### Python

```python
import requests

url = "https://serie-a-api1.p.rapidapi.com/api/scoreboard"
querystring = {"year":"2024","month":"11","day":"15"}

headers = {
    "X-RapidAPI-Key": "YOUR_API_KEY",
    "X-RapidAPI-Host": "serie-a-api1.p.rapidapi.com"
}

response = requests.get(url, headers=headers, params=querystring)
print(response.json())
```

### Node.js

```javascript
const https = require('https');

const options = {
  method: 'GET',
  hostname: 'your-api-domain.com',
  path: '/api/team/roster?teamId=110',
  headers: {
    'X-RapidAPI-Key': 'YOUR_API_KEY',
    'X-RapidAPI-Host': 'serie-a-api1.p.rapidapi.com'
  }
};

const req = https.request(options, res => {
  const chunks = [];
  
  res.on('data', chunk => chunks.push(chunk));
  
  res.on('end', () => {
    const body = Buffer.concat(chunks);
    console.log(body.toString());
  });
});

req.end();
```

### PHP

```php
<?php

$curl = curl_init();

curl_setopt_array($curl, [
  CURLOPT_URL => "https://serie-a-api1.p.rapidapi.com/api/team/info?teamId=110",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_HTTPHEADER => [
    "X-RapidAPI-Key: YOUR_API_KEY",
    "X-RapidAPI-Host: serie-a-api1.p.rapidapi.com"
  ],
]);

$response = curl_exec($curl);
$err = curl_error($curl);

curl_close($curl);

if ($err) {
  echo "cURL Error: " . $err;
} else {
  echo $response;
}
?>
```

### cURL

```bash
curl -X GET \
  'https://serie-a-api1.p.rapidapi.com/api/schedule?year=2024&month=11&day=15' \
  -H 'X-RapidAPI-Key: YOUR_API_KEY' \
  -H 'X-RapidAPI-Host: serie-a-api1.p.rapidapi.com'
```

---

## Best Practices

1. **Cache responses**: The API already caches for 2 minutes, but consider client-side caching for frequently accessed data
2. **Handle errors gracefully**: Always check for `success: false` in responses
3. **Use appropriate parameters**: Ensure all required parameters are provided
4. **Respect rate limits**: Monitor your API usage to stay within limits
5. **Validate IDs**: Make sure team IDs and player IDs exist before making requests

---

## Common Use Cases

### Building a Live Score Widget

```javascript
async function getLiveScores() {
  const today = new Date();
  const year = today.getFullYear();
  const month = String(today.getMonth() + 1).padStart(2, '0');
  const day = String(today.getDate()).padStart(2, '0');
  
  const response = await fetch(
    `https://serie-a-api1.p.rapidapi.com/api/scoreboard?year=${year}&month=${month}&day=${day}`,
    {
      headers: {
        'X-RapidAPI-Key': 'YOUR_API_KEY',
        'X-RapidAPI-Host': 'serie-a-api1.p.rapidapi.com'
      }
    }
  );
  
  const data = await response.json();
  return data.data;
}
```

### Getting Team Statistics

```javascript
async function getFullTeamData(teamId, season = '2024') {
  const [info, roster, discipline, scoring] = await Promise.all([
    fetch(`/api/team/info?teamId=${teamId}`),
    fetch(`/api/team/roster?teamId=${teamId}`),
    fetch(`/api/team/statistic/discipline?teamId=${teamId}&season=${season}`),
    fetch(`/api/team/statistic/scoring?teamId=${teamId}&season=${season}`)
  ]);
  
  return {
    info: await info.json(),
    roster: await roster.json(),
    discipline: await discipline.json(),
    scoring: await scoring.json()
  };
}
```

---

## Support

For issues, questions, or feature requests:
- Check the RapidAPI marketplace page
- Review this documentation
- Contact us through RapidAPI
- contact us on Telegram: @pintoflow

---



