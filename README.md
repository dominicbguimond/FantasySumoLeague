
# 🏆 Makuuchi Sumo Tournament Tracker

An automated **Google Sheets and Google Apps Script** system for tracking Japan's professional sumo tournaments (Honbasho).

This project connects to the [Sumo API](https://www.sumo-api.com/) to retrieve tournament schedules, wrestler rankings, daily match results, and tournament prizes.

---

## ✨ Features

### 🥋 Tournament Management

- Automatically identifies previous, current, and upcoming tournaments.
- Retrieves tournament start and end dates.
- Uses YYYYMM tournament identifiers.
- Handles year transitions automatically.

### 📊 Makuuchi Banzuke

- Retrieves official Makuuchi rankings.
- Combines East and West wrestler lists.
- Sorts wrestlers by official ranking values.
- Converts full rankings into compact abbreviations.

### 📅 Daily Tournament Results

- Retrieves daily match results.
- Tracks all 15 tournament days.
- Records wins and losses.
- Handles Fusensho (default victories).
- Detects Kyujo (withdrawals).
- Supports wrestler returns after withdrawal.
- Calculates total wins and losses.

### 🏅 Tournament Prizes

Automatically tracks:

| Prize | Description | Points |
|---|---|---:|
| Yusho | Tournament championship | 3 |
| Perfect Yusho | Undefeated championship | 4 |
| Jun-Yusho | Runner-up | 2 |
| Special Prize | Special performance award | 1 |
| Kinboshi | Maegashira defeats Yokozuna | 1 |

### ⚙️ Automated Updates

- Runs once daily.
- Scheduled for approximately 8:00 AM Eastern.
- Automatically identifies relevant tournaments.
- Prevents overlapping executions.
- Updates rosters, results, and prizes.

---

## 🛠 Requirements

- Google account
- Google Sheets
- Google Apps Script
- Internet connection
- Access to the public Sumo API

### Technologies

| Technology | Purpose |
|---|---|
| Google Sheets | Tournament data storage |
| Google Apps Script | Automation |
| JavaScript | Data processing |
| Sumo API | Tournament information |

---

## 🚀 Installation

### Step 1: Create a Google Spreadsheet

1. Open [Google Sheets](https://sheets.google.com/).
2. Create a new spreadsheet.
3. Create three worksheets:

   - `Banzuke`
   - `Torikumi`
   - `Prize`

### Step 2: Open Google Apps Script

1. Select **Extensions**.
2. Select **Apps Script**.
3. Open the Apps Script editor.

### Step 3: Add the Project Code

1. Copy the complete JavaScript implementation.
2. Paste it into the Apps Script editor.
3. Save the project.

You can keep everything in one `.gs` file or separate the functions into multiple files.

### Step 4: Configure the Timezone

At the beginning of the script:

```javascript
const TIMEZONE = "America/New_York";
```

Set the Apps Script project timezone to `America/New_York` as well.

### Step 5: Configure the Spreadsheet

The supplied implementation uses:

```javascript
SpreadsheetApp.getActiveSpreadsheet()
```

Therefore, the script should be bound to the spreadsheet you want to update.

---

## 📑 Google Sheets Layout

### Banzuke Worksheet

| Column | Description |
|---|---|
| A | Wrestler ranking |
| B | Wrestler name |

### Torikumi Worksheet

| Column | Description |
|---|---|
| B | Wrestler name (managed separately) |
| C–Q | Daily results (Days 1–15) |
| R | Playoff wins |
| T | Total wins |
| V | Total losses |

### Prize Worksheet

| Column | Description |
|---|---|
| C | Championship / Runner-up points |
| D | Special Prize points |
| E | Kinboshi points |

All three worksheets should maintain the same wrestler ordering.

---

## 🔄 How It Works

The script automatically identifies three tournament candidates:

1. Previous tournament.
2. Current tournament.
3. Next tournament.

It then checks tournament dates and determines which updates are required.

```text
             Sumo API
                 |
                 v
       Tournament Information
                 |
                 v
        Identify Basho Dates
                 |
                 v
        Determine Update Window
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Banzuke  Torikumi  Prizes
        |        |        |
        v        v        v
      Roster   Results  Awards
        |        |        |
        +--------+--------+
                 |
                 v
          Google Sheets
```

### Tournament Update Schedule

| Update | Execution Window |
|---|---|
| Roster | 14 days before tournament through opening day |
| Results | Tournament start through 7 days after tournament end |
| Prizes | Tournament end through 7 days afterward |

---

## 📚 Function Reference

### Tournament Management

| Function | Description |
|---|---|
| `getBashoCandidates()` | Calculates tournament IDs |
| `getBashoData()` | Retrieves tournament information |

### Roster Management

| Function | Description |
|---|---|
| `fillMakuuchiRoster()` | Populates the Makuuchi roster |

### Daily Results

| Function | Description |
|---|---|
| `fillMakuuchiDailyResults()` | Retrieves and processes daily results |

### Prize Management

| Function | Description |
|---|---|
| `fillMakuuchiPrizes()` | Calculates tournament prizes |

### Automation

| Function | Description |
|---|---|
| `createMakuuchiSchedule()` | Creates the daily trigger |
| `runMakuuchiScheduledUpdates()` | Runs scheduled updates |

---

## ▶️ Running the Script

### Manual Execution

You can execute the following functions from the Apps Script editor.

**Populate the roster:**

```javascript
fillMakuuchiRoster("202611");
```

**Retrieve daily results:**

```javascript
fillMakuuchiDailyResults("202611");
```

**Calculate tournament prizes:**

```javascript
fillMakuuchiPrizes("202611");
```

### Run Everything

```javascript
function testAll() {
  const bashoId = "202611";

  fillMakuuchiRoster(bashoId);
  fillMakuuchiDailyResults(bashoId);
  fillMakuuchiPrizes(bashoId);
}
```

---

## ⏰ Automated Scheduling

Run the following function once:

```javascript
createMakuuchiSchedule();
```

This creates a daily time-based trigger.

| Setting | Value |
|---|---|
| Frequency | Daily |
| Scheduled hour | 8:00 AM |
| Timezone | America/New_York |
| Controller | `runMakuuchiScheduledUpdates` |

Google Apps Script executes the trigger approximately within the selected hour.

### Execution Protection

The scheduled controller uses:

```javascript
LockService.getScriptLock()
```

This prevents overlapping executions from processing the spreadsheet simultaneously.

---

## 🧮 Tournament Scoring Logic

### Daily Results

| Value | Meaning |
|---|---|
| `1` | Win |
| `0` | Loss |
| Blank | No recorded result |

### Fusensho

A default victory is recorded as a win for the recipient and a loss for the absent opponent.

### Kyujo

The script identifies withdrawals and applies losses to subsequent missed days unless an actual completed match result exists.

This allows wrestlers to return after withdrawal without having their actual results overwritten.

### Playoff Results

Playoff victories are retrieved separately from regular tournament results and recorded in column R.

### Kinboshi

A Kinboshi is recorded when a Maegashira wrestler defeats a Yokozuna in a completed match.

Default victories are excluded.

---

## 🧪 Testing

### Test Tournament Calculations

```javascript
testBashoCandidates();
```

### Test Tournament API

```javascript
testBashoAPI();
```

### Test Banzuke API

```javascript
testBanzukeAPI();
```

### Test Individual Functions

```javascript
testMakuuchiRoster();
testMakuuchiDailyResults();
testMakuuchiPrizes();
```

### Test Everything

```javascript
testAll();
```

---

## ⚠️ Troubleshooting

| Problem | Possible Solution |
|---|---|
| Missing Basho ID | Supply a valid YYYYMM identifier |
| Banzuke sheet not found | Check the worksheet name |
| Torikumi sheet not found | Check the worksheet name |
| No wrestlers found | Check API availability and tournament ID |
| HTTP 404 | Requested API data may not be available |
| Incorrect spreadsheet rows | Verify wrestler ordering across worksheets |
| Script execution timeout | Review API request volume and Apps Script limits |

---

## 🌐 API Endpoints

This project uses the public [Sumo API](https://www.sumo-api.com/).

| Endpoint | Purpose |
|---|---|
| `/api/basho/{bashoId}` | Tournament information |
| `/api/basho/{bashoId}/banzuke/Makuuchi` | Makuuchi rankings |
| `/api/basho/{bashoId}/torikumi/Makuuchi/{day}` | Daily matches |

Example:

```text
https://www.sumo-api.com/api/basho/202611
```

---

## 📝 Implementation Notes

- The `SPREADSHEET_ID` constant is declared but is not currently used.
- The Apps Script project should be bound to the target spreadsheet.
- Wrestler ordering must remain consistent across worksheets.
- Torikumi wrestler names are not currently populated by the daily results function.
- API errors should be monitored through Apps Script execution logs.
- Scheduled triggers run approximately within the selected hour.

---

## 📄 License

Provided as an open-source-style implementation for personal, educational, and sumo statistics tracking purposes.

Review the Sumo API terms of use before redistributing API-derived data.

---

## 🥋 Acknowledgments

- [Sumo API](https://www.sumo-api.com/)
- [Google Apps Script](https://developers.google.com/apps-script)
- The professional sumo wrestling community

**Enjoy tracking professional sumo!** 🏆
