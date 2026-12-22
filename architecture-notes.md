## Architecture

### Core Data Flow

```
Combat Turn Change (updateCombat hook)
    → Show AI Turn Offer Dialog
    → User accepts → Initialize turnState flag on actor
    → gatherGameState() - Collect full combat context
    → craftSingleActionPrompt() - Build LLM prompt
    → callLLM() - API request to LLM provider
    → parseLLMSuggestion() - Parse response
    → Display suggestion with action buttons
    → User confirms/skips → Loop until turn ends
    → Generate turn summary
```

### Flag-Based State Management

The module stores state using Foundry's flag system on documents:

```javascript
const FLAGS = {
    DESIGNATIONS: 'designations',     // Combat-level: friendly/enemy status
    TURN_STATE: 'turnState',          // Actor-level: actions, MAP, history
    IS_PROCESSING: 'isProcessing',    // Actor-level: turn processing state
    CACHED_STRIKES: 'cachedStrikes',  // Actor-level: strike data cache
    PERMANENT_NOTES: 'permanentNotes' // Actor-level: persistent AI behavior notes
}
```

Access flags via: `document.getFlag(MODULE_ID, FLAGS.FLAG_NAME)`

### Key Functions

**Main workflow (`scripts/main.js`):**
- `requestNextAISuggestion()` (line ~2049) - Orchestrates getting next AI suggestion
- `gatherGameState()` (line ~2807) - Collects full combat context for prompt
- `craftSingleActionPrompt()` (line ~4525) - Builds system prompt for LLM
- `callLLM()` (line ~5100) - Makes API call to LLM provider
- `parseLLMSuggestion()` (line ~5153) - Parses LLM JSON response

**Event handlers (UI button clicks):**
- `_onAcceptControlClick()` - Accept AI turn control
- `_onConfirmActionClick()` - Confirm suggested action
- `_onSkipActionClick()` - Skip/reject suggestion
- `_onEndTurnClick()` - End combatant turn
- `_onCastSpellClick()` / `_onExecuteStrikeClick()` - Execute spell/attack

**PF2e data extraction:**
- `getNumericRange()` - Extract range from abilities/weapons
- `summarizeAbilityDetails()` - Clean HTML descriptions for prompts
- `parseActionCostValue()` - Parse PF2e action costs
- `isSpellAvailable()` / `isAbilityOnCooldown()` - Resource tracking

### Foundry Integration Points

**Hooks used:**
- `init` / `ready` - Module initialization and settings registration
- `updateCombat` - Detect turn changes, trigger AI offers
- `renderCombatTracker` - Add designation UI to combat tracker
- `deleteCombat` / `deleteCombatant` - Cleanup flags
- `renderChatMessage` - Auto-scroll chat, attach button handlers
- `renderActorSheetPF2eCharacter` - Add AI Notes button to character sheets
- `getActorSheetHeaderButtons` - Add header buttons to sheets

**Settings (registered in `registerSettings()` at line ~5739):**
- `apiKey` - LLM API key (secret)
- `llmEndpoint` - API URL (default: OpenAI)
- `aiModel` - Model identifier (default: gpt-4o)
- `showOfferToPlayers` - Visibility toggle
- `includeReactionsInPrompt` - Include reactions in prompts
- `whisperTurnSummary` - GM-only summaries
