# Design #38 — DesignPro (Shiny Text Hero)

**Source:** User paste, batch 1, item 38 of 55 (originally numbered #41)

---

Create a full-screen hero section for a product design education platform called "DesignPro" with the following exact specifications:

## Background

Full-screen looping video background using this exact CloudFront URL: `https://d8j0ntlcm91z4.cloudfront.net/user_38xzZboKViGWJOttwIXH07lWA1P/hf_20260328_105406_16f4600d-7a92-4292-b96e-b19156c7830a.mp4`

Video should autoplay, loop, be muted, and play inline.

- Background color: black (#000000)

## Navigation Bar

- Logo: Circular design with a white border (2px), containing a smaller filled white circle inside, followed by "DesignPro" text
- Navigation links in a rounded pill container with gray-700 border: Home, About Us, Courses, Instructors, Testimonials, Blog, Contact us (with arrow icon)
- All nav links: white/80 opacity, hover to full white
- Font size: text-sm
- Mobile: Show hamburger menu icon on screens smaller than lg
- Max width: 7xl container with proper padding

## Content Layout

### Top Section (below nav)

- Two-column layout on large screens, stacked on mobile
- Left column: "We deliver transformative programs that empower emerging product designers with cutting-edge expertise and vision to thrive globally."
- Right column (right-aligned on lg+): "8000+ Talented Designers Launched !"
- Both paragraphs: white/80 opacity, text-sm on mobile, text-base on desktop

### Hero Section (center)

- Small uppercase text above heading: "Seats for Next Program Opening Soon" (white/80 opacity, text-xs on mobile, text-sm on desktop, tight tracking)
- Main heading with these exact specifications:
  - Line 1: "Become" in white, font-medium
  - Line 2: "Product Leader." with animated shiny gradient effect
  - Font sizes: text-5xl (mobile) scaling up to text-9xl (xl screens)
  - Line height: 0.85
  - Letter spacing: tracking-tighter

## ShinyText Component

- Use framer-motion for animation
- Base color: `#64CEFB` (light blue)
- Shine color: `#ffffff` (white)
- Animation speed: 3 seconds
- Gradient spread: 100 degrees
- Gradient should sweep across text continuously from left to right
- Use CSS gradient with `backgroundClip: text` and transparent text fill

## CTA Button

- Text: "Apply for Next Enrollment" with arrow icon (from lucide-react)
- Black background, hover: gray-900
- Rounded-full shape
- Padding: px-6 md:px-8, py-3 md:py-4
- Arrow should translate right on hover
- Group hover animation on arrow icon

## Typography

- Font family: Inter (sans-serif)
- All text colors: white/80 opacity for body text, full white for headings and hover states

## Technical Stack

- React + TypeScript
- Vite
- Tailwind CSS
- Framer Motion for animations
- Lucide React for icons

## Responsive Breakpoints

- Mobile-first design
- sm: 640px
- md: 768px
- lg: 1024px
- xl: 1280px

## Key CSS Details

- Container max-width: max-w-7xl with centered margins
- Section height: h-screen
- Video: absolute positioning, inset-0, object-cover
- Content: relative z-10 positioning to appear above video
- Smooth transitions on all interactive elements

Create the complete implementation including the ShinyText component with proper framer-motion animation logic.

---

**Notable signatures:**
- **ShinyText component** — gradient sweep across text with framer-motion driving backgroundPosition. Base color #64CEFB (light blue) + shine white #ffffff. 3s loop, 100° gradient spread.
- **Two-line headline with mixed treatment** — "Become" in plain white + "Product Leader." with shiny gradient effect. Color-as-emphasis on the value word.
- **Text-9xl (mobile) → text-9xl** — actually scaling from text-5xl to text-9xl. Top end is HUGE for a heading (text-9xl ≈ 128px).
- **Line height 0.85** — very tight, condensed visual block
- **Tracking-tighter** — letterspacing negative, premium feel
- **Concentric circle logo** — same primitive as Mindloop #26's logo
- **Pill container with gray-700 border** for nav — different from liquid-glass; harder border definition
- **"8000+ Talented Designers Launched !"** as social proof in hero — large number front-and-center
- **CloudFront video** confirms motionsites batch
- **Inter only** — single typeface, no display serif
- **"Apply for Next Enrollment" CTA** — application-as-action language (urgency without false scarcity)
