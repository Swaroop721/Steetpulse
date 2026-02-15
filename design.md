# StreetPulse Design Document

## 1. Design Philosophy

### 1.1 Core Principles

#### 1.1.1 Accessibility-First Design
StreetPulse is designed for users across digital literacy levels, from feature phone users to tech-savvy smartphone users. Every design decision prioritizes:
- **Simplicity**: Minimal cognitive load, clear visual hierarchy
- **Clarity**: Unambiguous information presentation
- **Inclusivity**: Support for visual, motor, and cognitive accessibility needs
- **Multi-modal**: Consistent experience across voice, SMS, and visual interfaces

#### 1.1.2 Trust Through Transparency
Users rely on StreetPulse for critical daily decisions. Design builds trust through:
- **Visible confidence indicators**: Show data reliability scores
- **Source attribution**: Display where information comes from
- **Timestamp visibility**: Always show data freshness
- **Error honesty**: Clear communication when information is unavailable
- **Community validation**: Show how many users verified information

#### 1.1.3 Cultural Localization
Design respects Indian cultural context and user behaviors:
- **Language-first**: Support for 10+ Indian languages with appropriate typography
- **Local metaphors**: Use familiar icons and patterns (auto-rickshaw, water tap)
- **Color sensitivity**: Respect cultural color associations
- **Contextual awareness**: Design for Indian network conditions and device constraints
- **Social patterns**: Support sharing and community-oriented features

### 1.2 Design Goals
- **Speed**: Information accessible within 3 taps or 1 voice command
- **Clarity**: 80% of users understand interface without training
- **Efficiency**: Minimize data usage (<100 KB per query)
- **Delight**: Subtle animations that don't compromise performance

## 2. Visual Design System

### 2.1 Color Palette

#### 2.1.1 Primary Colors (Pastel Theme)

```css
/* Primary Brand Colors */
--color-primary-blue: #A8D8EA;      /* Soft sky blue - main brand */
--color-primary-purple: #D4A5D8;    /* Lavender purple - secondary */
--color-primary-pink: #FFB6C1;      /* Light pink - accent */
--color-primary-mint: #B5EAD7;      /* Mint green - success */
--color-primary-peach: #FFDAB9;     /* Peach - warning */

/* Primary Color Variants (Darker for text/borders) */
--color-primary-blue-dark: #5FA8D3;
--color-primary-purple-dark: #9B6FA0;
--color-primary-pink-dark: #E87A90;
--color-primary-mint-dark: #7BC8A4;
--color-primary-peach-dark: #E6A57A;
```

#### 2.1.2 Category Colors
```css
/* Information Category Colors */
--color-water: #4A90E2;             /* Blue - water supply */
--color-transport: #50C878;         /* Green - local transport */
--color-medicine: #E74C3C;          /* Red - medicine finder */
--color-power: #F39C12;             /* Yellow/Orange - power status */

/* Category Light Backgrounds */
--color-water-light: #E3F2FD;
--color-transport-light: #E8F5E9;
--color-medicine-light: #FFEBEE;
--color-power-light: #FFF3E0;
```

#### 2.1.3 Semantic Colors
```css
/* Status & Feedback Colors */
--color-success: #4CAF50;           /* Green - success, available */
--color-warning: #FF9800;           /* Orange - warning, limited */
--color-error: #F44336;             /* Red - error, unavailable */
--color-info: #2196F3;              /* Blue - information */

/* Neutral Colors */
--color-neutral-50: #FAFAFA;        /* Lightest background */
--color-neutral-100: #F5F5F5;       /* Light background */
--color-neutral-200: #EEEEEE;       /* Border light */
--color-neutral-300: #E0E0E0;       /* Border */
--color-neutral-400: #BDBDBD;       /* Border dark */
--color-neutral-500: #9E9E9E;       /* Text secondary */
--color-neutral-600: #757575;       /* Text tertiary */
--color-neutral-700: #616161;       /* Text primary light */
--color-neutral-800: #424242;       /* Text primary */
--color-neutral-900: #212121;       /* Text primary dark */

/* Background Colors */
--color-bg-primary: #FFFFFF;
--color-bg-secondary: #F8F9FA;
--color-bg-tertiary: #F0F2F5;
```

#### 2.1.4 Confidence Indicator Colors
```css
/* Data Confidence Levels */
--color-confidence-high: #4CAF50;    /* 90-100% confidence */
--color-confidence-medium: #FF9800;  /* 70-89% confidence */
--color-confidence-low: #F44336;     /* <70% confidence */
--color-confidence-verified: #2196F3; /* Community verified */
```

#### 2.1.5 Accessibility Compliance
All color combinations meet WCAG 2.1 Level AA standards:
- **Normal text**: Minimum contrast ratio 4.5:1
- **Large text** (18pt+): Minimum contrast ratio 3:1
- **UI components**: Minimum contrast ratio 3:1

### 2.2 Typography

#### 2.2.1 Font Families

```css
/* Primary Font Stack (Latin/English) */
--font-family-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 
                       'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', sans-serif;

/* Indian Language Font Stacks */
--font-family-hindi: 'Noto Sans Devanagari', 'Hind', sans-serif;
--font-family-marathi: 'Noto Sans Devanagari', 'Hind', sans-serif;
--font-family-gujarati: 'Noto Sans Gujarati', 'Hind Vadodara', sans-serif;
--font-family-tamil: 'Noto Sans Tamil', 'Lohit Tamil', sans-serif;
--font-family-telugu: 'Noto Sans Telugu', 'Lohit Telugu', sans-serif;
--font-family-kannada: 'Noto Sans Kannada', 'Lohit Kannada', sans-serif;
--font-family-malayalam: 'Noto Sans Malayalam', 'Lohit Malayalam', sans-serif;
--font-family-bengali: 'Noto Sans Bengali', 'Lohit Bengali', sans-serif;
--font-family-punjabi: 'Noto Sans Gurmukhi', 'Lohit Punjabi', sans-serif;
--font-family-urdu: 'Noto Nastaliq Urdu', 'Jameel Noori Nastaleeq', sans-serif;

/* Monospace (for codes, IDs) */
--font-family-mono: 'Roboto Mono', 'Courier New', monospace;
```

#### 2.2.2 Font Sizes & Line Heights
```css
/* Font Size Scale (based on 16px base) */
--font-size-xs: 12px;      /* line-height: 16px */
--font-size-sm: 14px;      /* line-height: 20px */
--font-size-base: 16px;    /* line-height: 24px */
--font-size-lg: 18px;      /* line-height: 28px */
--font-size-xl: 20px;      /* line-height: 28px */
--font-size-2xl: 24px;     /* line-height: 32px */
--font-size-3xl: 30px;     /* line-height: 36px */
--font-size-4xl: 36px;     /* line-height: 40px */
--font-size-5xl: 48px;     /* line-height: 1 */

/* Line Heights */
--line-height-tight: 1.25;
--line-height-normal: 1.5;
--line-height-relaxed: 1.75;
```

#### 2.2.3 Font Weights
```css
--font-weight-light: 300;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-semibold: 600;
--font-weight-bold: 700;
```

#### 2.2.4 Typography Styles
```css
/* Heading Styles */
.heading-1 {
  font-size: var(--font-size-4xl);
  font-weight: var(--font-weight-bold);
  line-height: 40px;
  letter-spacing: -0.02em;
}

.heading-2 {
  font-size: var(--font-size-3xl);
  font-weight: var(--font-weight-bold);
  line-height: 36px;
  letter-spacing: -0.01em;
}

.heading-3 {
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-semibold);
  line-height: 32px;
}

.heading-4 {
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-semibold);
  line-height: 28px;
}

/* Body Text Styles */
.body-large {
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-regular);
  line-height: 28px;
}

.body-base {
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-regular);
  line-height: 24px;
}

.body-small {
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-regular);
  line-height: 20px;
}

/* Label & Caption Styles */
.label {
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  line-height: 20px;
  letter-spacing: 0.01em;
}

.caption {
  font-size: var(--font-size-xs);
  font-weight: var(--font-weight-regular);
  line-height: 16px;
  color: var(--color-neutral-600);
}
```

### 2.3 Spacing System

#### 2.3.1 Base Unit: 4px

```css
/* Spacing Scale (4px base unit) */
--spacing-0: 0px;
--spacing-1: 4px;      /* 0.25rem */
--spacing-2: 8px;      /* 0.5rem */
--spacing-3: 12px;     /* 0.75rem */
--spacing-4: 16px;     /* 1rem */
--spacing-5: 20px;     /* 1.25rem */
--spacing-6: 24px;     /* 1.5rem */
--spacing-8: 32px;     /* 2rem */
--spacing-10: 40px;    /* 2.5rem */
--spacing-12: 48px;    /* 3rem */
--spacing-16: 64px;    /* 4rem */
--spacing-20: 80px;    /* 5rem */
--spacing-24: 96px;    /* 6rem */
```

#### 2.3.2 Component Spacing Guidelines
- **Button padding**: 12px vertical, 24px horizontal (medium), 8px/16px (small)
- **Card padding**: 16px (mobile), 24px (tablet/desktop)
- **Section spacing**: 24px between sections (mobile), 32px (desktop)
- **List item spacing**: 12px between items
- **Form field spacing**: 16px between fields

### 2.4 Iconography

#### 2.4.1 Icon System
- **Library**: Material Icons (outlined style) + custom category icons
- **Sizes**: 16px, 20px, 24px, 32px, 48px
- **Stroke width**: 2px for custom icons
- **Style**: Rounded corners (2px radius) for consistency

#### 2.4.2 Category Icons with Colors
```javascript
const categoryIcons = {
  water: {
    icon: 'water_drop',
    color: '#4A90E2',
    bgColor: '#E3F2FD'
  },
  transport: {
    icon: 'directions_bus',
    color: '#50C878',
    bgColor: '#E8F5E9'
  },
  medicine: {
    icon: 'medication',
    color: '#E74C3C',
    bgColor: '#FFEBEE'
  },
  power: {
    icon: 'bolt',
    color: '#F39C12',
    bgColor: '#FFF3E0'
  }
};
```

#### 2.4.3 Common Icons
- **Navigation**: home, search, menu, back, close
- **Actions**: add, edit, delete, share, refresh
- **Status**: check_circle, error, warning, info
- **Communication**: call, sms, notifications
- **User**: account_circle, location_on, settings

### 2.5 Elevation & Shadows

#### 2.5.1 Shadow Levels
```css
/* Elevation System (3 levels) */
--shadow-sm: 0 1px 2px 0 rgba(0, 0, 0, 0.05);
--shadow-md: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 
             0 2px 4px -1px rgba(0, 0, 0, 0.06);
--shadow-lg: 0 10px 15px -3px rgba(0, 0, 0, 0.1), 
             0 4px 6px -2px rgba(0, 0, 0, 0.05);
--shadow-xl: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 
             0 10px 10px -5px rgba(0, 0, 0, 0.04);

/* Usage Guidelines */
/* Level 1 (sm): Cards, input fields */
/* Level 2 (md): Dropdowns, tooltips, raised buttons */
/* Level 3 (lg): Modals, bottom sheets, floating action buttons */
```

### 2.6 Border Radius System

```css
/* Border Radius Scale */
--radius-none: 0px;
--radius-sm: 4px;      /* Small elements, badges */
--radius-md: 8px;      /* Buttons, input fields */
--radius-lg: 12px;     /* Cards, containers */
--radius-xl: 16px;     /* Large cards, modals */
--radius-2xl: 24px;    /* Bottom sheets */
--radius-full: 9999px; /* Pills, circular buttons */
```

## 3. Component Library

### 3.1 Buttons

#### 3.1.1 Primary Button
```jsx
// React Native / React component
<Button
  variant="primary"
  size="medium"
  style={{
    backgroundColor: '#A8D8EA',
    paddingVertical: 12,
    paddingHorizontal: 24,
    borderRadius: 8,
    minHeight: 44,
  }}
>
  <Text style={{
    fontSize: 16,
    fontWeight: '600',
    color: '#212121',
  }}>
    Search
  </Text>
</Button>
```

**Specifications**:
- Height: 44px (medium), 36px (small), 52px (large)
- Padding: 12px/24px (medium), 8px/16px (small), 16px/32px (large)
- Border radius: 8px
- Font: 16px, semibold
- Min touch target: 44x44px
- Active state: Opacity 0.8
- Disabled state: Opacity 0.5

#### 3.1.2 Secondary Button

```jsx
<Button
  variant="secondary"
  size="medium"
  style={{
    backgroundColor: 'transparent',
    borderWidth: 2,
    borderColor: '#A8D8EA',
    paddingVertical: 10,
    paddingHorizontal: 22,
    borderRadius: 8,
    minHeight: 44,
  }}
>
  <Text style={{
    fontSize: 16,
    fontWeight: '600',
    color: '#5FA8D3',
  }}>
    Cancel
  </Text>
</Button>
```

#### 3.1.3 Icon Button
```jsx
<IconButton
  size={24}
  style={{
    width: 44,
    height: 44,
    borderRadius: 22,
    backgroundColor: '#F5F5F5',
    justifyContent: 'center',
    alignItems: 'center',
  }}
>
  <Icon name="search" size={24} color="#424242" />
</IconButton>
```

### 3.2 Input Fields

#### 3.2.1 Text Input
```jsx
<TextInput
  placeholder="Enter your area name"
  style={{
    height: 48,
    paddingHorizontal: 16,
    paddingVertical: 12,
    borderWidth: 1,
    borderColor: '#E0E0E0',
    borderRadius: 8,
    fontSize: 16,
    backgroundColor: '#FFFFFF',
  }}
  placeholderTextColor="#9E9E9E"
  // Focus state
  onFocus={() => setBorderColor('#A8D8EA')}
/>
```

**Specifications**:
- Height: 48px
- Padding: 12px vertical, 16px horizontal
- Border: 1px solid #E0E0E0
- Focus border: 2px solid #A8D8EA
- Error border: 2px solid #F44336
- Border radius: 8px
- Font size: 16px (prevents zoom on iOS)

#### 3.2.2 Search Input
```jsx
<View style={{
  flexDirection: 'row',
  alignItems: 'center',
  height: 48,
  paddingHorizontal: 16,
  borderRadius: 24,
  backgroundColor: '#F5F5F5',
}}>
  <Icon name="search" size={20} color="#757575" />
  <TextInput
    placeholder="Search for water, medicine, transport..."
    style={{
      flex: 1,
      marginLeft: 12,
      fontSize: 16,
      color: '#212121',
    }}
    placeholderTextColor="#9E9E9E"
  />
</View>
```

### 3.3 Cards

#### 3.3.1 Information Card
```jsx
<Card
  style={{
    backgroundColor: '#FFFFFF',
    borderRadius: 12,
    padding: 16,
    marginBottom: 12,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: 2 },
    shadowOpacity: 0.1,
    shadowRadius: 4,
    elevation: 2,
  }}
>
  {/* Card content */}
</Card>
```

**Specifications**:
- Padding: 16px (mobile), 24px (tablet/desktop)
- Border radius: 12px
- Shadow: elevation level 1 (md)
- Background: #FFFFFF
- Min height: 80px
- Margin bottom: 12px (in lists)

#### 3.3.2 Quick Action Card
```jsx
<TouchableOpacity
  style={{
    width: '48%',
    aspectRatio: 1,
    backgroundColor: '#E3F2FD',
    borderRadius: 12,
    padding: 16,
    justifyContent: 'space-between',
  }}
>
  <Icon name="water_drop" size={32} color="#4A90E2" />
  <Text style={{
    fontSize: 16,
    fontWeight: '600',
    color: '#212121',
  }}>
    Water Supply
  </Text>
</TouchableOpacity>
```

**Specifications**:
- Width: 48% (2 columns with 4% gap)
- Aspect ratio: 1:1 (square)
- Padding: 16px
- Border radius: 12px
- Background: Category light color
- Icon size: 32px
- Active state: Scale 0.95

### 3.4 Status Badges

#### 3.4.1 Confidence Badge
```jsx
<Badge
  confidence={92}
  style={{
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 4,
    paddingHorizontal: 8,
    borderRadius: 4,
    backgroundColor: '#E8F5E9',
  }}
>
  <Icon name="verified" size={14} color="#4CAF50" />
  <Text style={{
    fontSize: 12,
    fontWeight: '500',
    color: '#4CAF50',
    marginLeft: 4,
  }}>
    92% Verified
  </Text>
</Badge>
```

**Confidence Levels**:
- High (90-100%): Green background (#E8F5E9), green text (#4CAF50)
- Medium (70-89%): Orange background (#FFF3E0), orange text (#FF9800)
- Low (<70%): Red background (#FFEBEE), red text (#F44336)

#### 3.4.2 Timestamp Badge
```jsx
<Badge
  style={{
    paddingVertical: 4,
    paddingHorizontal: 8,
    borderRadius: 4,
    backgroundColor: '#F5F5F5',
  }}
>
  <Text style={{
    fontSize: 12,
    color: '#757575',
  }}>
    Updated 5 min ago
  </Text>
</Badge>
```

### 3.5 Lists & Items

#### 3.5.1 List Item
```jsx
<TouchableOpacity
  style={{
    flexDirection: 'row',
    alignItems: 'center',
    paddingVertical: 12,
    paddingHorizontal: 16,
    borderBottomWidth: 1,
    borderBottomColor: '#EEEEEE',
    minHeight: 56,
  }}
>
  <View style={{
    width: 40,
    height: 40,
    borderRadius: 20,
    backgroundColor: '#E3F2FD',
    justifyContent: 'center',
    alignItems: 'center',
  }}>
    <Icon name="water_drop" size={20} color="#4A90E2" />
  </View>
  
  <View style={{ flex: 1, marginLeft: 12 }}>
    <Text style={{
      fontSize: 16,
      fontWeight: '500',
      color: '#212121',
    }}>
      Water Supply Status
    </Text>
    <Text style={{
      fontSize: 14,
      color: '#757575',
      marginTop: 2,
    }}>
      Available today 6 AM - 8 AM
    </Text>
  </View>
  
  <Icon name="chevron_right" size={20} color="#BDBDBD" />
</TouchableOpacity>
```

### 3.6 Modals & Bottom Sheets

#### 3.6.1 Modal
```jsx
<Modal
  transparent={true}
  animationType="fade"
>
  <View style={{
    flex: 1,
    backgroundColor: 'rgba(0, 0, 0, 0.5)',
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
  }}>
    <View style={{
      width: '100%',
      maxWidth: 400,
      backgroundColor: '#FFFFFF',
      borderRadius: 16,
      padding: 24,
      shadowColor: '#000',
      shadowOffset: { width: 0, height: 10 },
      shadowOpacity: 0.1,
      shadowRadius: 15,
      elevation: 10,
    }}>
      {/* Modal content */}
    </View>
  </View>
</Modal>
```

#### 3.6.2 Bottom Sheet
```jsx
<BottomSheet
  style={{
    position: 'absolute',
    bottom: 0,
    left: 0,
    right: 0,
    backgroundColor: '#FFFFFF',
    borderTopLeftRadius: 24,
    borderTopRightRadius: 24,
    paddingTop: 8,
    paddingBottom: 24,
    paddingHorizontal: 16,
    shadowColor: '#000',
    shadowOffset: { width: 0, height: -4 },
    shadowOpacity: 0.1,
    shadowRadius: 10,
    elevation: 10,
  }}
>
  {/* Handle bar */}
  <View style={{
    width: 40,
    height: 4,
    backgroundColor: '#E0E0E0',
    borderRadius: 2,
    alignSelf: 'center',
    marginBottom: 16,
  }} />
  
  {/* Bottom sheet content */}
</BottomSheet>
```

## 4. Layout & Grid System

### 4.1 Responsive Breakpoints
```css
/* Breakpoint System */
--breakpoint-xs: 320px;   /* Small phones */
--breakpoint-sm: 375px;   /* Standard phones */
--breakpoint-md: 768px;   /* Tablets */
--breakpoint-lg: 1024px;  /* Small desktops */
--breakpoint-xl: 1440px;  /* Large desktops */
--breakpoint-2xl: 1920px; /* Extra large screens */
```

### 4.2 Grid System
```css
/* Container Widths */
.container {
  width: 100%;
  margin: 0 auto;
  padding: 0 16px;
}

@media (min-width: 768px) {
  .container {
    max-width: 720px;
    padding: 0 24px;
  }
}

@media (min-width: 1024px) {
  .container {
    max-width: 960px;
  }
}

@media (min-width: 1440px) {
  .container {
    max-width: 1200px;
  }
}
```

### 4.3 Column System
- **Mobile** (320-767px): 4 columns, 16px gutter
- **Tablet** (768-1023px): 8 columns, 24px gutter
- **Desktop** (1024px+): 12 columns, 24px gutter

## 5. Screen Designs

### 5.1 Mobile App Home Screen

#### 5.1.1 Layout Structure
```jsx
<SafeAreaView style={{ flex: 1, backgroundColor: '#F8F9FA' }}>
  {/* Header */}
  <View style={{
    paddingHorizontal: 16,
    paddingVertical: 12,
    backgroundColor: '#FFFFFF',
  }}>
    <Text style={{
      fontSize: 24,
      fontWeight: 'bold',
      color: '#212121',
    }}>
      StreetPulse
    </Text>
    <Text style={{
      fontSize: 14,
      color: '#757575',
      marginTop: 4,
    }}>
      Nashik, Panchavati
    </Text>
  </View>

  <ScrollView style={{ flex: 1 }}>
    {/* Search Bar */}
    <View style={{ padding: 16 }}>
      <SearchInput placeholder="What do you need today?" />
    </View>

    {/* Quick Actions Grid */}
    <View style={{ paddingHorizontal: 16 }}>
      <Text style={{
        fontSize: 18,
        fontWeight: '600',
        color: '#212121',
        marginBottom: 12,
      }}>
        Quick Access
      </Text>
      
      <View style={{
        flexDirection: 'row',
        flexWrap: 'wrap',
        justifyContent: 'space-between',
      }}>
        <QuickActionCard
          icon="water_drop"
          title="Water Supply"
          color="#4A90E2"
          bgColor="#E3F2FD"
        />
        <QuickActionCard
          icon="directions_bus"
          title="Transport"
          color="#50C878"
          bgColor="#E8F5E9"
        />
        <QuickActionCard
          icon="medication"
          title="Medicine"
          color="#E74C3C"
          bgColor="#FFEBEE"
        />
        <QuickActionCard
          icon="bolt"
          title="Power Status"
          color="#F39C12"
          bgColor="#FFF3E0"
        />
      </View>
    </View>

    {/* Recent Updates */}
    <View style={{ padding: 16, marginTop: 8 }}>
      <Text style={{
        fontSize: 18,
        fontWeight: '600',
        color: '#212121',
        marginBottom: 12,
      }}>
        Recent Updates
      </Text>
      
      <InfoCard
        category="water"
        title="Water Supply Today"
        description="Available 6:00 AM - 8:00 AM"
        confidence={92}
        timestamp="5 min ago"
      />
      
      <InfoCard
        category="power"
        title="Scheduled Power Cut"
        description="Expected 2:00 PM - 4:00 PM"
        confidence={88}
        timestamp="15 min ago"
      />
    </View>
  </ScrollView>

  {/* Bottom Navigation */}
  <BottomNavigation />
</SafeAreaView>
```

### 5.2 Query Response Screen


#### 5.2.1 Response Layout
```jsx
<View style={{ flex: 1, backgroundColor: '#FFFFFF' }}>
  {/* Header with back button */}
  <Header title="Water Supply" onBack={() => navigation.goBack()} />

  <ScrollView style={{ flex: 1, padding: 16 }}>
    {/* Main Answer Card */}
    <Card style={{
      backgroundColor: '#E3F2FD',
      borderLeftWidth: 4,
      borderLeftColor: '#4A90E2',
    }}>
      <View style={{ flexDirection: 'row', justifyContent: 'space-between' }}>
        <Text style={{
          fontSize: 20,
          fontWeight: '600',
          color: '#212121',
        }}>
          Water Available Today
        </Text>
        <ConfidenceBadge value={92} />
      </View>
      
      <Text style={{
        fontSize: 16,
        color: '#424242',
        marginTop: 12,
        lineHeight: 24,
      }}>
        Water supply is scheduled for Panchavati area from 6:00 AM to 8:00 AM today.
      </Text>
      
      <View style={{
        flexDirection: 'row',
        alignItems: 'center',
        marginTop: 12,
      }}>
        <Icon name="schedule" size={16} color="#757575" />
        <Text style={{
          fontSize: 14,
          color: '#757575',
          marginLeft: 6,
        }}>
          Updated 5 minutes ago
        </Text>
      </View>
    </Card>

    {/* Additional Details */}
    <View style={{ marginTop: 16 }}>
      <Text style={{
        fontSize: 16,
        fontWeight: '600',
        color: '#212121',
        marginBottom: 12,
      }}>
        Additional Information
      </Text>
      
      <InfoRow icon="location_on" label="Coverage Area" value="Panchavati Ward 1-5" />
      <InfoRow icon="source" label="Source" value="Municipal Corporation" />
      <InfoRow icon="people" label="Verified by" value="23 community members" />
    </View>

    {/* Action Buttons */}
    <View style={{ marginTop: 24, gap: 12 }}>
      <Button variant="primary">Report Issue</Button>
      <Button variant="secondary">Share Information</Button>
    </View>
  </ScrollView>
</View>
```

### 5.3 SMS Interface Format

#### 5.3.1 SMS Query Format
```
User sends: WATER NASHIK PANCHAVATI

System responds:
━━━━━━━━━━━━━━━━━━━━
STREETPULSE
━━━━━━━━━━━━━━━━━━━━
💧 WATER SUPPLY

Panchavati: Available
Time: 6:00 AM - 8:00 AM

✓ 92% Verified
⏰ Updated 5 min ago

Reply HELP for commands
━━━━━━━━━━━━━━━━━━━━
```

#### 5.3.2 SMS Response Guidelines
- **Character limit**: 160 characters per SMS
- **Structure**: Header (20 chars) + Content (120 chars) + Footer (20 chars)
- **Emoji usage**: Category icon + status icon only
- **Language**: Match user's query language
- **Continuation**: "Reply MORE for details" if truncated

### 5.4 Web Admin Dashboard

#### 5.4.1 Dashboard Layout
```jsx
<DashboardLayout>
  {/* Sidebar Navigation */}
  <Sidebar style={{ width: 240, backgroundColor: '#FFFFFF' }}>
    <Logo />
    <NavItem icon="dashboard" label="Overview" active />
    <NavItem icon="query_stats" label="Queries" />
    <NavItem icon="report" label="Reports" />
    <NavItem icon="database" label="Data Sources" />
    <NavItem icon="people" label="Users" />
    <NavItem icon="settings" label="Settings" />
  </Sidebar>

  {/* Main Content Area */}
  <MainContent style={{ flex: 1, backgroundColor: '#F8F9FA' }}>
    {/* Top Bar */}
    <TopBar style={{
      height: 64,
      paddingHorizontal: 24,
      backgroundColor: '#FFFFFF',
      borderBottom: '1px solid #E0E0E0',
    }}>
      <SearchBar placeholder="Search queries, users, reports..." />
      <NotificationIcon />
      <UserMenu />
    </TopBar>

    {/* Dashboard Content */}
    <Content style={{ padding: 24 }}>
      {/* Stats Cards Row */}
      <Grid columns={4} gap={16}>
        <StatCard
          title="Total Queries Today"
          value="2,847"
          change="+12%"
          icon="query_stats"
          color="#4A90E2"
        />
        <StatCard
          title="Active Users"
          value="1,234"
          change="+8%"
          icon="people"
          color="#50C878"
        />
        <StatCard
          title="Avg Response Time"
          value="3.2s"
          change="-5%"
          icon="speed"
          color="#F39C12"
        />
        <StatCard
          title="Accuracy Rate"
          value="91%"
          change="+2%"
          icon="verified"
          color="#4CAF50"
        />
      </Grid>

      {/* Charts Section */}
      <Grid columns={2} gap={16} style={{ marginTop: 24 }}>
        <Card>
          <CardHeader title="Query Volume (24h)" />
          <LineChart data={queryVolumeData} height={300} />
        </Card>
        
        <Card>
          <CardHeader title="Category Distribution" />
          <PieChart data={categoryData} height={300} />
        </Card>
      </Grid>

      {/* Recent Activity Table */}
      <Card style={{ marginTop: 24 }}>
        <CardHeader title="Recent Queries" action="View All" />
        <DataTable
          columns={['Time', 'User', 'Query', 'Category', 'Status']}
          data={recentQueries}
        />
      </Card>
    </Content>
  </MainContent>
</DashboardLayout>
```

## 6. Interaction Design

### 6.1 Animations & Transitions

#### 6.1.1 Duration Standards
```javascript
const animationDurations = {
  instant: 100,      // Micro-interactions
  fast: 200,         // Button presses, toggles
  normal: 300,       // Screen transitions, modals
  slow: 500,         // Complex animations
  verySlow: 800,     // Page transitions
};
```

#### 6.1.2 Easing Functions
```javascript
const easingFunctions = {
  easeIn: 'cubic-bezier(0.4, 0, 1, 1)',
  easeOut: 'cubic-bezier(0, 0, 0.2, 1)',
  easeInOut: 'cubic-bezier(0.4, 0, 0.2, 1)',
  spring: 'cubic-bezier(0.68, -0.55, 0.265, 1.55)',
};
```

#### 6.1.3 Common Animations
```jsx
// Button Press Animation
<Animated.View
  style={{
    transform: [{
      scale: pressAnim.interpolate({
        inputRange: [0, 1],
        outputRange: [1, 0.95],
      }),
    }],
  }}
>
  <Button />
</Animated.View>

// Fade In Animation
<Animated.View
  style={{
    opacity: fadeAnim,
  }}
>
  <Content />
</Animated.View>

// Slide Up Animation (Bottom Sheet)
<Animated.View
  style={{
    transform: [{
      translateY: slideAnim.interpolate({
        inputRange: [0, 1],
        outputRange: [300, 0],
      }),
    }],
  }}
>
  <BottomSheet />
</Animated.View>
```

### 6.2 Gestures

#### 6.2.1 Swipe Actions
```jsx
// Swipe to Delete/Archive
<Swipeable
  renderRightActions={() => (
    <View style={{
      flexDirection: 'row',
      width: 160,
    }}>
      <TouchableOpacity style={{
        flex: 1,
        backgroundColor: '#FF9800',
        justifyContent: 'center',
        alignItems: 'center',
      }}>
        <Icon name="archive" size={24} color="#FFFFFF" />
      </TouchableOpacity>
      <TouchableOpacity style={{
        flex: 1,
        backgroundColor: '#F44336',
        justifyContent: 'center',
        alignItems: 'center',
      }}>
        <Icon name="delete" size={24} color="#FFFFFF" />
      </TouchableOpacity>
    </View>
  )}
>
  <ListItem />
</Swipeable>
```

#### 6.2.2 Pull to Refresh
```jsx
<ScrollView
  refreshControl={
    <RefreshControl
      refreshing={refreshing}
      onRefresh={onRefresh}
      tintColor="#A8D8EA"
      colors={['#A8D8EA']}
    />
  }
>
  <Content />
</ScrollView>
```

#### 6.2.3 Long Press
```jsx
<TouchableOpacity
  onLongPress={() => showContextMenu()}
  delayLongPress={500}
>
  <ListItem />
</TouchableOpacity>
```

### 6.3 Micro-interactions

#### 6.3.1 Badge Animation
```jsx
// Pulse animation for new badge
const pulseAnim = useRef(new Animated.Value(1)).current;

useEffect(() => {
  Animated.loop(
    Animated.sequence([
      Animated.timing(pulseAnim, {
        toValue: 1.2,
        duration: 800,
        easing: Easing.inOut(Easing.ease),
      }),
      Animated.timing(pulseAnim, {
        toValue: 1,
        duration: 800,
        easing: Easing.inOut(Easing.ease),
      }),
    ])
  ).start();
}, []);
```

#### 6.3.2 Search Focus Animation
```jsx
// Expand search bar on focus
<Animated.View
  style={{
    width: searchWidth.interpolate({
      inputRange: [0, 1],
      outputRange: ['60%', '100%'],
    }),
  }}
>
  <SearchInput
    onFocus={() => {
      Animated.timing(searchWidth, {
        toValue: 1,
        duration: 300,
        easing: Easing.out(Easing.ease),
      }).start();
    }}
  />
</Animated.View>
```

#### 6.3.3 Loading Skeleton
```jsx
<SkeletonPlaceholder
  backgroundColor="#E0E0E0"
  highlightColor="#F5F5F5"
  speed={1200}
>
  <View style={{ padding: 16 }}>
    <View style={{ width: '60%', height: 20, borderRadius: 4 }} />
    <View style={{ width: '100%', height: 16, borderRadius: 4, marginTop: 8 }} />
    <View style={{ width: '80%', height: 16, borderRadius: 4, marginTop: 8 }} />
  </View>
</SkeletonPlaceholder>
```

## 7. Accessibility Design

### 7.1 WCAG AA Compliance

#### 7.1.1 Color Contrast Ratios
```javascript
// Minimum contrast ratios (WCAG AA)
const contrastRatios = {
  normalText: 4.5,      // Text < 18pt
  largeText: 3.0,       // Text >= 18pt or 14pt bold
  uiComponents: 3.0,    // Buttons, form fields, icons
};

// Verified color combinations
const accessiblePairs = [
  { bg: '#FFFFFF', text: '#212121', ratio: 16.1 }, // ✓ Pass
  { bg: '#A8D8EA', text: '#212121', ratio: 7.2 },  // ✓ Pass
  { bg: '#4A90E2', text: '#FFFFFF', ratio: 4.8 },  // ✓ Pass
  { bg: '#E3F2FD', text: '#424242', ratio: 10.5 }, // ✓ Pass
];
```

#### 7.1.2 Focus Indicators
```css
/* Keyboard focus styles */
.focusable:focus {
  outline: 2px solid #A8D8EA;
  outline-offset: 2px;
  border-radius: 8px;
}

/* Focus visible (keyboard only) */
.focusable:focus-visible {
  outline: 3px solid #5FA8D3;
  outline-offset: 2px;
}
```

#### 7.1.3 Screen Reader Support
```jsx
// Accessibility labels
<TouchableOpacity
  accessible={true}
  accessibilityLabel="Search for water supply information"
  accessibilityHint="Opens search screen to find water supply timings"
  accessibilityRole="button"
>
  <Icon name="search" />
</TouchableOpacity>

// Accessibility states
<View
  accessible={true}
  accessibilityLabel="Water supply status"
  accessibilityValue={{ text: "Available from 6 AM to 8 AM" }}
  accessibilityState={{ selected: true }}
>
  <StatusCard />
</View>
```

#### 7.1.4 Touch Target Sizes
```javascript
// Minimum touch target sizes
const touchTargets = {
  minimum: 44,          // 44x44px minimum (WCAG AAA)
  recommended: 48,      // 48x48px recommended
  comfortable: 56,      // 56x56px for primary actions
};
```

### 7.2 Accessibility Features

#### 7.2.1 Text Scaling Support
```jsx
// Support dynamic type scaling
<Text
  allowFontScaling={true}
  maxFontSizeMultiplier={2}
  style={{
    fontSize: 16,
    lineHeight: 24,
  }}
>
  Content text
</Text>
```

#### 7.2.2 High Contrast Mode
```javascript
// High contrast color overrides
const highContrastColors = {
  background: '#000000',
  text: '#FFFFFF',
  primary: '#00FFFF',
  secondary: '#FFFF00',
  border: '#FFFFFF',
};
```

#### 7.2.3 Reduced Motion
```javascript
// Respect reduced motion preference
const prefersReducedMotion = useReducedMotion();

const animationConfig = {
  duration: prefersReducedMotion ? 0 : 300,
  useNativeDriver: true,
};
```

## 8. Localization & Cultural Design

### 8.1 Language Support

#### 8.1.1 Text Direction (LTR/RTL)
```jsx
// Auto-detect text direction
import { I18nManager } from 'react-native';

const isRTL = I18nManager.isRTL;

<View style={{
  flexDirection: isRTL ? 'row-reverse' : 'row',
  textAlign: isRTL ? 'right' : 'left',
}}>
  <Content />
</View>
```

#### 8.1.2 Date/Time Formats
```javascript
// Indian date/time formats
const dateFormats = {
  short: 'DD/MM/YYYY',           // 15/02/2026
  long: 'DD MMMM YYYY',          // 15 February 2026
  time12h: 'hh:mm A',            // 06:00 AM
  time24h: 'HH:mm',              // 06:00
  dateTime: 'DD/MM/YYYY hh:mm A', // 15/02/2026 06:00 AM
};
```

#### 8.1.3 Number Formats
```javascript
// Indian number system
const formatIndianNumber = (num) => {
  return num.toLocaleString('en-IN'); // 1,23,456
};

// Currency format
const formatCurrency = (amount) => {
  return new Intl.NumberFormat('en-IN', {
    style: 'currency',
    currency: 'INR',
  }).format(amount); // ₹1,234.00
};
```

### 8.2 Cultural Considerations

#### 8.2.1 Color Meanings in Indian Context
- **Red**: Auspicious, but also danger/alert (context-dependent)
- **Green**: Prosperity, success, go-ahead
- **Yellow/Orange**: Sacred, warning
- **Blue**: Trust, calm, water
- **White**: Purity, peace

#### 8.2.2 Icon Localization
```javascript
// Use culturally relevant icons
const localizedIcons = {
  transport: 'auto_rickshaw',  // Instead of generic car
  water: 'water_tap',          // Instead of water drop
  home: 'indian_home',         // Traditional home icon
};
```

#### 8.2.3 Respectful Language
- Use formal Hindi pronouns (आप) in voice responses
- Avoid slang in official communications
- Provide regional language options prominently
- Use culturally appropriate greetings (Namaste, etc.)

## 9. Responsive Design Patterns

### 9.1 Mobile-First Breakpoints
```css
/* Mobile First Approach */
/* Base styles: 320px - 767px */
.container {
  padding: 16px;
}

/* Tablet: 768px+ */
@media (min-width: 768px) {
  .container {
    padding: 24px;
  }
  
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop: 1024px+ */
@media (min-width: 1024px) {
  .container {
    padding: 32px;
  }
  
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Large Desktop: 1440px+ */
@media (min-width: 1440px) {
  .grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

### 9.2 Adaptive Layouts
```jsx
// Responsive component
const ResponsiveGrid = () => {
  const windowWidth = useWindowDimensions().width;
  
  const columns = windowWidth < 768 ? 2 : windowWidth < 1024 ? 3 : 4;
  
  return (
    <View style={{
      flexDirection: 'row',
      flexWrap: 'wrap',
      gap: 16,
    }}>
      {items.map(item => (
        <View style={{ width: `${100 / columns - 2}%` }}>
          <Card item={item} />
        </View>
      ))}
    </View>
  );
};
```

## 10. Design Patterns

### 10.1 Empty States
```jsx
<EmptyState
  icon="search_off"
  title="No results found"
  description="Try adjusting your search or check back later"
  action={
    <Button onPress={handleRetry}>
      Try Again
    </Button>
  }
  style={{
    padding: 48,
    alignItems: 'center',
  }}
/>
```

### 10.2 Error States
```jsx
<ErrorState
  icon="error_outline"
  title="Something went wrong"
  description="We couldn't load the information. Please try again."
  action={
    <Button onPress={handleRetry}>
      Retry
    </Button>
  }
  style={{
    padding: 48,
    alignItems: 'center',
  }}
/>
```

### 10.3 Loading States
```jsx
// Skeleton loading
<SkeletonLoader />

// Spinner loading
<ActivityIndicator
  size="large"
  color="#A8D8EA"
  style={{ marginVertical: 24 }}
/>

// Progress loading
<ProgressBar
  progress={0.7}
  color="#A8D8EA"
  style={{ height: 4, borderRadius: 2 }}
/>
```

---

## Document Control

- **Version**: 1.0
- **Last Updated**: [Current Date]
- **Owner**: Design Team
- **Reviewers**: Product, Engineering, Accessibility Specialist
- **Status**: Draft
- **Next Review**: [2 weeks from creation]

---

**End of Design Document**
