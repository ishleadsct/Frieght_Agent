# Frieght Agent - UX Wireframes & Copy Specification

## Brand Guidelines
- **Brand Name**: Frieght Agent
- **Tone**: Concise, professional but approachable
- **Voice**: Helpful assistant that understands freight industry needs
- **Accessibility Standard**: WCAG AA compliance throughout

---

## 1. Onboarding Screens

### Purpose
Guide new users through app setup, provider connections, and preference configuration to deliver immediate value.

### Screen 1.1: Welcome
```
┌─────────────────────────────────────────┐
│ [🚛] FRIEGHT AGENT                      │
│                                         │
│     Your intelligent freight partner    │
│                                         │
│  Find better loads faster with smart    │
│  alerts, automated searches, and        │
│  personalized recommendations.          │
│                                         │
│  ┌─────────────────────────────────────┐│
│  │          Get Started                ││
│  └─────────────────────────────────────┘│
│                                         │
│         Already have an account?        │
│              Sign In                    │
│                                         │
│  By continuing, you agree to our        │
│  Terms of Service and Privacy Policy    │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Welcome to Frieght Agent"
- Subtitle: "Your intelligent freight partner"
- Body: "Find better loads faster with smart alerts, automated searches, and personalized recommendations."
- Primary CTA: "Get Started"
- Secondary CTA: "Sign In"

**Accessibility Notes:**
- Header logo has alt text: "Frieght Agent truck logo"
- Color contrast ratio 4.5:1 minimum for all text
- Touch targets minimum 44dp
- Screen reader announces: "Welcome screen, get started with Frieght Agent"

### Screen 1.2: Account Setup
```
┌─────────────────────────────────────────┐
│ ← Step 1 of 3: Create Account           │
│                                         │
│ Let's set up your Frieght Agent account │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Full Name                           │ │
│ │ [John Smith                       ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Email Address                       │ │
│ │ [john@example.com                 ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Phone Number (Optional)             │ │
│ │ [(555) 123-4567                   ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│  ☐ I want SMS alerts for high-value    │
│     loads (standard rates apply)       │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Continue                │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [○○○] Progress indicator               │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 1 of 3: Create Account"
- Description: "Let's set up your Frieght Agent account"
- Field Labels: "Full Name", "Email Address", "Phone Number (Optional)"
- Checkbox: "I want SMS alerts for high-value loads (standard rates apply)"
- CTA: "Continue"

**Accessibility Notes:**
- Form labels properly associated with inputs
- Required fields marked with asterisk and announced by screen reader
- Input validation with clear error messages
- Progress indicator announces current step

### Screen 1.3: Equipment & Preferences
```
┌─────────────────────────────────────────┐
│ ← Step 2 of 3: Your Equipment           │
│                                         │
│ Tell us about your truck so we can find │
│ the best matching loads.                │
│                                         │
│ Equipment Type                          │
│ ┌─────────────────────────────────────┐ │
│ │ [Dry Van            ▼]             │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Home Base                               │
│ ┌─────────────────────────────────────┐ │
│ │ [Dallas, TX         ▼]             │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Preferred Regions (Select up to 3)     │
│ ☑ Southwest    ☐ Southeast             │
│ ☐ Midwest      ☑ West Coast            │
│ ☐ Northeast    ☐ Canada                │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Continue                │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●○○] Progress indicator               │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 2 of 3: Your Equipment"
- Description: "Tell us about your truck so we can find the best matching loads."
- Field Labels: "Equipment Type", "Home Base", "Preferred Regions (Select up to 3)"
- Options: Equipment types (Dry Van, Reefer, Flatbed, etc.), Regions
- CTA: "Continue"

**Accessibility Notes:**
- Dropdown menus keyboard navigable
- Checkboxes grouped with fieldset and legend
- Selected regions announced by screen reader
- Clear indication of selection limits

### Screen 1.4: Connect Load Boards
```
┌─────────────────────────────────────────┐
│ ← Step 3 of 3: Connect Load Boards      │
│                                         │
│ Connect your load board accounts to     │
│ start finding loads automatically.      │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] DAT Load Board                 │ │
│ │      Connect Account    [Connect] ▶ │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] Truckstop.com                  │ │
│ │      Connect Account    [Connect] ▶ │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] 123Loadboard                   │ │
│ │      Connect Account    [Connect] ▶ │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │        Skip for Now                 │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │        Start Using App              │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●○] Progress indicator               │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 3 of 3: Connect Load Boards"
- Description: "Connect your load board accounts to start finding loads automatically."
- Provider Cards: "DAT Load Board", "Truckstop.com", "123Loadboard"
- CTAs: "Connect", "Skip for Now", "Start Using App"

**Accessibility Notes:**
- Provider cards have clear focus indicators
- Connection status announced to screen readers
- Skip option clearly available for users without accounts
- Final CTA clearly indicates completion

---

## 2. Settings → Connections

### Purpose
Manage multiple load board provider connections with secure authentication and connection testing.

### Screen 2.1: Connections Overview
```
┌─────────────────────────────────────────┐
│ ← Settings                              │
│                                         │
│ Connections                             │
│ Manage your load board accounts         │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ ✅ DAT Load Board                   │ │
│ │    Connected • Last sync: 2m ago    │ │
│ │    john.doe@email.com               │ │
│ │                        [Edit] [⚙️] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ ❌ Truckstop.com                    │ │
│ │    Connection failed • 1h ago       │ │
│ │    Authentication expired           │ │
│ │                   [Reconnect] [⚙️] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ ⚪ 123Loadboard                     │ │
│ │    Not connected                    │ │
│ │    Add this provider                │ │
│ │                     [Connect] [⚙️] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │        + Add New Provider           │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Connections"
- Subtitle: "Manage your load board accounts"
- Connection Status: "Connected • Last sync: 2m ago", "Connection failed • 1h ago", "Not connected"
- Error Messages: "Authentication expired", "Add this provider"
- CTAs: "Edit", "Reconnect", "Connect", "Add New Provider"

**Accessibility Notes:**
- Connection status icons have text alternatives: "Connected", "Failed", "Not connected"
- Each provider card is a semantically grouped region
- Error states clearly communicated to screen readers
- Settings icon has label "Provider settings"

### Screen 2.2: Add Provider
```
┌─────────────────────────────────────────┐
│ ← Connections                           │
│                                         │
│ Add Load Board Provider                 │
│                                         │
│ Select your load board provider:        │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] DAT Load Board                 │ │
│ │      Most popular • OAuth secure    │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] Truckstop.com                  │ │
│ │      API Key required               │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] 123Loadboard                   │ │
│ │      Username & Password            │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] Sylectus                       │ │
│ │      Premium tier required          │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ [🔗] Other Provider                 │ │
│ │      Custom API configuration       │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Don't see your provider? Contact       │
│ support to request integration.         │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Add Load Board Provider"
- Instructions: "Select your load board provider:"
- Provider Descriptions: "Most popular • OAuth secure", "API Key required", "Username & Password", "Premium tier required", "Custom API configuration"
- Help Text: "Don't see your provider? Contact support to request integration."

**Accessibility Notes:**
- Each provider option is a button with clear description
- Authentication method clearly indicated for each provider
- Contact support link properly labeled
- Keyboard navigation between provider options

### Screen 2.3: Provider Authentication
```
┌─────────────────────────────────────────┐
│ ← Add Provider                          │
│                                         │
│ Connect DAT Load Board                  │
│                                         │
│ We'll securely connect to your DAT     │
│ account using OAuth 2.0. Your login    │
│ credentials are never stored.           │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Connection Name                     │ │
│ │ [My DAT Account                   ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Permissions we'll request:              │
│ • Read load listings                    │
│ • Access your saved searches           │
│ • View broker information              │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │     Connect to DAT Load Board       │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Cancel                  │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ 🔒 Your data is encrypted and secure   │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Connect DAT Load Board"
- Security Message: "We'll securely connect to your DAT account using OAuth 2.0. Your login credentials are never stored."
- Field Label: "Connection Name"
- Permissions List: "Read load listings", "Access your saved searches", "View broker information"
- CTAs: "Connect to DAT Load Board", "Cancel"
- Security Note: "🔒 Your data is encrypted and secure"

**Accessibility Notes:**
- Security information prominently displayed and read by screen readers
- Permissions list properly formatted as bulleted list
- Connection name field has descriptive label
- Security icon has meaningful alt text

---

## 3. Preferences Wizard

### Purpose
Configure user preferences for load matching, alert criteria, and notification settings through guided setup.

### Screen 3.1: Preferences Welcome
```
┌─────────────────────────────────────────┐
│                                    [×]  │
│                                         │
│      🎯 Personalize Your Experience     │
│                                         │
│  Let's set up your preferences to       │
│  deliver the most relevant loads and    │
│  alerts for your business.              │
│                                         │
│  This will take about 2 minutes and     │
│  you can change these anytime.          │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │        Let's Get Started            │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │         Maybe Later                 │ │
│ └─────────────────────────────────────┘ │
│                                         │
│  [○○○○] 4 quick steps                  │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "🎯 Personalize Your Experience"
- Description: "Let's set up your preferences to deliver the most relevant loads and alerts for your business."
- Time Estimate: "This will take about 2 minutes and you can change these anytime."
- CTAs: "Let's Get Started", "Maybe Later"
- Progress: "[○○○○] 4 quick steps"

**Accessibility Notes:**
- Close button clearly labeled "Close preferences wizard"
- Emoji has alt text "Target icon for personalization"
- Time estimate helps users plan interaction
- Progress indicator shows total steps

### Screen 3.2: Rate Preferences
```
┌─────────────────────────────────────────┐
│ ← Step 1 of 4: Rate Preferences         │
│                                         │
│ What's your target rate per mile?       │
│                                         │
│ Minimum Rate ($/mile)                   │
│ ┌─────────────────────────────────────┐ │
│ │ [$2.00                            ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Target Rate ($/mile)                    │
│ ┌─────────────────────────────────────┐ │
│ │ [$2.50                            ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Maximum Deadhead Miles                  │
│ ┌─────────────────────────────────────┐ │
│ │ [50                               ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ℹ️ We'll prioritize loads that meet     │
│   these criteria in your alerts.       │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Next                    │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●○○○] Step 1 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 1 of 4: Rate Preferences"
- Question: "What's your target rate per mile?"
- Field Labels: "Minimum Rate ($/mile)", "Target Rate ($/mile)", "Maximum Deadhead Miles"
- Help Text: "ℹ️ We'll prioritize loads that meet these criteria in your alerts."
- CTA: "Next"

**Accessibility Notes:**
- Numeric input fields with proper input type
- Help text associated with form fields
- Currency symbol included in field labels
- Step progress clearly announced

### Screen 3.3: Geographic Preferences
```
┌─────────────────────────────────────────┐
│ ← Step 2 of 4: Where You Operate        │
│                                         │
│ Select your preferred operating regions │
│                                         │
│ Primary Regions (Select 1-3)           │
│ ☑ Southwest (TX, NM, AZ, NV)           │
│ ☐ Southeast (FL, GA, AL, SC, NC)       │
│ ☐ Midwest (IL, IN, OH, MI, WI)         │
│ ☑ West Coast (CA, OR, WA)              │
│ ☐ Northeast (NY, PA, NJ, CT, MA)       │
│ ☐ Mountain West (CO, UT, MT, WY)       │
│ ☐ Canada                               │
│                                         │
│ Avoid These Areas (Optional)            │
│ ☐ New York City Metro                  │
│ ☐ Los Angeles Metro                    │
│ ☐ Chicago Metro                        │
│ ☑ Canada (no authority)                │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Next                    │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●○○] Step 2 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 2 of 4: Where You Operate"
- Instructions: "Select your preferred operating regions"
- Section Headers: "Primary Regions (Select 1-3)", "Avoid These Areas (Optional)"
- Region Labels: Include state abbreviations in parentheses
- Avoid Reasons: "(no authority)" for context

**Accessibility Notes:**
- Checkbox groups properly labeled with fieldset/legend
- Selection limits clearly indicated
- State abbreviations help screen reader users
- Optional sections clearly marked

### Screen 3.4: Alert Preferences
```
┌─────────────────────────────────────────┐
│ ← Step 3 of 4: Alert Preferences        │
│                                         │
│ When should we notify you?              │
│                                         │
│ High-Value Load Alerts                  │
│ ☑ Push notifications                   │
│ ☑ SMS alerts (carrier rates apply)     │
│                                         │
│ Daily Digests                          │
│ ☑ Morning summary (7:00 AM)            │
│ ☑ Evening summary (7:00 PM)            │
│                                         │
│ Quiet Hours                            │
│ No notifications between               │
│ [10:00 PM] and [6:00 AM]              │
│                                         │
│ Weekend Notifications                   │
│ ☐ Send alerts on weekends              │
│                                         │
│ ℹ️ You can customize these settings     │
│   anytime in your profile.             │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Next                    │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●●○] Step 3 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 3 of 4: Alert Preferences"
- Question: "When should we notify you?"
- Section Headers: "High-Value Load Alerts", "Daily Digests", "Quiet Hours", "Weekend Notifications"
- Options: "Push notifications", "SMS alerts (carrier rates apply)", "Morning summary (7:00 AM)", "Evening summary (7:00 PM)", "Send alerts on weekends"
- Help Text: "ℹ️ You can customize these settings anytime in your profile."

**Accessibility Notes:**
- Time pickers accessible with proper labels
- SMS cost clearly disclosed
- Quiet hours concept explained clearly
- Customization option mentioned for reassurance

### Screen 3.5: Confirmation
```
┌─────────────────────────────────────────┐
│ ← Step 4 of 4: You're All Set!          │
│                                         │
│        ✅ Preferences Configured        │
│                                         │
│ Here's what we've set up for you:       │
│                                         │
│ 🎯 Rate Target: $2.00 - $2.50/mile     │
│ 🗺️  Primary Regions: Southwest, West     │
│ 🔔 Alerts: Push + SMS for high-value   │
│ 📊 Digests: Morning & Evening          │
│                                         │
│ We'll start monitoring load boards      │
│ and send you relevant opportunities     │
│ based on these preferences.             │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │        Start Finding Loads          │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │         Adjust Settings             │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●●●] Complete                        │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 4 of 4: You're All Set!"
- Confirmation: "✅ Preferences Configured"
- Summary Header: "Here's what we've set up for you:"
- Summary Items: "🎯 Rate Target: $2.00 - $2.50/mile", "🗺️ Primary Regions: Southwest, West", "🔔 Alerts: Push + SMS for high-value", "📊 Digests: Morning & Evening"
- Next Steps: "We'll start monitoring load boards and send you relevant opportunities based on these preferences."
- CTAs: "Start Finding Loads", "Adjust Settings"

**Accessibility Notes:**
- Checkmark emoji has alt text "Completed successfully"
- Summary uses proper list structure
- Clear next steps explained
- Option to adjust before finalizing

---

## 4. Saved Searches

### Purpose
Manage automated load searches with custom criteria, polling frequencies, and performance tracking.

### Screen 4.1: Saved Searches List
```
┌─────────────────────────────────────────┐
│ Saved Searches              [+ Create]  │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🟢 Southwest Dry Van                │ │
│ │    $2.00+ • Max 25mi deadhead      │ │
│ │    Last run: 5m ago • 3 new loads  │ │
│ │    [▶️ View] [⚙️] [⏸️]              │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🟡 High-Value Reefer                │ │
│ │    $2.50+ • CA to TX                │ │
│ │    Last run: 1h ago • 0 new loads  │ │
│ │    [▶️ View] [⚙️] [⏸️]              │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ ⚪ Weekend Backhauls               │ │
│ │    $1.75+ • Return to Dallas        │ │
│ │    Paused • Last run: 2d ago       │ │
│ │    [▶️ View] [⚙️] [▶️ Resume]        │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ ❌ Emergency Loads                  │ │
│ │    Any rate • <12hrs pickup         │ │
│ │    Connection error • 6h ago        │ │
│ │    [▶️ View] [⚙️] [🔄 Retry]         │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ─────── Empty State ──────              │
│                                         │
│        📋 No Saved Searches             │
│                                         │
│   Create your first saved search to    │
│   get automatic alerts when new loads  │
│   match your criteria.                 │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │       Create Saved Search           │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Header: "Saved Searches"
- CTA: "+ Create"
- Search Status: "🟢" (Active), "🟡" (Low activity), "⚪" (Paused), "❌" (Error)
- Search Info: "$2.00+ • Max 25mi deadhead", "Last run: 5m ago • 3 new loads"
- Actions: "▶️ View", "⚙️" (Settings), "⏸️" (Pause), "▶️ Resume", "🔄 Retry"
- Empty State: "📋 No Saved Searches", "Create your first saved search to get automatic alerts when new loads match your criteria."

**Accessibility Notes:**
- Status indicators have text alternatives: "Active", "Low activity", "Paused", "Error"
- Each search card is a semantic region with proper heading
- Action buttons have descriptive labels
- Empty state clearly explains value proposition

### Screen 4.2: Search Performance
```
┌─────────────────────────────────────────┐
│ ← Southwest Dry Van                     │
│                                         │
│ Search Performance                      │
│ Last 30 days                           │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │     📊 142 Total Loads Found        │ │
│ │     📈 8 loads/day average          │ │
│ │     🎯 89% match your criteria      │ │
│ │     ⚡ 94% alert delivery success   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Recent Alerts                          │
│ ┌─────────────────────────────────────┐ │
│ │ 🚛 DAT-456789                       │ │
│ │    Dallas → Phoenix • $2.15/mi     │ │
│ │    15 mi deadhead • 2h ago         │ │
│ │    [View Details]                   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🚛 TS-789012                        │ │
│ │    Houston → LA • $2.08/mi         │ │
│ │    22 mi deadhead • 4h ago         │ │
│ │    [View Details]                   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Search Settings                        │
│ Rate: $2.00+ • Deadhead: <25mi        │
│ Equipment: Dry Van • Region: SW        │
│ Poll frequency: Every 15 minutes       │
│                                         │
│ [Edit Search] [Pause Search]           │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Southwest Dry Van" (dynamic search name)
- Section: "Search Performance"
- Time Period: "Last 30 days"
- Metrics: "📊 142 Total Loads Found", "📈 8 loads/day average", "🎯 89% match your criteria", "⚡ 94% alert delivery success"
- Recent Alerts: Load IDs with route, rate, and deadhead info
- Settings Summary: Concise criteria overview
- CTAs: "Edit Search", "Pause Search"

**Accessibility Notes:**
- Metrics use proper headings and data formatting
- Recent alerts in chronological list structure
- Load IDs are proper links with route information
- Settings summary uses abbreviated but clear format

---

## 5. Agent Criteria Editor

### Purpose
Create and modify detailed search criteria with intelligent form validation and real-time matching preview.

### Screen 5.1: Basic Criteria
```
┌─────────────────────────────────────────┐
│ ← Create Saved Search                   │
│                                         │
│ Basic Criteria                          │
│                                         │
│ Search Name                             │
│ ┌─────────────────────────────────────┐ │
│ │ [My Search                        ] │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Equipment Type                          │
│ ☑ Dry Van      ☐ Reefer                │
│ ☐ Flatbed      ☐ Step Deck             │
│ ☐ Power Only   ☐ Any                   │
│                                         │
│ Rate per Mile                          │
│ ┌─────────┐         ┌─────────┐        │
│ │ Min [$  │ 2.00] to │ Max [$  │ 3.50]  │
│ └─────────┘         └─────────┘        │
│                                         │
│ Maximum Deadhead                        │
│ ┌─────────────────────────────────────┐ │
│ │ [25] miles                          │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ⚠️ Searches with no rate minimum may   │
│   return many low-quality results      │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Continue                │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●○○○] Step 1 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Basic Criteria"
- Field Labels: "Search Name", "Equipment Type", "Rate per Mile", "Maximum Deadhead"
- Equipment Options: "Dry Van", "Reefer", "Flatbed", "Step Deck", "Power Only", "Any"
- Rate Fields: "Min $" and "Max $" with currency formatting
- Validation Warning: "⚠️ Searches with no rate minimum may return many low-quality results"
- CTA: "Continue"

**Accessibility Notes:**
- Equipment types in proper fieldset with legend
- Rate inputs have clear min/max labels
- Validation warning prominently displayed
- Form validation prevents invalid ranges

### Screen 5.2: Geographic Criteria
```
┌─────────────────────────────────────────┐
│ ← Step 2 of 4: Pickup & Delivery        │
│                                         │
│ Origin (Pickup)                         │
│ ☑ Specific Location                    │
│ ┌─────────────────────────────────────┐ │
│ │ [Dallas, TX                       ] │ │
│ └─────────────────────────────────────┘ │
│ Radius: [50] miles                      │
│                                         │
│ ☐ Any location in region:               │
│ Southwest ☐ Southeast ☐ Midwest        │
│                                         │
│ Destination (Delivery)                  │
│ ☐ Specific Location                    │
│ ☑ Any location in region:               │
│ ☑ Southwest ☐ Southeast ☑ West Coast   │
│                                         │
│ Avoid These Areas                       │
│ ☑ New York City      ☐ Los Angeles     │
│ ☐ Chicago            ☑ Canada          │
│                                         │
│ ℹ️ More specific criteria = better      │
│   matches but fewer results            │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Continue                │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●○○] Step 2 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 2 of 4: Pickup & Delivery"
- Origin Section: "Origin (Pickup)", "Specific Location", "Radius: [X] miles", "Any location in region:"
- Destination Section: "Destination (Delivery)", same options as origin
- Avoidance: "Avoid These Areas" with major metro areas and Canada
- Help Text: "ℹ️ More specific criteria = better matches but fewer results"

**Accessibility Notes:**
- Radio buttons for location type properly grouped
- Radius input associated with location field
- Region checkboxes clearly labeled
- Trade-off between specificity and results explained

### Screen 5.3: Scheduling & Preferences
```
┌─────────────────────────────────────────┐
│ ← Step 3 of 4: Scheduling               │
│                                         │
│ Pickup Date Range                       │
│ ☑ Next 7 days                          │
│ ☐ Specific dates:                      │
│   From [MM/DD] to [MM/DD]              │
│ ☐ Any date                             │
│                                         │
│ Broker Preferences                      │
│ ☑ Only approved brokers                │
│ ☐ Include unrated brokers              │
│                                         │
│ Minimum broker rating: [3.5] stars     │
│                                         │
│ Load Preferences                        │
│ ☑ Instant accept preferred            │
│ ☐ Must have instant accept             │
│ ☑ Team driver loads ok                 │
│ ☐ Hazmat loads ok                      │
│                                         │
│ Payment Terms                          │
│ Maximum days to pay: [30] days          │
│ ☑ Require proof of insurance           │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │             Continue                │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●●○] Step 3 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 3 of 4: Scheduling"
- Date Options: "Next 7 days", "Specific dates:", "Any date"
- Broker Section: "Broker Preferences", "Only approved brokers", "Include unrated brokers", "Minimum broker rating: [X] stars"
- Load Section: "Load Preferences", "Instant accept preferred", "Must have instant accept", "Team driver loads ok", "Hazmat loads ok"
- Payment: "Payment Terms", "Maximum days to pay: [X] days", "Require proof of insurance"

**Accessibility Notes:**
- Date picker accessible with proper labels
- Star rating input properly labeled
- Checkbox preferences clearly grouped
- Payment terms use specific time units

### Screen 5.4: Alerts & Review
```
┌─────────────────────────────────────────┐
│ ← Step 4 of 4: Alerts & Review          │
│                                         │
│ Alert Settings                          │
│ How often should we check for loads?    │
│                                         │
│ ☑ Every 15 minutes (High priority)     │
│ ☐ Every hour (Normal priority)         │
│ ☐ Every 6 hours (Low priority)         │
│                                         │
│ When to send alerts:                   │
│ ☑ Immediately for high-value loads     │
│ ☑ Daily digest at 7:00 AM              │
│ ☑ Daily digest at 7:00 PM              │
│                                         │
│ Search Summary                         │
│ ┌─────────────────────────────────────┐ │
│ │ Name: My Search                     │ │
│ │ Equipment: Dry Van                  │ │
│ │ Rate: $2.00 - $3.50/mile          │ │
│ │ Origin: Dallas, TX (50mi radius)   │ │
│ │ Destination: Southwest, West Coast  │ │
│ │ Frequency: Every 15 minutes        │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ✅ Estimated 15-25 loads per day       │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │         Create Search               │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [●●●●] Step 4 of 4                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Step 4 of 4: Alerts & Review"
- Polling Question: "How often should we check for loads?"
- Frequency Options: "Every 15 minutes (High priority)", "Every hour (Normal priority)", "Every 6 hours (Low priority)"
- Alert Timing: "When to send alerts:", "Immediately for high-value loads", "Daily digest at 7:00 AM", "Daily digest at 7:00 PM"
- Summary: "Search Summary" with key criteria
- Estimate: "✅ Estimated 15-25 loads per day"
- CTA: "Create Search"

**Accessibility Notes:**
- Polling frequency clearly explained with priority levels
- Summary formatted as definition list
- Load estimate provides expectation setting
- Create button confirms final action

---

## 6. Results List + Load Detail

### Purpose
Display search results with intelligent sorting, filtering, and comprehensive load information for decision-making.

### Screen 6.1: Load Results List
```
┌─────────────────────────────────────────┐
│ Dallas Dry Van Search        [⚙️] [🔄]  │
│                                         │
│ [📍 Near Me] [💰 Best Rate] [⏰ Recent] │
│                                         │
│ 47 loads found • Updated 2m ago        │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🟢 DAT-456789     Score: 94/100    │ │
│ │    Dallas, TX → Phoenix, AZ         │ │
│ │    $2,640 • $2.20/mi • 15mi DH     │ │
│ │    Dry Van • 1,200 miles           │ │
│ │    ⭐ Broker: 4.5 • 14 days pay     │ │
│ │    🚀 Instant Accept • 2h ago       │ │
│ │    [View Details] [📱 Contact]      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🟡 TS-789012      Score: 87/100    │ │
│ │    Houston, TX → Los Angeles, CA    │ │
│ │    $3,200 • $2.13/mi • 28mi DH     │ │
│ │    Dry Van • 1,500 miles           │ │
│ │    ⭐ Broker: 4.2 • 30 days pay     │ │
│ │    📞 Call to book • 1h ago         │ │
│ │    [View Details] [📱 Contact]      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🔴 LB-345678      Score: 72/100    │ │
│ │    Austin, TX → Seattle, WA         │ │
│ │    $2,800 • $1.87/mi • 45mi DH     │ │
│ │    Dry Van • 1,497 miles           │ │
│ │    ⭐ Broker: 3.8 • 45 days pay     │ │
│ │    📋 Email required • 3h ago       │ │
│ │    [View Details] [📱 Contact]      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [Load More Results]                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Header: Search name with settings and refresh icons
- Sort Options: "📍 Near Me", "💰 Best Rate", "⏰ Recent"
- Results Summary: "47 loads found • Updated 2m ago"
- Load Cards: Score (94/100), Route (Dallas, TX → Phoenix, AZ), Rate info ($2,640 • $2.20/mi • 15mi DH), Equipment/Distance, Broker rating (⭐ 4.5 • 14 days pay), Booking method (🚀 Instant Accept, 📞 Call to book, 📋 Email required), Time stamp
- CTAs: "View Details", "📱 Contact", "Load More Results"

**Accessibility Notes:**
- Color-coded scores have text alternatives (High/Medium/Low value)
- Sort filters properly labeled as buttons
- Each load card is a semantic article with proper heading
- Contact methods clearly indicated with icons and text

### Screen 6.2: Load Detail View
```
┌─────────────────────────────────────────┐
│ ← Load Details                   [⭐ Save]│
│                                         │
│ DAT-456789 • Score: 94/100             │
│ 🟢 High Value Match                     │
│                                         │
│ Route & Distance                        │
│ ┌─────────────────────────────────────┐ │
│ │ 📍 Pickup: Dallas, TX               │ │
│ │    123 Industrial Blvd              │ │
│ │    Deadhead: 15 miles               │ │
│ │                                     │ │
│ │ 🎯 Delivery: Phoenix, AZ            │ │
│ │    456 Warehouse Dr                 │ │
│ │    Total Distance: 1,200 miles     │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Payment & Rate                          │
│ ┌─────────────────────────────────────┐ │
│ │ 💰 Total Pay: $2,640                │ │
│ │ 📊 Rate/Mile: $2.20                 │ │
│ │ 💳 Payment: Net 14 days             │ │
│ │ 🏦 Factoring: Approved              │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Load Details                           │
│ ┌─────────────────────────────────────┐ │
│ │ 📦 Equipment: 53' Dry Van           │ │
│ │ ⚖️  Weight: 34,000 lbs               │ │
│ │ 📅 Pickup: Jan 15, 9:00 AM          │ │
│ │ 🚚 Delivery: Jan 17, 5:00 PM        │ │
│ │ 🚀 Booking: Instant Accept          │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Broker Information                      │
│ ┌─────────────────────────────────────┐ │
│ │ 🏢 ABC Logistics Inc                │ │
│ │ ⭐ Rating: 4.5/5 (234 reviews)      │ │
│ │ 📞 (555) 123-4567                   │ │
│ │ ✅ Insurance: Active                │ │
│ │ 📊 Avg Payment: 12 days             │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 📱 Book This Load                   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 📞 Call Broker                      │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Header: Load ID with score and save option
- Value Indicator: "🟢 High Value Match"
- Sections: "Route & Distance", "Payment & Rate", "Load Details", "Broker Information"
- Route Info: Pickup/delivery addresses with deadhead and total distance
- Payment Info: Total pay, rate per mile, payment terms, factoring status
- Load Info: Equipment type, weight, pickup/delivery dates, booking method
- Broker Info: Company name, rating with review count, phone, insurance status, average payment time
- CTAs: "📱 Book This Load", "📞 Call Broker"

**Accessibility Notes:**
- Sections properly organized with headings
- All icons have meaningful text alternatives
- Phone numbers formatted and linked for calling
- Score and value indicators clearly explained

---

## 7. Alerts Inbox

### Purpose
Centralized notification management with categorization, quick actions, and alert performance tracking.

### Screen 7.1: Alerts Inbox
```
┌─────────────────────────────────────────┐
│ Alerts                    [Mark All Read]│
│                                         │
│ [🔥 High Value] [📊 Digests] [ℹ️ System] │
│                                         │
│ Today • 6 alerts                       │
│ ┌─────────────────────────────────────┐ │
│ │ 🔴 High-Value Load Alert            │ │
│ │    Dallas → LA • $2.85/mi • 8mi DH │ │
│ │    DAT-789456 • 23 minutes ago     │ │
│ │    [View Load] [Dismiss]            │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 📊 Morning Digest                   │ │
│ │    12 new loads • 5 high-value     │ │
│ │    Southwest region • 2 hours ago   │ │
│ │    [View Digest] [Dismiss]          │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 🔴 Critical Alert                   │ │
│ │    Houston → Phoenix • $3.15/mi    │ │
│ │    TS-654321 • 1 hour ago          │ │
│ │    [View Load] [Dismiss]            │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Yesterday • 8 alerts                   │
│ ┌─────────────────────────────────────┐ │
│ │ 📊 Evening Digest                   │ │
│ │    18 new loads • 3 high-value     │ │
│ │    Multiple regions • Yesterday     │ │
│ │    [View Digest] [Dismiss]          │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ ⚠️  System Alert                    │ │
│ │    DAT connection restored          │ │
│ │    Service disruption resolved     │ │
│ │    [Dismiss]                        │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [Load Older Alerts]                     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Header: "Alerts" with "Mark All Read" action
- Filter Tabs: "🔥 High Value", "📊 Digests", "ℹ️ System"
- Time Grouping: "Today • 6 alerts", "Yesterday • 8 alerts"
- Alert Types:
  - High-Value: "🔴 High-Value Load Alert", route and rate info
  - Digest: "📊 Morning Digest", load count and summary
  - System: "⚠️ System Alert", service status updates
- Actions: "View Load", "View Digest", "Dismiss"
- Load More: "Load Older Alerts"

**Accessibility Notes:**
- Filter tabs properly labeled and keyboard navigable
- Alert categories clearly distinguished by color and icon
- Time groupings use proper headings
- Each alert is a semantic article with actions

### Screen 7.2: Alert Settings
```
┌─────────────────────────────────────────┐
│ ← Alert Settings                        │
│                                         │
│ Notification Types                      │
│                                         │
│ High-Value Load Alerts                  │
│ ☑ Push notifications                   │
│ ☑ SMS alerts                           │
│ ☐ Email alerts                         │
│                                         │
│ Alert Criteria                         │
│ Minimum rate: [$2.50] per mile         │
│ Maximum deadhead: [15] miles            │
│ ☑ Instant accept only                  │
│                                         │
│ Load Digests                           │
│ ☑ Morning summary (7:00 AM)            │
│ ☑ Evening summary (7:00 PM)            │
│ ☐ Weekly summary (Sundays)             │
│                                         │
│ Digest Content                         │
│ ☑ Load count and averages              │
│ ☑ Top 3 highest-paying loads          │
│ ☑ Market trends                        │
│ ☐ Competitor insights                  │
│                                         │
│ Quiet Hours                            │
│ No notifications between               │
│ [10:00 PM] and [6:00 AM]              │
│ ☑ Emergency alerts override quiet      │
│                                         │
│ System Notifications                    │
│ ☑ Connection issues                    │
│ ☑ Service updates                      │
│ ☐ Marketing messages                   │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │           Save Settings             │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Alert Settings"
- Sections: "Notification Types", "Alert Criteria", "Load Digests", "Digest Content", "Quiet Hours", "System Notifications"
- High-Value Options: "Push notifications", "SMS alerts", "Email alerts"
- Criteria: "Minimum rate: [$X] per mile", "Maximum deadhead: [X] miles", "Instant accept only"
- Digest Times: "Morning summary (7:00 AM)", "Evening summary (7:00 PM)", "Weekly summary (Sundays)"
- Content Options: "Load count and averages", "Top 3 highest-paying loads", "Market trends", "Competitor insights"
- Quiet Hours: Time range with override option
- System Types: "Connection issues", "Service updates", "Marketing messages"

**Accessibility Notes:**
- Settings grouped with proper fieldset/legend structure
- Time pickers accessible with clear labels
- Checkbox groups properly organized
- Emergency override clearly explained

---

## 8. Reports

### Purpose
Provide business insights, performance metrics, and data-driven recommendations to optimize load selection and profitability.

### Screen 8.1: Reports Dashboard
```
┌─────────────────────────────────────────┐
│ Reports                    [📅 This Month]│
│                                         │
│ Overview                               │
│ ┌─────────────────────────────────────┐ │
│ │ 🚛 128 Loads Viewed                 │ │
│ │ 📊 $2.34 Average RPM                │ │
│ │ ⚡ 23 Instant Bookings              │ │
│ │ 💰 $147,500 Potential Revenue      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Performance Trends                      │
│ ┌─────────────────────────────────────┐ │
│ │ Load Views per Day                  │ │
│ │ ▁▃▅▇▆▄▂▁▃▅▇▅▃▁▂▄▆▇▅▃▁▂▄▆         │ │
│ │ 7-day average: 12 loads/day        │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Average Rate Trends                 │ │
│ │ ▂▄▆▇▅▃▁▂▄▆▇▅▄▂▁▃▅▇▆▄▂▁▃▅          │ │
│ │ $2.34/mi (↑5% vs last month)      │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Top Performing Searches                 │
│ ┌─────────────────────────────────────┐ │
│ │ 1. Southwest Dry Van                │ │
│ │    45 loads • $2.67 avg RPM        │ │
│ │    [View Details]                   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ 2. High-Value Reefer               │ │
│ │    23 loads • $3.12 avg RPM        │ │
│ │    [View Details]                   │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [View Full Reports] [Export Data]       │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Header: "Reports" with time period filter "📅 This Month"
- Overview Metrics: "🚛 128 Loads Viewed", "📊 $2.34 Average RPM", "⚡ 23 Instant Bookings", "💰 $147,500 Potential Revenue"
- Trend Charts: "Load Views per Day", "Average Rate Trends" with ASCII sparklines
- Chart Summaries: "7-day average: 12 loads/day", "$2.34/mi (↑5% vs last month)"
- Top Searches: Ranked list with metrics and details link
- CTAs: "View Full Reports", "Export Data"

**Accessibility Notes:**
- Overview metrics use proper data formatting
- Chart data includes text summary for screen readers
- Trend indicators (↑5%) clearly indicate direction
- Search ranking uses ordered list structure

### Screen 8.2: Detailed Performance Report
```
┌─────────────────────────────────────────┐
│ ← Performance Report                    │
│                                         │
│ Load Discovery Metrics                  │
│ January 2024                           │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Total Loads Found: 1,247            │ │
│ │ Loads Viewed: 128 (10.3%)          │ │
│ │ Loads Contacted: 34 (26.6%)        │ │
│ │ Loads Booked: 12 (9.4%)            │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Rate Analysis                          │
│ ┌─────────────────────────────────────┐ │
│ │ Average Rate: $2.34/mile           │ │
│ │ Highest Rate: $3.85/mile           │ │
│ │ Rate Range: $1.75 - $3.85         │ │
│ │ Above Target ($2.50): 34%         │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Geographic Distribution                │
│ ┌─────────────────────────────────────┐ │
│ │ Southwest: 45% (576 loads)         │ │
│ │ West Coast: 28% (349 loads)        │ │
│ │ Southeast: 18% (224 loads)         │ │
│ │ Other: 9% (98 loads)               │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Equipment Performance                   │
│ ┌─────────────────────────────────────┐ │
│ │ Dry Van: $2.28/mi (892 loads)     │ │
│ │ Reefer: $2.67/mi (245 loads)      │ │
│ │ Flatbed: $2.45/mi (78 loads)      │ │
│ │ Other: $2.12/mi (32 loads)        │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Recommendations                        │
│ ┌─────────────────────────────────────┐ │
│ │ 💡 Consider reefer loads - 17%     │ │
│ │    higher rates than dry van       │ │
│ │ 💡 Expand West Coast coverage -    │ │
│ │    28% of high-value opportunities │ │
│ │ 💡 Adjust minimum rate to $2.50 -  │ │
│ │    focus on profitable loads       │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [📊 Export Report] [📧 Email Report]    │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Performance Report"
- Time Period: "January 2024"
- Discovery Funnel: "Total Loads Found: 1,247", conversion percentages for each step
- Rate Stats: Average, highest, range, and percentage above target
- Geographic Data: Regions with percentages and load counts
- Equipment Analysis: Rate by equipment type with load volumes
- Recommendations: "💡" icon with actionable insights
- Export Options: "📊 Export Report", "📧 Email Report"

**Accessibility Notes:**
- Metrics properly formatted as data tables
- Percentages include context (e.g., "10.3% of loads viewed")
- Recommendations clearly marked with lightbulb icon and text
- Geographic and equipment data uses consistent formatting

### Screen 8.3: Market Insights
```
┌─────────────────────────────────────────┐
│ ← Market Insights                       │
│                                         │
│ Rate Trends                            │
│ Southwest Dry Van • Last 30 days       │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │ Current Average: $2.34/mile        │ │
│ │ 30-day Change: ↑ $0.12 (+5.4%)    │ │
│ │ Peak: $2.89/mile (Jan 15)         │ │
│ │ Valley: $1.95/mile (Jan 3)        │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Market Conditions                      │
│ ┌─────────────────────────────────────┐ │
│ │ 🟢 Strong demand in Texas          │ │
│ │ 🟡 Moderate supply in California   │ │
│ │ 🔴 Oversupply in Arizona           │ │
│ │ 📈 Rates trending upward           │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Seasonal Patterns                      │
│ ┌─────────────────────────────────────┐ │
│ │ Historical January rates:          │ │
│ │ 2024: $2.34/mi (Current)          │ │
│ │ 2023: $2.18/mi                    │ │
│ │ 2022: $2.45/mi                    │ │
│ │ 3-year avg: $2.32/mi              │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Forecast                               │
│ ┌─────────────────────────────────────┐ │
│ │ Next 7 days: $2.35-2.40/mile      │ │
│ │ Confidence: 78% accurate           │ │
│ │                                     │ │
│ │ 💡 Optimal booking window:         │ │
│ │    Tuesday - Thursday mornings     │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ Broker Analysis                        │
│ ┌─────────────────────────────────────┐ │
│ │ Top paying brokers this month:     │ │
│ │ 1. Premium Freight: $2.85/mi      │ │
│ │ 2. Elite Logistics: $2.67/mi      │ │
│ │ 3. Fast Track: $2.54/mi           │ │
│ │                                     │ │
│ │ Fastest paying: ABC Corp (8 days)  │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ [📊 Download Report] [⚙️ Customize]     │
└─────────────────────────────────────────┘
```

**UX Copy:**
- Title: "Market Insights"
- Scope: "Southwest Dry Van • Last 30 days"
- Rate Trends: Current average, 30-day change with percentage, peak and valley dates
- Market Conditions: Color-coded regional status with trend indicator
- Seasonal Comparison: Historical rates with 3-year average
- Forecast: Rate range with confidence level and booking recommendation
- Broker Analysis: Top paying brokers and fastest paying
- CTAs: "📊 Download Report", "⚙️ Customize"

**Accessibility Notes:**
- Market condition colors have text descriptions (Strong, Moderate, Oversupply)
- Trend indicators use symbols and text (↑ $0.12 (+5.4%))
- Forecast includes confidence level for context
- Broker rankings properly structured as ordered lists

---

## Error States & Empty States

### Network Error
```
┌─────────────────────────────────────────┐
│ ⚠️ Connection Problem                   │
│                                         │
│ We're having trouble connecting to      │
│ load board services.                    │
│                                         │
│ • Check your internet connection       │
│ • Try again in a moment                │
│ • Some features may be limited         │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │           Try Again                 │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │         Use Offline Mode            │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### No Results Found
```
┌─────────────────────────────────────────┐
│ 🔍 No Loads Found                       │
│                                         │
│ We couldn't find any loads matching    │
│ your current search criteria.          │
│                                         │
│ Try adjusting:                         │
│ • Rate requirements ($2.00/mi)         │
│ • Deadhead distance (25 miles)        │
│ • Pickup date range                    │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │         Modify Search               │ │
│ └─────────────────────────────────────┘ │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │       Save as Alert                 │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### Data Loading
```
┌─────────────────────────────────────────┐
│                                         │
│         🔄 Loading loads...             │
│                                         │
│    Searching across load boards        │
│                                         │
│    ████████░░░░ 67%                     │
│                                         │
│    This usually takes 5-15 seconds     │
│                                         │
│ ┌─────────────────────────────────────┐ │
│ │            Cancel                   │ │
│ └─────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

---

## Accessibility Summary

### WCAG AA Compliance Features

1. **Color Contrast**: Minimum 4.5:1 ratio for normal text, 3:1 for large text
2. **Touch Targets**: Minimum 44dp for all interactive elements
3. **Focus Indicators**: Clear visual focus indicators for keyboard navigation
4. **Screen Reader Support**: Proper heading structure, alt text for images/icons
5. **Form Labels**: All form inputs properly labeled and associated
6. **Error Messaging**: Clear, contextual error messages with correction guidance
7. **Time Limits**: No automatic timeouts except for security purposes
8. **Navigation**: Consistent navigation patterns and keyboard shortcuts
9. **Content Structure**: Logical heading hierarchy and semantic HTML
10. **User Control**: Ability to pause, stop, or hide moving content

### Voice Interface Compatibility
All screens designed with voice navigation in mind, using clear, spoken labels for screen readers and voice control systems.

---

This wireframe specification provides a comprehensive foundation for implementing the Frieght Agent mobile application with professional UX patterns, accessibility compliance, and industry-appropriate content strategy.