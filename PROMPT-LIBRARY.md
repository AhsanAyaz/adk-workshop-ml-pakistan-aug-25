# Firebase Studio Prompt Library

## Complete Collection of Prompt Engineering Templates

This library contains battle-tested prompts for Firebase Studio using advanced prompt engineering techniques. Each prompt follows best practices: **Role + Context + Task + Requirements + Constraints + Output Format**.

---

## 📑 Table of Contents

1. [Initial App Generation](#initial-app-generation)
2. [AI & Genkit Integration](#ai--genkit-integration)
3. [Database & Firestore](#database--firestore)
4. [UI/UX Enhancements](#uiux-enhancements)
5. [Authentication](#authentication)
6. [Deployment](#deployment)
7. [Debugging & Fixes](#debugging--fixes)
8. [Performance Optimization](#performance-optimization)

---

## Initial App Generation

### Template: Basic AI-Powered App

```
ROLE: You are an expert full-stack developer specializing in modern web applications with AI integration using Firebase technologies.

CONTEXT:
I want to build a web application called "[APP_NAME]" that helps users [PRIMARY_PURPOSE]. The target audience is [TARGET_USERS] who need to [USER_NEED].

TASK:
Create a complete, production-ready web application with AI capabilities.

CORE FEATURES:
1. [Feature 1 - be specific about user action and outcome]
2. [Feature 2 - be specific about user action and outcome]
3. [Feature 3 - be specific about user action and outcome]
4. AI-powered [specific AI capability] using Firebase Genkit
5. Data persistence using Firestore for [what data to store]

UI REQUIREMENTS:
- Clean, modern interface with [specific design style]
- Mobile-first responsive design
- [Color scheme preference]
- Intuitive navigation with [specific navigation pattern]
- Loading states for all async operations
- Error messages that are user-friendly and actionable

TECHNICAL REQUIREMENTS:
- Use Firebase Genkit for all AI features
- Use Firestore for database operations
- Implement proper error handling with try-catch blocks
- Add loading spinners/skeletons for AI operations
- Make it accessible (WCAG 2.1 AA - semantic HTML, ARIA labels, keyboard navigation)
- Add timestamps to all database records
- Use modern JavaScript (ES6+)

CONSTRAINTS:
- Keep code clean with meaningful variable names
- Add comments explaining complex logic
- Use vanilla JavaScript [or specify: React/Vue/etc]
- Optimize for performance (debounce inputs, lazy load where appropriate)
- Ensure app works gracefully offline where possible
- Maximum initial load time: 3 seconds

OUTPUT:
Provide complete application structure including:
- index.html (main application page)
- [additional-page].html (if needed)
- styles.css (modern, responsive styling with CSS Grid/Flexbox)
- app.js (main application logic with clear function names)
- genkit-flows.js (AI integration with Genkit)
- firestore-config.js (database setup and CRUD operations)
- README.md (setup instructions)
- Clear code comments explaining each major section
```

---

## AI & Genkit Integration

### Template: Add AI Feature with Genkit

```
ROLE: You are an AI integration specialist with expertise in Firebase Genkit and prompt engineering.

CONTEXT:
My application currently [CURRENT_STATE]. I want to add AI-powered [CAPABILITY] that will [DESIRED_OUTCOME].

TASK:
Implement a Genkit AI flow with advanced prompt engineering techniques.

REQUIREMENTS:

1. Create a Genkit flow named "[flow_name]" that:
   - Accepts inputs: [list all input parameters with types]
   - Processes: [describe the AI task]
   - Returns: [describe output format - preferably structured JSON]

2. Implement PROMPT ENGINEERING BEST PRACTICES:

   SYSTEM ROLE:
   - Define a clear role: "You are a [expert type] specializing in [domain]"

   CONTEXT INJECTION:
   - Provide relevant context: [what context the AI needs]
   - Include user constraints: [any limitations or preferences]

   STRUCTURED OUTPUT:
   - Specify exact output format (JSON schema preferred)
   - Include example output in the prompt
   - Use field descriptions

   FEW-SHOT EXAMPLES (if applicable):
   - Provide 2-3 input-output examples
   - Show edge cases

   CONSTRAINTS:
   - Tone: [professional/casual/friendly]
   - Length: [word/character limits]
   - Format: [specific formatting requirements]

3. Error Handling:
   - Validate inputs before calling AI
   - Handle API rate limits with retry logic (max 3 attempts, exponential backoff)
   - Catch and display user-friendly errors
   - Provide fallback responses if AI fails

4. UI Integration:
   - Add loading state with progress indicator
   - Display AI results in [specific format]
   - Allow users to regenerate if unsatisfied
   - Show estimated wait time (if >2 seconds)

ACCEPTANCE CRITERIA:
- AI responses are consistent and well-formatted
- Response time < [X] seconds for 90% of requests
- Error rate < 1%
- Output matches specified JSON schema 100% of time
- Loading states appear within 100ms of trigger

OUTPUT:
Provide:
- Complete Genkit flow code with inline comments
- Prompt engineering explanation
- Integration code for UI
- Error handling implementation
- Example usage
```

### Template: Improve Existing AI Quality

```
ROLE: You are a prompt engineering expert specializing in optimizing AI outputs.

CURRENT ISSUE:
The existing AI feature [DESCRIBE_CURRENT_BEHAVIOR]. The outputs are [DESCRIBE_PROBLEM: inconsistent/too generic/wrong format/etc].

DESIRED IMPROVEMENT:
Make the AI [SPECIFIC_IMPROVEMENT: more specific/follow exact format/include more detail/etc].

TASK:
Refactor the existing Genkit prompt using advanced prompt engineering techniques.

APPLY THESE TECHNIQUES:

1. ROLE CLARITY:
   Current: [paste current role if any]
   Improved: "You are a [very specific expert] with [specific expertise]. Your goal is to [specific goal]."

2. CONTEXT ENRICHMENT:
   Add these context elements:
   - User background: [who is using this]
   - Use case: [why they need this]
   - Constraints: [what to avoid]
   - Preferences: [style, tone, format]

3. OUTPUT STRUCTURING:
   Replace vague instructions with:
   ```json
   {
     "field1": "description of field1",
     "field2": {
       "subfield": "description"
     },
     "field3": ["array", "of", "items"]
   }
   ```
   Include this exact structure in the prompt.

4. EXAMPLES (Few-Shot Learning):
   Add 2-3 complete examples:
   - Example 1: [simple case]
   - Example 2: [complex case]
   - Example 3: [edge case]

5. CONSTRAINTS:
   - Length: [min-max words/characters]
   - Forbidden words/phrases: [list]
   - Required elements: [must include X, Y, Z]
   - Tone: [specific tone with examples]

6. CHAIN-OF-THOUGHT (if applicable):
   For complex tasks, add: "Think step-by-step: 1) Analyze the input, 2) Consider constraints, 3) Generate response, 4) Validate output"

ACCEPTANCE CRITERIA:
- 90%+ of outputs match desired format
- Outputs are [specific quality metric]
- User satisfaction improved measurably

OUTPUT:
- Refactored Genkit flow with new prompt
- Before/after comparison
- Explanation of each improvement
```

---

## Database & Firestore

### Template: Add Firestore CRUD Operations

```
ROLE: You are a database architect specializing in Firestore and NoSQL design.

CONTEXT:
My application needs to persist [DATA_TYPE] so users can [USER_GOAL]. Currently, data is [CURRENT_STATE: not saved/lost on refresh/etc].

TASK:
Implement comprehensive Firestore integration with full CRUD operations and real-time updates.

REQUIREMENTS:

1. COLLECTION STRUCTURE:
   - Collection name: "[collection_name]"
   - Document structure:
     ```javascript
     {
       id: "auto-generated",
       [field1]: [type] // description,
       [field2]: [type] // description,
       createdAt: Timestamp,
       updatedAt: Timestamp,
       userId: "string" // for future multi-user support
     }
     ```

2. IMPLEMENT CRUD OPERATIONS:

   CREATE:
   - Function: `add[EntityName](data)`
   - Validate data before saving
   - Auto-generate ID and timestamps
   - Return new document ID
   - Show success message: "[Entity] saved successfully"

   READ:
   - Function: `getAll[EntityName]s()`
   - Order by: [field] [asc/desc]
   - Implement pagination (20 items per page)
   - Filter by: [optional filters]
   - Return array of objects

   UPDATE:
   - Function: `update[EntityName](id, updates)`
   - Validate ID exists before updating
   - Update only changed fields
   - Update `updatedAt` timestamp
   - Show success message: "[Entity] updated"

   DELETE:
   - Function: `delete[EntityName](id)`
   - Show confirmation dialog: "Are you sure? This cannot be undone."
   - Soft delete option: set `deletedAt` field instead of removing
   - Show success message: "[Entity] deleted"

3. REAL-TIME LISTENERS:
   - Implement snapshot listener for [which views need real-time]
   - Update UI automatically when data changes
   - Unsubscribe listeners on page unload (prevent memory leaks)
   - Handle listener errors gracefully

4. ERROR HANDLING:
   - Network errors: "Unable to connect. Check your internet connection."
   - Permission errors: "You don't have permission to perform this action."
   - Not found errors: "[Entity] not found. It may have been deleted."
   - Show errors in UI with retry button

5. LOADING STATES:
   - Show skeleton loaders during initial fetch
   - Show spinner during create/update/delete
   - Disable buttons during operations (prevent double-submission)
   - Show "No items yet" empty state

6. SECURITY (for later):
   - Add placeholder for security rules
   - Comment where user authentication checks will go

ACCEPTANCE CRITERIA:
- All CRUD operations work reliably
- Data persists after page refresh
- Real-time updates work within 1 second
- Loading states appear for all operations
- Error messages are clear and actionable
- No memory leaks from listeners

OUTPUT:
Provide:
- firestore-config.js with all CRUD functions
- Integration code for UI
- Firestore security rules (basic version)
- Example usage in comments
```

### Template: Firestore Query Optimization

```
ROLE: You are a Firestore performance optimization expert.

CURRENT ISSUE:
The current Firestore query [DESCRIBE_PERFORMANCE_ISSUE: is slow/loads too much data/costs too much/etc].

TASK:
Optimize Firestore queries for better performance and cost efficiency.

OPTIMIZATION TECHNIQUES TO APPLY:

1. INDEXING:
   - Analyze queries and create composite indexes for:
     [list fields that are queried together]
   - Provide firestore.indexes.json configuration

2. PAGINATION:
   - Implement cursor-based pagination
   - Page size: [X] documents
   - "Load More" button instead of loading all at once

3. QUERY LIMITS:
   - Limit initial query to [X] documents
   - Use `.limit()` on all queries
   - Order by [field] for consistent pagination

4. CACHING:
   - Cache frequently accessed data in localStorage
   - Set cache expiry: [X] minutes
   - Refresh cache on user-triggered actions

5. SELECTIVE FIELDS:
   - Only fetch required fields (avoid large fields if not needed)
   - Use `.select()` where applicable

6. REAL-TIME OPTIMIZATION:
   - Only use listeners where real-time is essential
   - Use `.get()` for one-time reads
   - Unsubscribe from listeners when component unmounts

ACCEPTANCE CRITERIA:
- Query time reduced by at least 50%
- Read operations reduced by at least 30%
- UI feels snappy (< 1 second perceived load time)

OUTPUT:
- Optimized query code
- Performance comparison (before/after)
- Cost estimation
```

---

## UI/UX Enhancements

### Template: Add Interactive UI Feature

```
ROLE: You are a senior frontend developer specializing in modern, accessible web interfaces.

CONTEXT:
Users currently [DESCRIBE_PAIN_POINT]. This creates friction because [IMPACT_ON_UX].

DESIRED IMPROVEMENT:
Add [SPECIFIC_FEATURE] that allows users to [DESIRED_ACTION] more easily.

TASK:
Implement an interactive UI feature with excellent UX and accessibility.

REQUIREMENTS:

1. UI COMPONENT:
   - Element type: [button/dropdown/modal/form/etc]
   - Visual design: [describe appearance]
   - Placement: [where on page]
   - Responsive behavior: [mobile vs desktop]

2. INTERACTION PATTERN:
   User Flow:
   - Step 1: User [action]
   - Step 2: UI [response]
   - Step 3: System [behavior]
   - Step 4: Feedback [what user sees]

   Micro-interactions:
   - Hover: [effect]
   - Click: [effect]
   - Focus: [effect]
   - Error state: [effect]

3. VISUAL FEEDBACK:
   - Loading state: [spinner/skeleton/progress bar]
   - Success state: [animation/message/color change]
   - Error state: [clear error message with icon]
   - Disabled state: [reduced opacity + cursor: not-allowed]

   Animations:
   - Duration: 200-300ms (feels snappy, not slow)
   - Easing: ease-in-out
   - No janky animations (use transform, opacity only)

4. ACCESSIBILITY (WCAG 2.1 AA):
   - Semantic HTML: [specific tags to use]
   - ARIA attributes:
     - aria-label="[descriptive label]"
     - aria-labelledby="[id]"
     - aria-describedby="[id]"
     - role="[role]" (if non-semantic element used)

   Keyboard navigation:
   - Tab order is logical
   - Enter/Space to activate
   - Escape to close (if modal/dropdown)
   - Arrow keys to navigate (if list/menu)

   Screen reader support:
   - Announce state changes: aria-live="polite"
   - Descriptive labels (not just "Click here")
   - Button text describes action ("Save Recipe" not "Submit")

   Visual accessibility:
   - Color contrast ratio ≥ 4.5:1
   - Focus indicators visible (2px outline)
   - Text size ≥ 16px
   - Touch targets ≥ 44x44px (mobile)

5. RESPONSIVE DESIGN:
   - Mobile (< 768px): [specific behavior]
   - Tablet (768-1024px): [specific behavior]
   - Desktop (> 1024px): [specific behavior]
   - Use CSS Grid/Flexbox (not floats)

6. PERFORMANCE:
   - Debounce inputs (300ms delay for search/autocomplete)
   - Throttle scroll events (100ms)
   - Lazy load images (use loading="lazy")
   - No layout shift (reserve space for dynamic content)

ACCEPTANCE CRITERIA:
- Feature works on all modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile experience is smooth (60fps animations)
- Passes WCAG 2.1 AA accessibility audit
- Keyboard users can access 100% of functionality
- Loading states appear within 100ms

OUTPUT:
Provide:
- HTML structure with semantic tags
- CSS with mobile-first responsive design
- JavaScript for interactions (vanilla JS or framework)
- Accessibility testing checklist
- Browser compatibility notes
```

### Template: Add Form with Validation

```
ROLE: You are a forms specialist focusing on user experience and data validation.

TASK:
Create a user-friendly form for [PURPOSE] with comprehensive validation.

REQUIREMENTS:

1. FORM FIELDS:
   [For each field, specify:]
   - Field name: [name]
   - Type: [text/email/number/select/etc]
   - Label: [user-facing label]
   - Placeholder: [example value]
   - Required: [yes/no]
   - Validation rules: [specific rules]

2. VALIDATION:

   Client-side validation:
   - Real-time validation on blur (not on every keystroke - annoying)
   - Show ✓ checkmark for valid fields
   - Show ✗ error icon + message for invalid fields

   Validation rules:
   - Required fields: "This field is required"
   - Email format: "Please enter a valid email address"
   - Min/max length: "[Field] must be between X and Y characters"
   - Pattern matching: [specific regex + explanation]
   - Custom validation: [specific logic]

   Error display:
   - Position: Below the field
   - Color: Red (#DC2626)
   - Icon: ⚠️ or ✗
   - Message: Specific and actionable
   - Disappears when user corrects input

3. UX ENHANCEMENTS:
   - Auto-focus first field on page load
   - Tab order follows visual order
   - Enter key submits form (if cursor in text input)
   - Disable submit button until form is valid
   - Show character count for limited fields
   - Preserve form data on accidental refresh (localStorage)

4. SUBMISSION:
   - Show loading spinner on submit button
   - Disable form during submission
   - Clear form after successful submission
   - Show success message: "✓ [Action] successful!"
   - Scroll to error if server returns validation error

5. ACCESSIBILITY:
   - Label every input (no placeholder-only)
   - Use <label for="id"> to associate labels
   - Error messages linked with aria-describedby
   - Required fields marked with aria-required="true"
   - Error state marked with aria-invalid="true"

ACCEPTANCE CRITERIA:
- All validation works correctly
- No false positives/negatives
- Error messages are helpful
- Form is fully keyboard accessible
- Works on mobile (large touch targets)

OUTPUT:
- Complete form HTML
- CSS for styling and error states
- JavaScript validation logic
- Submit handler
```

---

## Authentication

### Template: Add Firebase Authentication

```
ROLE: You are a security and authentication expert specializing in Firebase Authentication.

TASK:
Implement user authentication using Firebase Authentication with [AUTH_METHOD: Google Sign-In/Email-Password/Phone/etc].

REQUIREMENTS:

1. AUTHENTICATION METHOD:
   - Primary: [Google Sign-In] (one-click, no password management)
   - Optional secondary: [Email/Password] (for users without Google account)

2. UI COMPONENTS:

   Sign-In Page:
   - Google Sign-In button (follow Google branding guidelines)
   - Clear benefit statement: "Sign in to save your [items]"
   - Privacy note: "We'll never post without your permission"

   Authenticated State:
   - Show user profile: Avatar + Name
   - Sign-out button
   - Optional: Account settings link

3. AUTHENTICATION FLOW:

   Sign-In:
   ```javascript
   - User clicks "Sign in with Google"
   - Show loading state on button
   - Trigger Firebase signInWithPopup()
   - On success:
     - Store user info in state
     - Redirect to [page]
     - Show welcome message: "Welcome back, [Name]!"
   - On error:
     - Show user-friendly error
     - Log technical error to console
   ```

   Sign-Out:
   ```javascript
   - User clicks "Sign out"
   - Show confirmation: "Are you sure you want to sign out?"
   - Call Firebase signOut()
   - Clear user state
   - Redirect to home page
   - Show message: "You've been signed out"
   ```

   Persistence:
   - Keep user logged in across sessions (Firebase handles this)
   - Check auth state on page load
   - Show loading state until auth check completes

4. FIRESTORE INTEGRATION:
   - Associate all user data with `userId`
   - Update existing CRUD functions to filter by current user
   - Migration: [if existing data, how to handle]

5. SECURITY RULES:
   Update Firestore rules to:
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /[collection]/{docId} {
         // Users can only read/write their own data
         allow read, write: if request.auth != null &&
                              request.auth.uid == resource.data.userId;
       }
     }
   }
   ```

6. UI/UX:
   - Protected routes: Redirect to sign-in if not authenticated
   - Show sign-in prompt on protected actions
   - Graceful experience for unauthenticated users (show demo/preview)

ACCEPTANCE CRITERIA:
- Users can sign in with [method] in < 3 clicks
- Authentication state persists across page refreshes
- All user data is properly isolated
- Security rules prevent unauthorized access
- Sign-out clears all user state

OUTPUT:
- Authentication configuration
- Sign-in/sign-out UI components
- Auth state management
- Updated Firestore rules
- Protected route logic
```

---

## Deployment

### Template: Deploy to Firebase Hosting

```
ROLE: You are a DevOps engineer specializing in Firebase deployments.

TASK:
Deploy this application to production using Firebase App Hosting with proper configuration and optimization.

PREPARATION CHECKLIST:
1. ✓ All files are properly organized
2. ✓ Environment variables are configured
3. ✓ API keys are set up correctly
4. ✓ Firestore security rules are in place
5. ✓ App has been tested locally

DEPLOYMENT STEPS:

1. FIREBASE CONFIGURATION:
   - Review firebase.json for correct settings
   - Set public directory: [directory name]
   - Configure redirects/rewrites if needed
   - Set up hosting headers (security, caching)

2. BUILD OPTIMIZATION:
   Before deploying, optimize:
   - Minify CSS and JavaScript
   - Compress images (use WebP where supported)
   - Remove console.logs and debug code
   - Bundle and optimize assets
   - Generate sourcemaps for debugging

3. ENVIRONMENT SETUP:
   - Ensure Genkit is configured for production
   - Set Firebase project ID correctly
   - Configure CORS if needed
   - Enable required Firebase services:
     - Firestore
     - Authentication (if used)
     - Storage (if needed)
     - Functions (if used)

4. DEPLOY:
   - Run deployment command
   - Monitor deployment progress
   - Wait for deployment completion
   - Verify deployed URL is accessible

5. POST-DEPLOYMENT VERIFICATION:
   Test in production:
   - [ ] Home page loads correctly
   - [ ] AI features work
   - [ ] Database read/write operations work
   - [ ] Authentication works (if implemented)
   - [ ] Mobile responsiveness
   - [ ] HTTPS is enabled
   - [ ] No console errors
   - [ ] Performance is acceptable (Lighthouse score > 80)

6. PERFORMANCE CHECK:
   - Run Lighthouse audit
   - Check Core Web Vitals:
     - LCP (Largest Contentful Paint) < 2.5s
     - FID (First Input Delay) < 100ms
     - CLS (Cumulative Layout Shift) < 0.1

EXPECTED OUTPUT:
- Deployment success confirmation
- Live URL: https://[project-name].web.app
- Deployment summary (time, files deployed, warnings)
- Performance metrics

ROLLBACK PLAN:
- If deployment fails or has critical issues:
  - Note the error message
  - Check Firebase Console for detailed logs
  - Can rollback to previous version if needed

OUTPUT:
Provide the live deployment URL once complete so I can:
- Update the about page with the link
- Test the production app
- Share with others
```

---

## Debugging & Fixes

### Template: Debug Specific Issue

```
ISSUE DESCRIPTION:
[Describe what's not working - be as specific as possible]

EXPECTED BEHAVIOR:
When I [action], the app should [expected result].

ACTUAL BEHAVIOR:
When I [action], the app [actual result].

ERROR MESSAGES:
[Paste complete error messages from console, including stack traces]
```
[If no error messages, write: "No error messages in console"]
```

STEPS TO REPRODUCE:
1. [Step 1]
2. [Step 2]
3. [Step 3]
4. [Issue occurs]

ENVIRONMENT:
- Browser: [Chrome/Firefox/Safari/Edge + version]
- Device: [Desktop/Mobile/Tablet]
- Screen size: [if relevant]

TASK:
Debug this issue systematically and provide a fix.

DEBUGGING APPROACH:
1. Analyze the error message and stack trace
2. Identify the root cause
3. Explain why this is happening in simple terms
4. Provide the fix with explanation
5. Suggest how to prevent similar issues

ACCEPTANCE CRITERIA:
- Issue is completely resolved
- No new issues introduced
- Explanation helps me understand the problem
- Preventive measures suggested

OUTPUT:
- Root cause analysis
- Fixed code with comments explaining changes
- Testing steps to verify fix
- Prevention recommendations
```

### Template: Fix Performance Issue

```
ROLE: You are a web performance optimization expert.

PERFORMANCE ISSUE:
The [specific feature/page] is [slow/laggy/freezing] when [user action].

MEASUREMENTS:
- Current load time: [X] seconds
- Desired load time: [Y] seconds
- Bottleneck: [if known]

TASK:
Identify and fix performance bottlenecks.

ANALYSIS STEPS:
1. Profile the slow operation
2. Identify bottlenecks (network/rendering/JavaScript/etc)
3. Propose optimizations
4. Implement fixes
5. Measure improvement

COMMON OPTIMIZATIONS TO CONSIDER:
- Debounce/throttle user inputs
- Lazy load images and components
- Reduce unnecessary re-renders
- Optimize database queries
- Cache frequently accessed data
- Use async/await properly
- Minimize DOM manipulations
- Use efficient CSS selectors

ACCEPTANCE CRITERIA:
- Performance improved by at least 50%
- User experience feels smooth (60fps)
- No degradation in functionality

OUTPUT:
- Performance analysis
- Optimized code
- Before/after metrics
```

---

## Performance Optimization

### Template: Optimize Initial Load Time

```
ROLE: You are a web performance engineer focused on Core Web Vitals.

CURRENT STATE:
The app's initial load time is [X] seconds. Target is [Y] seconds.

TASK:
Optimize the application for faster initial page load.

OPTIMIZATION TECHNIQUES:

1. CODE SPLITTING:
   - Split large JavaScript files into smaller chunks
   - Load critical code first, defer non-critical code
   - Use dynamic imports for heavy features

2. ASSET OPTIMIZATION:
   - Minify HTML, CSS, JavaScript
   - Compress images (WebP format, appropriate sizes)
   - Use responsive images with srcset
   - Lazy load images below the fold

3. CACHING STRATEGY:
   - Set appropriate cache headers
   - Use service worker for offline support
   - Cache static assets aggressively
   - Version cache keys to bust when needed

4. CRITICAL RENDERING PATH:
   - Inline critical CSS
   - Defer non-critical CSS
   - Async load JavaScript where possible
   - Minimize render-blocking resources

5. REDUCE BUNDLE SIZE:
   - Remove unused dependencies
   - Tree-shake dead code
   - Use CDN for large libraries
   - Analyze bundle with webpack-bundle-analyzer

ACCEPTANCE CRITERIA:
- Initial load time < [target] seconds
- Lighthouse Performance score > 90
- First Contentful Paint < 1.5s
- Time to Interactive < 3s

OUTPUT:
- Optimized code
- Configuration changes
- Performance metrics comparison
```

---

## Special Use Cases

### Template: Add Offline Support

```
ROLE: You are a Progressive Web App (PWA) specialist.

TASK:
Add offline functionality so users can continue using core features without internet.

REQUIREMENTS:

1. SERVICE WORKER:
   - Cache critical assets (HTML, CSS, JS, images)
   - Cache strategy: Network first, fall back to cache
   - Update cache on new version

2. OFFLINE FEATURES:
   What should work offline:
   - [Feature 1]
   - [Feature 2]

   What requires internet (disable gracefully):
   - AI features (show "Offline" message)
   - Database sync (queue for later)

3. SYNC:
   - Queue failed operations (save, update, delete)
   - Retry when connection restored
   - Show sync status to user

4. UI INDICATORS:
   - Show online/offline status
   - Disable online-only features when offline
   - Queue indicator: "X changes pending sync"

ACCEPTANCE CRITERIA:
- Core features work offline
- Data queued when offline, synced when online
- Clear offline indicators

OUTPUT:
- Service worker code
- Offline feature implementation
- Sync logic
```

---

## Tips for Using This Library

### How to Customize Prompts

1. **Replace bracketed placeholders** with your specific details
2. **Remove sections** that don't apply to your use case
3. **Add details** specific to your app
4. **Combine prompts** for complex features

### Prompt Engineering Principles Used

✅ **Clear Role Assignment** - AI knows its expertise
✅ **Structured Format** - Consistent organization
✅ **Specific Requirements** - No ambiguity
✅ **Acceptance Criteria** - Clear success definition
✅ **Output Specification** - Know what you'll get

### Best Practices

- **Be specific** - Vague prompts get vague results
- **Include examples** - Show what you want
- **Set constraints** - Define boundaries
- **Request explanations** - Understand the code
- **Iterate** - Refine with follow-up prompts

---

**Happy Building!** 🚀

Use these prompts to accelerate your Firebase Studio development and ship faster!
