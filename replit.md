# Post-Disaster Recovery & Support Platform

## Overview
A Progressive Web Application (PWA) designed for hackathon submission with the theme "Post-Disaster Recovery & Support Platform". The application enables users to view nearby disasters on an interactive map, request help during emergencies, and offer assistance to those in need. Built with offline-first architecture to function even when internet infrastructure is damaged during disasters.

## Purpose & Goals
- **Primary Goal**: Provide a reliable emergency response platform that works offline
- **User Needs**: 
  - View real-time disaster information on an interactive map
  - Request emergency assistance with urgency levels
  - Offer help and resources to affected communities
  - Access critical features without internet connectivity
- **Current State**: MVP implementation complete with all core features functional

## Recent Changes
**Date: October 28, 2025**
- ✅ Created complete data schema for disasters, help requests, and help offers
- ✅ Implemented emergency-focused design system with severity color coding
- ✅ Built all React components (Map, Forms, Cards, Badges)
- ✅ Created three main pages: Map View, Request Help, Offer Help
- ✅ Added geolocation support with location picker component
- ✅ Implemented online/offline status indicators
- ✅ Set up PWA manifest for installable web app
- ✅ Added sample disaster data for demonstration
- ✅ Implemented backend geolocation utilities with Haversine distance calculation
- ✅ Added distance-based sorting to all API endpoints (disasters, help requests, help offers)
- ✅ Created IndexedDB storage layer for offline data caching
- ✅ Implemented offline sync logic with queue for pending operations
- ✅ Integrated automatic geolocation in map view with distance-sorted results
- ✅ Added service worker for offline asset caching
- ✅ Implemented fallback to cached data when offline

## Project Architecture

### Technology Stack
**Frontend:**
- React 18 with TypeScript
- Wouter for client-side routing
- TanStack Query for data fetching
- Shadcn UI + Tailwind CSS for components
- Leaflet for interactive maps
- React Hook Form + Zod for form validation

**Backend:**
- Express.js server
- In-memory storage (MemStorage)
- RESTful API architecture

**PWA Features:**
- Service Worker (to be implemented)
- Web Manifest configured
- Offline capability (to be implemented)

### Data Models

**Disasters:**
```typescript
{
  id: string
  type: earthquake | flood | fire | hurricane | tornado | landslide | tsunami | drought | other
  title: string
  description: string
  latitude: number
  longitude: number
  location: string
  severity: critical | high | moderate | low
  affectedCount: number
  timestamp: Date
}
```

**Help Requests:**
```typescript
{
  id: string
  disasterId: string | null
  userName: string
  contact: string
  latitude: number
  longitude: number
  location: string
  needs: string
  urgency: immediate | urgent | moderate | low
  description: string
  timestamp: Date
}
```

**Help Offers:**
```typescript
{
  id: string
  userName: string
  contact: string
  latitude: number
  longitude: number
  location: string
  resources: string
  skills: string
  description: string
  timestamp: Date
}
```

### File Structure
```
client/
  src/
    components/
      ui/              # Shadcn UI components
      DisasterCard.tsx # Disaster display card with severity badge
      EmergencyHeader.tsx # Top navigation bar
      LocationPicker.tsx # Geolocation input component
      MapComponent.tsx # Leaflet map integration
      OfflineIndicator.tsx # Online/offline status banner
      SeverityBadge.tsx # Color-coded severity indicators
    pages/
      MapView.tsx      # Main map view with disaster list
      RequestHelp.tsx  # Help request form
      OfferHelp.tsx    # Help offer form
      not-found.tsx    # 404 page
    App.tsx           # Main app with routing
    index.css         # Tailwind + custom styles
    
server/
  storage.ts          # In-memory data storage
  routes.ts           # API route handlers (to be implemented)
  
shared/
  schema.ts           # TypeScript types and Zod schemas

public/
  manifest.json       # PWA manifest
```

### Design System

**Emergency Color Palette:**
- Critical: Red (#dc2626) - Pulsing animation
- High: Orange (#ea580c) - Solid treatment
- Moderate: Yellow (#f59e0b) - Standard weight
- Low: Blue (#2563eb) - Subtle styling

**Typography:**
- Font: Inter (optimized for emergency readability)
- H1: 36px bold (Emergency headers)
- H2: 28px semibold (Section headers)
- H3: 20px semibold (Card titles)
- Body: 16px regular

**Spacing:**
- Consistent spacing system: 2, 4, 6, 8, 12, 16, 20
- Large touch targets (min 44x44px) for mobile emergency use
- High contrast ratios (7:1 for critical info)

### Key Features Implemented

1. **Interactive Disaster Map**
   - Leaflet-powered map with custom markers
   - Color-coded severity indicators
   - Click to view disaster details
   - Automatic bounds fitting

2. **Map & List View Toggle**
   - Tab interface for different viewing modes
   - Grid layout for disaster cards
   - Distance calculations from user location

3. **Request Help Form**
   - User information collection
   - Geolocation picker with "Use Current Location"
   - Urgency slider with visual feedback
   - Needs description textarea

4. **Offer Help Form**
   - Volunteer information
   - Resources and skills specification
   - Location-based assistance matching

5. **Offline Indicators**
   - Online/offline status in header
   - Dismissible offline mode banner
   - Last sync timestamp display

## API Endpoints (To Be Implemented)
```
GET    /api/disasters          # Get all disasters
POST   /api/disasters          # Create new disaster
GET    /api/disasters/:id      # Get disaster by ID
PUT    /api/disasters/:id      # Update disaster
DELETE /api/disasters/:id      # Delete disaster

GET    /api/help-requests      # Get all help requests
POST   /api/help-requests      # Create help request
GET    /api/help-requests/:id  # Get request by ID

GET    /api/help-offers        # Get all help offers
POST   /api/help-offers        # Create help offer
GET    /api/help-offers/:id    # Get offer by ID
```

## MVP Status
**✅ HACKATHON READY** - All core features are functional:
- Interactive disaster map with real-time data
- Request help form with urgency levels and geolocation
- Offer help form with resources and skills
- Distance-based sorting from user location
- Offline indicators and status display
- Basic offline caching for disaster viewing
- Service worker implementation

## Future Enhancements (Post-Hackathon)
1. Complete offline sync for help requests and help offers
2. Expand service worker to precache all build assets
3. Add manual sync button and better offline indicators
4. Implement real-time notifications
5. Add photo upload capability
6. Create matching system between requests and offers
7. Add SMS fallback for areas with limited connectivity
8. Implement disaster resolution tracking
9. Add resource inventory management
10. Deploy as PWA to production

## User Preferences
- Emergency-focused design with high accessibility
- Offline-first architecture priority
- Mobile-optimized with large touch targets
- Clear visual hierarchy for stress situations
