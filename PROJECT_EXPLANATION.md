# WanderWise AI Trip Planner - Complete Project Explanation

## 📚 Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture & Flow](#architecture--flow)
3. [Tech Stack Deep Dive](#tech-stack-deep-dive)
4. [Component-by-Component Breakdown](#component-by-component-breakdown)
5. [Data Flow & State Management](#data-flow--state-management)
6. [API Integrations](#api-integrations)
7. [Interview Questions](#interview-questions)

---

## 🎯 Project Overview

### What is WanderWise?
**WanderWise** is an AI-powered web application that helps users create personalized travel itineraries. Instead of manually researching destinations, hotels, and attractions, users simply provide:
- **Destination** (where they want to go)
- **Duration** (how many days)
- **Budget** (Budget-Friendly, Mid-Range, or Luxury)
- **Traveler Type** (Solo, Couple, Family, or Group)

The AI then generates a complete travel plan with:
- Hotel recommendations with prices and ratings
- Day-wise itinerary with attractions
- Best times to visit each place
- Ticket pricing information
- Geographic coordinates for mapping

### Why This Project Matters
- **Real-world Application**: Solves an actual problem (travel planning)
- **Modern Tech Stack**: Uses cutting-edge technologies
- **Full-Stack Integration**: Combines frontend, backend services, and AI
- **User Authentication**: Secure login system
- **Data Persistence**: Saves user trips for future reference

---

## 🏗️ Architecture & Flow

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INTERFACE (React)                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Hero   │  │  Create  │  │   View   │  │  History │   │
│  │  Page    │  │   Trip   │  │   Trip   │  │   Page   │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    ROUTING (React Router)                   │
│              /  /create-trip  /view-trip/:id  /history      │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    SERVICES LAYER                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  AIModel     │  │  Firebase    │  │  GlobalApi   │     │
│  │  (Gemini AI) │  │  (Auth+DB)   │  │  (LocationIQ)│     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    EXTERNAL APIs                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Gemini  │  │ Firebase │  │LocationIQ│  │  Pexels  │   │
│  │    AI    │  │          │  │          │  │   API    │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
└─────────────────────────────────────────────────────────────┘
```

### User Journey Flow

1. **Landing Page (Hero)**
   - User sees attractive homepage with destination gallery
   - Clicks "Get Started" button

2. **Create Trip Page**
   - User fills form:
     - Location search (with autocomplete)
     - Number of days
     - Budget selection
     - Traveler type selection
   - If not logged in → Google OAuth dialog appears
   - After login → "Plan My Journey" button generates trip

3. **AI Processing**
   - Form data sent to Gemini AI with structured prompt
   - AI generates JSON response with hotels and itinerary
   - Data saved to Firebase Firestore

4. **View Trip Page**
   - Displays generated trip with:
     - Destination info
     - Hotel cards with images
     - Day-wise itinerary with maps
     - Best times to visit

5. **History Page**
   - Shows all previous trips for logged-in user
   - User can click to view any past trip

---

## 🛠️ Tech Stack Deep Dive

### Frontend Technologies

#### 1. **React 18.3.1**
- **What it is**: JavaScript library for building user interfaces
- **Why used**: Component-based architecture, efficient rendering, large ecosystem
- **Key Features Used**:
  - Functional Components with Hooks (`useState`, `useEffect`)
  - Component composition
  - Props passing

#### 2. **Vite 5.4.10**
- **What it is**: Next-generation frontend build tool
- **Why used**: Fast development server, instant HMR (Hot Module Replacement)
- **Advantages over Create React App**:
  - Faster startup (uses native ES modules)
  - Faster builds
  - Better developer experience

#### 3. **React Router DOM 6.28.0**
- **What it is**: Declarative routing for React applications
- **Why used**: Enables single-page application (SPA) navigation
- **Routes in this project**:
  - `/` - Home page
  - `/create-trip` - Trip creation form
  - `/view-trip/:tripId` - Dynamic route for viewing specific trip
  - `/history` - User's trip history

#### 4. **Tailwind CSS 3.4.15**
- **What it is**: Utility-first CSS framework
- **Why used**: Rapid UI development, responsive design, no CSS file management
- **Features Used**:
  - Responsive breakpoints (`sm:`, `md:`, `lg:`, `xl:`)
  - Utility classes for spacing, colors, flexbox, grid
  - Custom configuration

#### 5. **ShadCN UI Components**
- **What it is**: Re-usable component library built on Radix UI
- **Why used**: Accessible, customizable, modern components
- **Components Used**:
  - Button, Input, Dialog, Popover, Sheet

#### 6. **Sonner (Toast Notifications)**
- **What it is**: Toast notification library
- **Why used**: User feedback for actions (errors, success messages)

### Backend Services & APIs

#### 1. **Firebase 11.0.2**
- **What it is**: Google's Backend-as-a-Service (BaaS) platform
- **Services Used**:
  
  **a) Firebase Authentication**
  - Google OAuth integration
  - Secure user login
  - User session management
  
  **b) Firestore Database**
  - NoSQL document database
  - Stores trip data as JSON documents
  - Collection: `AITrips`
  - Document structure:
    ```json
    {
      "id": "timestamp",
      "userEmail": "user@example.com",
      "userSelection": { location, noOfDays, budget, traveler },
      "tripData": { hotelOptions: [], itinerary: [] }
    }
    ```

#### 2. **Google Gemini AI (@google/generative-ai 0.21.0)**
- **What it is**: Google's generative AI model
- **Why used**: Generates structured travel plans from user input
- **Model Used**: `gemini-1.5-flash` (fast, efficient)
- **Configuration**:
  - Temperature: 1 (creative responses)
  - Response format: JSON
  - Max tokens: 8192

#### 3. **LocationIQ API**
- **What it is**: Geocoding and location services
- **Why used**: Convert location names to coordinates
- **Endpoints Used**:
  - Forward geocoding: Search place → Get coordinates
  - Reverse geocoding: Coordinates → Get place name

#### 4. **Pexels API**
- **What it is**: Free stock photo API
- **Why used**: Fetch destination and hotel images

#### 5. **Nominatim API (OpenStreetMap)**
- **What it is**: Free geocoding service
- **Why used**: Location autocomplete in search input
- **No API key required** (free tier with rate limits)

### Additional Libraries

#### 1. **Axios 1.7.7**
- **What it is**: HTTP client for making API requests
- **Why used**: Better than fetch API (interceptors, automatic JSON parsing)

#### 2. **React Leaflet 5.0.0**
- **What it is**: React wrapper for Leaflet.js mapping library
- **Why used**: Display interactive maps for destinations

#### 3. **React Google OAuth (@react-oauth/google 0.12.1)**
- **What it is**: React library for Google authentication
- **Why used**: Simplified Google login implementation

#### 4. **Lucide React & React Icons**
- **What it is**: Icon libraries
- **Why used**: Beautiful, consistent icons throughout the app

---

## 🔧 Component-by-Component Breakdown

### 1. **main.jsx** (Entry Point)
**Purpose**: Application entry point, sets up routing and providers

**Key Responsibilities**:
- Initializes React app with `createRoot`
- Sets up React Router with all routes
- Wraps app with `GoogleOAuthProvider` for authentication
- Includes `Toaster` for notifications
- Renders `Header` component (visible on all pages)

**Code Flow**:
```javascript
createRoot → StrictMode → GoogleOAuthProvider → Header + RouterProvider
```

### 2. **App.jsx** (Root Component)
**Purpose**: Main app component, renders Hero section

**Structure**:
- Simple wrapper that renders `<Hero />` component
- Acts as the home page (`/` route)

### 3. **Header.jsx** (Navigation Bar)
**Purpose**: Persistent navigation across all pages

**Features**:
- Logo and app name
- Conditional rendering based on auth state:
  - **Not logged in**: "Sign In" button
  - **Logged in**: "Create Trip", "History" buttons + user profile dropdown
- Mobile responsive with hamburger menu
- Google OAuth login dialog

**State Management**:
- `user`: Current logged-in user (from localStorage)
- `openDialog`: Controls login dialog visibility

### 4. **Hero.jsx** (Landing Page)
**Purpose**: Attractive homepage to attract users

**Sections**:
1. **Hero Banner**: Full-screen background image with call-to-action
2. **About Section**: Explains app features
3. **Gallery**: Shows destination images
4. **Footer**: Copyright information

**Design**: Responsive, mobile-first approach

### 5. **CreateTrip/index.jsx** (Trip Creation Form)
**Purpose**: Main form where users input trip preferences

**Form Fields**:
1. **Location Search** (`LocationSearchInput` component)
   - Autocomplete using Nominatim API
   - Debounced search (400ms delay)
   - Shows suggestions dropdown

2. **Number of Days**
   - Number input
   - Validation: Max 10 days

3. **Budget Selection**
   - Three options: Budget-Friendly, Mid-Range, Luxury
   - Visual cards with icons
   - Selected state styling

4. **Traveler Type**
   - Four options: Solo, Couple, Family, Group
   - Visual cards with icons

**Process Flow**:
```
User fills form → Clicks "Plan My Journey" 
→ Check if logged in (if not, show login dialog)
→ Validate form data
→ Create AI prompt with user inputs
→ Call Gemini AI API
→ Parse JSON response
→ Save to Firestore
→ Navigate to view-trip page
```

**Key Functions**:
- `handleInputChange`: Updates form state
- `OnGenerateTrip`: Main function that triggers AI generation
- `SaveAiTrip`: Saves generated trip to Firebase
- `GetUserProfile`: Handles Google OAuth callback

### 6. **LocationSearchInput.jsx** (Location Autocomplete)
**Purpose**: Smart location search with autocomplete

**How it works**:
1. User types in input (minimum 3 characters)
2. Debounced API call to Nominatim (400ms delay)
3. Shows dropdown with suggestions
4. User selects location → calls `onSelect` callback

**Technical Details**:
- Uses `useEffect` with cleanup for debouncing
- Prevents unnecessary API calls
- Free API (no key required, but has rate limits)

### 7. **ViewTrip/[tripId]/index.jsx** (Trip Display Page)
**Purpose**: Displays generated trip details

**Data Fetching**:
- Uses `useParams` to get `tripId` from URL
- Fetches trip document from Firestore
- Displays loading state

**Components Rendered**:
1. `InfoSection`: Trip overview (destination, dates, etc.)
2. `Hotels`: Grid of hotel cards
3. `PlacesToVisit`: Day-wise itinerary
4. `Footer`: Additional trip information

### 8. **History/index.jsx** (Trip History)
**Purpose**: Shows all previous trips for logged-in user

**Data Fetching**:
- Queries Firestore: `where('userEmail', '==', user.email)`
- Maps documents to trip cards
- Shows loading skeleton

**Features**:
- Grid layout (responsive: 2 cols mobile, 3 cols desktop)
- Loading state with skeleton loaders
- Empty state message
- Click on card → navigate to view-trip page

### 9. **AIModel.jsx** (AI Service)
**Purpose**: Handles Gemini AI integration

**Configuration**:
- Model: `gemini-1.5-flash`
- Temperature: 1 (creative)
- Response format: JSON
- System prompt with example (few-shot learning)

**How it works**:
- Creates chat session with conversation history
- Sends user prompt with trip details
- Returns structured JSON response

### 10. **firebaseConfig.jsx** (Firebase Setup)
**Purpose**: Initializes Firebase services

**Exports**:
- `app`: Firebase app instance
- `db`: Firestore database instance

**Configuration**:
- Uses environment variables for security
- No hardcoded credentials

### 11. **GlobalApi.jsx** (External API Services)
**Purpose**: Centralized API functions

**Functions**:
- `getPlaceDetails`: LocationIQ forward geocoding
- `getPlaceByCoords`: LocationIQ reverse geocoding
- `getPlacePhotoFromPexels`: Fetch images from Pexels

---

## 🔄 Data Flow & State Management

### State Management Approach
This project uses **local component state** (React hooks) rather than global state management (Redux, Zustand, etc.). This is appropriate because:
- State is mostly local to components
- No complex shared state
- Simpler architecture for this use case

### State Flow Examples

#### 1. **User Authentication Flow**
```
User clicks "Sign In" 
→ Opens Google OAuth dialog
→ User authorizes
→ Get access token
→ Fetch user profile from Google API
→ Store in localStorage
→ Update Header component state
→ Re-render with user menu
```

#### 2. **Trip Creation Flow**
```
User fills form → State updates in CreateTrip component
→ User clicks "Plan My Journey"
→ Check localStorage for user
→ Validate form data
→ Create prompt string
→ Call Gemini AI (async)
→ Show loading state
→ Receive JSON response
→ Parse and save to Firestore
→ Navigate to view-trip page
```

#### 3. **Trip Viewing Flow**
```
User navigates to /view-trip/:tripId
→ useParams extracts tripId
→ useEffect triggers data fetch
→ Query Firestore for document
→ Update component state
→ Render trip details
```

### Data Persistence
- **Firestore**: Trip data (persistent, cloud-based)
- **localStorage**: User session (temporary, client-side)
  - Stores user object after login
  - Cleared on logout

---

## 🌐 API Integrations

### 1. **Google Gemini AI Integration**

**Endpoint**: `chatSession.sendMessage(prompt)`

**Request Flow**:
```javascript
const FINAL_PROMPT = AI_PROMPT
  .replace('{location}', formData?.location.display_name)
  .replace('{totalDays}', formData?.noOfDays)
  .replace('{traveler}', formData?.traveler)
  .replace('{budget}', formData?.budget);

const result = await chatSession.sendMessage(FINAL_PROMPT);
const tripData = JSON.parse(result?.response?.text());
```

**Response Structure**:
```json
{
  "hotelOptions": [
    {
      "hotelName": "Hotel Name",
      "hotelAddress": "Address",
      "price": "$100-150",
      "hotelImageUrl": "url",
      "geoCoordinates": "lat, lng",
      "rating": "4.5 stars",
      "description": "Description"
    }
  ],
  "itinerary": [
    {
      "day": 1,
      "plan": [
        {
          "placeName": "Place Name",
          "placeDetails": "Details",
          "placeImageUrl": "url",
          "geoCoordinates": "lat, lng",
          "ticketPricing": "$20",
          "rating": "4.5 stars",
          "time": "Morning 9:00 AM"
        }
      ]
    }
  ]
}
```

### 2. **Firebase Firestore Integration**

**Write Operation** (Saving Trip):
```javascript
await setDoc(doc(db, "AITrips", docId), {
  userSelection: formData,
  tripData: JSON.parse(TripData),
  userEmail: user?.email,
  id: docId
});
```

**Read Operation** (Fetching Single Trip):
```javascript
const docRef = doc(db, 'AITrips', tripId);
const docSnap = await getDoc(docRef);
if (docSnap.exists()) {
  setTrip(docSnap.data());
}
```

**Query Operation** (Fetching User Trips):
```javascript
const q = query(
  collection(db, 'AITrips'),
  where('userEmail', '==', user?.email)
);
const querySnapshot = await getDocs(q);
```

### 3. **Google OAuth Integration**

**Login Flow**:
```javascript
const login = useGoogleLogin({
  onSuccess: (codeResp) => GetUserProfile(codeResp),
  onError: (error) => console.log(error)
});

// After successful OAuth
axios.get(`https://www.googleapis.com/oauth2/v1/userinfo?access_token=${token}`)
  .then((resp) => {
    localStorage.setItem('user', JSON.stringify(resp.data));
  });
```

### 4. **LocationIQ API**

**Forward Geocoding**:
```javascript
GET https://us1.locationiq.com/v1/search.php?
  key=API_KEY&
  q=location_name&
  format=json
```

**Response**: Array of location objects with coordinates

### 5. **Nominatim API** (OpenStreetMap)

**Location Search**:
```javascript
GET https://nominatim.openstreetmap.org/search?
  q=query&
  format=json&
  addressdetails=1&
  limit=5
```

**No API key required** (free, but rate-limited)

---

## 💼 Interview Questions

### React Fundamentals

#### Q1: Explain the difference between `useState` and `useEffect` hooks.
**Answer**:
- `useState`: Manages component state, returns `[value, setter]` pair. Triggers re-render when state changes.
- `useEffect`: Handles side effects (API calls, subscriptions, DOM manipulation). Runs after render. Can have dependencies array to control when it runs.

**Example from project**:
```javascript
// useState example
const [formData, setFormData] = useState([]);

// useEffect example
useEffect(() => {
  tripId && GetTripData();
}, [tripId]);
```

#### Q2: What is the purpose of the dependency array in `useEffect`?
**Answer**: Controls when the effect runs:
- Empty array `[]`: Runs once on mount
- With values `[tripId]`: Runs when `tripId` changes
- No array: Runs on every render (usually avoid)

#### Q3: How does React Router work in this project?
**Answer**: 
- `createBrowserRouter`: Creates router configuration
- `RouterProvider`: Renders routes
- `useNavigate`: Programmatic navigation
- `useParams`: Extracts route parameters (like `:tripId`)

**Example**:
```javascript
const navigate = useNavigate();
navigate('/view-trip/' + docId);

const { tripId } = useParams(); // Gets :tripId from URL
```

#### Q4: What is the difference between `useNavigate` and `Link` component?
**Answer**:
- `Link`: Declarative navigation (renders as `<a>` tag)
- `useNavigate`: Imperative navigation (function call)

**When to use**:
- `Link`: User clicks button/link
- `useNavigate`: After async operation (like saving to database)

### Firebase & Backend

#### Q5: Explain Firestore's document structure and how queries work.
**Answer**:
- **Structure**: Collections → Documents → Fields
- **This project**: Collection `AITrips`, each document is a trip
- **Queries**: Use `where()` to filter, `getDocs()` to fetch

**Example**:
```javascript
// Query user's trips
const q = query(
  collection(db, 'AITrips'),
  where('userEmail', '==', user?.email)
);
```

#### Q6: What are the security considerations when using Firebase?
**Answer**:
- Use environment variables for config (never commit keys)
- Set up Firestore security rules
- Validate data before saving
- Use Firebase Authentication for user identity

#### Q7: How does Google OAuth work in this application?
**Answer**:
1. User clicks "Sign In"
2. `useGoogleLogin` opens Google OAuth popup
3. User authorizes → receives access token
4. Fetch user info from Google API using token
5. Store user data in localStorage
6. Use user email to query Firestore

### AI Integration

#### Q8: How does the Gemini AI integration work?
**Answer**:
1. Initialize `GoogleGenerativeAI` with API key
2. Get model instance (`gemini-1.5-flash`)
3. Create chat session with system prompt (few-shot learning)
4. Send user prompt with trip details
5. Receive JSON response
6. Parse and use in application

**Key Configuration**:
- `temperature: 1`: More creative responses
- `responseMimeType: "application/json"`: Ensures JSON format
- System prompt with example: Teaches AI the expected format

#### Q9: What is few-shot learning in the context of this project?
**Answer**: Providing examples in the prompt to guide AI behavior. The `AIModel.jsx` includes a conversation history with an example trip plan, teaching the AI the expected JSON structure.

### API & HTTP

#### Q10: Why use Axios instead of fetch?
**Answer**:
- Automatic JSON parsing
- Request/response interceptors
- Better error handling
- Request cancellation
- Timeout support

#### Q11: What is debouncing and where is it used?
**Answer**: Delaying function execution until user stops typing. Used in `LocationSearchInput` to avoid excessive API calls.

**Implementation**:
```javascript
const debounce = setTimeout(fetchLocations, 400);
return () => clearTimeout(debounce); // Cleanup
```

### State Management

#### Q12: Why doesn't this project use Redux or Context API?
**Answer**:
- State is mostly local to components
- No complex shared state
- Simpler architecture
- Easier to understand and maintain

**When to use Redux/Context**:
- Multiple components need same state
- Complex state logic
- Large application

### Performance & Optimization

#### Q13: How does Vite improve development experience?
**Answer**:
- **Fast HMR**: Instant updates without full page reload
- **Native ES modules**: No bundling in dev
- **Optimized builds**: Uses Rollup for production
- **Better DX**: Faster startup, clearer error messages

#### Q14: What are React's key optimizations used here?
**Answer**:
- **Component memoization**: Could use `React.memo` for expensive components
- **Lazy loading**: Could use `React.lazy` for code splitting
- **Debouncing**: Prevents unnecessary API calls
- **Conditional rendering**: Only render what's needed

### CSS & Styling

#### Q15: Explain Tailwind CSS's utility-first approach.
**Answer**: Instead of writing custom CSS, use utility classes:
- `flex`, `grid`: Layout
- `px-5`, `py-3`: Spacing
- `text-blue-700`: Colors
- `sm:`, `md:`, `lg:`: Responsive breakpoints

**Benefits**:
- Faster development
- Consistent design
- No CSS file management
- Smaller bundle size (with purging)

#### Q16: How does responsive design work with Tailwind?
**Answer**: Mobile-first approach with breakpoints:
```javascript
className="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4"
// 2 cols on mobile, 3 on tablet, 4 on desktop
```

### Security

#### Q17: How are API keys secured in this project?
**Answer**:
- Stored in `.env.local` file (not committed to git)
- Accessed via `import.meta.env.VITE_*`
- Only `VITE_*` variables are exposed to client
- Server-side keys should never be in client code

#### Q18: What are the security risks of storing user data in localStorage?
**Answer**:
- **XSS attacks**: Malicious scripts can access localStorage
- **No encryption**: Data stored in plain text
- **Solution**: Use httpOnly cookies for sensitive data, or encrypt localStorage

### Error Handling

#### Q19: How is error handling implemented?
**Answer**:
- Try-catch blocks for async operations
- Toast notifications for user feedback
- Console logging for debugging
- Could improve: More specific error messages, error boundaries

### Testing (Potential Question)

#### Q20: How would you test this application?
**Answer**:
- **Unit tests**: Jest + React Testing Library for components
- **Integration tests**: Test API calls with mocks
- **E2E tests**: Cypress/Playwright for user flows
- **Test cases**:
  - Form validation
  - API error handling
  - Authentication flow
  - Data persistence

---

## 🎓 Key Concepts to Master

### For Beginners:
1. **React Hooks**: `useState`, `useEffect`, `useNavigate`, `useParams`
2. **Component Lifecycle**: When components mount, update, unmount
3. **Props vs State**: When to use each
4. **Event Handling**: onClick, onChange, etc.
5. **Conditional Rendering**: Ternary operators, && operator
6. **Async/Await**: Handling promises
7. **API Integration**: Fetching data, error handling
8. **Routing**: Navigation between pages
9. **Form Handling**: Controlled inputs, validation
10. **CSS Frameworks**: Tailwind utility classes

### For Intermediate:
1. **Custom Hooks**: Reusable logic extraction
2. **Context API**: Global state management
3. **Performance Optimization**: Memoization, lazy loading
4. **Error Boundaries**: Catching React errors
5. **TypeScript**: Type safety (project uses JS, but TS is common)
6. **State Management Libraries**: Redux, Zustand
7. **Testing**: Unit, integration, E2E tests
8. **Build Tools**: Vite, Webpack understanding
9. **Deployment**: Netlify, Vercel, AWS
10. **CI/CD**: Automated testing and deployment

---

## 📝 Project Strengths for Interviews

1. **Real-world Application**: Solves actual problem
2. **Full-Stack Integration**: Frontend + Backend + AI
3. **Modern Tech Stack**: Latest versions, best practices
4. **User Authentication**: OAuth implementation
5. **Database Integration**: Firestore queries
6. **API Integration**: Multiple external APIs
7. **Responsive Design**: Mobile-first approach
8. **State Management**: Proper React patterns
9. **Error Handling**: User feedback mechanisms
10. **Code Organization**: Clean structure, separation of concerns

---

## 🚀 Potential Improvements

1. **Add TypeScript**: Type safety
2. **Error Boundaries**: Catch React errors gracefully
3. **Loading States**: Better UX during API calls
4. **Caching**: Cache API responses to reduce calls
5. **Pagination**: For history page if many trips
6. **Search/Filter**: Filter trips in history
7. **Edit Trip**: Allow users to modify trips
8. **Share Trip**: Generate shareable links
9. **Export PDF**: Download trip as PDF
10. **Offline Support**: Service workers for PWA

---

## 📚 Additional Resources

- **React Documentation**: https://react.dev
- **Firebase Docs**: https://firebase.google.com/docs
- **Gemini AI Docs**: https://ai.google.dev
- **Tailwind CSS**: https://tailwindcss.com
- **React Router**: https://reactrouter.com
- **Vite**: https://vitejs.dev

---

**Good luck with your interviews! 🎉**

