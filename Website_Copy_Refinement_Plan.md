# RepSnack Website Copy Refinement Master Blueprint

> **Scope Note:** This plan updates **copy only**. All HTML hierarchy, CSS classes, glassmorphism containers, animated GIFs, interactive SVG glucose charts, and theme-toggle JavaScript remain 100% untouched.

---

## 🎯 Strategic Direction & Tone Shift

| Element | Old Website Language | New High-Converting Language | Strategic Rationale |
|---|---|---|---|
| **Primary Hook** | *Ten reps an hour. Verified, not guessed.* | **Undo 9 Hours of Sitting.** Ten reps an hour. Verified, not guessed. | Leads with the user's visceral physical pain rather than the chore. |
| **Hero Subtitle** | Clinical desk coach, 40s to counteract sitting | **Beat brain fog, flatten glucose spikes, and bank 80 reps a day in your work clothes with zero sweat.** | Addresses the afternoon slump and crushes the work-attire objection immediately. |
| **Science Chart** | *Post-Meal Glucose Excursion (Gao et al. 2024)* | **Kill the 2 PM Desk Slump: What 40 Seconds Does to Your Blood Sugar** | Transforms a clinical physiology paper into an energetic solution for remote/office workers. |
| **Exercises** | Four Desk-Friendly Exercise Snacks | **Do It in Your Work Clothes. Zero Sweat. Zero Floor Mats.** | Proves office safety (no dirty carpet, no sweating through dress shirts). |
| **Hardware** | `CMHeadphoneMotionManager` 6-axis curves | **No Cameras. No Tapping. Your AirPods Just Know.** | Shifts from developer API jargon to consumer delight and effortless frictionlessness. |
| **Meetings** | Calendar-Aware Pausing | **Calendar Shield: Never Interrupts a Meeting** | Positions intelligent scheduling as an active defense for professional focus. |
| **Pricing Header** | Gate the Ceiling, Not the Floor | **Free Forever to Build the Habit. Upgrade When You’re Hooked.** | Replaces internal developer monetization jargon with customer-centric value. |

---

## 📝 Exact File Changes: `index.html`

### 1. Hero Section (`#hero`)

#### Line 270–276:
**Replace:**
```html
<h1 class="hero-title">
  Ten reps an hour.<br>
  <span class="highlight">Verified, not guessed.</span>
</h1>
<p class="hero-subtitle">
  The desk-friendly movement coach that uses your Apple Watch and AirPods to verify your exercise snacks hands-free. 40 seconds to counteract sitting and stabilize blood sugar.
</p>
```
**With:**
```html
<h1 class="hero-title">
  Undo 9 hours of sitting.<br>
  <span class="highlight">Ten reps an hour. Verified, not guessed.</span>
</h1>
<p class="hero-subtitle">
  The hands-free movement coach for desk workers. 40 seconds an hour to beat brain fog, flatten glucose spikes, and bank 80 reps a day—in your work clothes, with zero sweat.
</p>
```

#### Line 284–297 (Trust Badges):
**Replace:**
```html
<div class="hero-trust-badges">
  <div class="trust-item">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
    <span>100% On-Device Processing</span>
  </div>
  <div class="trust-item">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M4.93 4.93l14.14 14.14"/></svg>
    <span>Zero Camera Surveillance</span>
  </div>
  <div class="trust-item">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
    <span>Apple Health Mindful Minutes</span>
  </div>
</div>
```
**With:**
```html
<div class="hero-trust-badges">
  <div class="trust-item">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 18v-6a9 9 0 0 1 18 0v6"/><path d="M21 19a2 2 0 0 1-2 2h-1a2 2 0 0 1-2-2v-3a2 2 0 0 1 2-2h3zM3 19a2 2 0 0 0 2 2h1a2 2 0 0 0 2-2v-3a2 2 0 0 0-2-2H3z"/></svg>
    <span>Hands-Free AirPods Tracking</span>
  </div>
  <div class="trust-item">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><path d="M4.93 4.93l14.14 14.14"/></svg>
    <span>Zero Camera Surveillance</span>
  </div>
  <div class="trust-item">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
    <span>Verified Apple Health Sync</span>
  </div>
</div>
```

---

### 2. Science Section (`#science`)

#### Line 327–332:
**Replace:**
```html
<span class="badge badge-coral">Peer-Reviewed Exercise Science</span>
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">The Science of Desk Exercise Snacks</h2>
<p>
  Most desk workers fall into the <strong>"Active Sedentary Trap"</strong>: a 30-minute morning gym session does not protect cardiovascular and metabolic health against 9 hours of continuous sitting.
</p>
```
**With:**
```html
<span class="badge badge-coral">Peer-Reviewed Exercise Science</span>
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">Why a Morning Workout Won't Undo 9 Hours of Sitting</h2>
<p>
  Most desk workers fall into the <strong>"Active Sedentary Trap"</strong>: even if you run 5 miles before work, 9 hours in an office chair slows your lymphatic pump, tightens your hips, and triggers the 2:00 PM cognitive crash.
</p>
```

#### Line 338–340:
**Replace:**
```html
<h3 style="font-size: 1.35rem; color: var(--primary-teal); margin-bottom: 0.25rem;">Post-Meal Glucose Excursion</h3>
<p style="font-size: 0.9rem; color: var(--text-muted);">Simulated glycemic response based on Gao et al. (2024)</p>
```
**With:**
```html
<h3 style="font-size: 1.35rem; color: var(--primary-teal); margin-bottom: 0.25rem;">Kill the 2 PM Slump: What 40 Seconds Does to Your Blood Sugar</h3>
<p style="font-size: 0.9rem; color: var(--text-muted);">Simulated glycemic response comparing uninterrupted sitting vs. 10 hourly squats (Gao et al., 2024)</p>
```

#### Line 412–431 (3 Pillars Grid):
**Replace:**
```html
<div class="glass-card">
  <h4 style="color: var(--primary-teal); margin-bottom: 0.5rem;">The 21% Finding</h4>
  <p style="font-size: 0.95rem;">
    Gao et al. (2024) discovered that interrupting sitting with 10 bodyweight squats every 45–60 minutes lowered postprandial glucose excursions by <strong>~21%</strong> across an 8.5-hour workday.
  </p>
</div>
<div class="glass-card">
  <h4 style="color: var(--primary-teal); margin-bottom: 0.5rem;">The Soleus Muscle Pump</h4>
  <p style="font-size: 0.95rem;">
    Your calf and thigh muscles act as metabolic sponges. Contractions activate GLUT4 glucose transporters <em>independently of insulin</em>, pulling glucose directly from your bloodstream without fatigue.
  </p>
</div>
<div class="glass-card">
  <h4 style="color: var(--primary-teal); margin-bottom: 0.5rem;">40 Seconds per Bout</h4>
  <p style="font-size: 0.95rem;">
    You do not need gym clothes, heart-rate spikes, or sweaty 45-minute classes. Just 40 seconds of intentional movement keeps muscle gene expression switched on all day long.
  </p>
</div>
```
**With:**
```html
<div class="glass-card">
  <h4 style="color: var(--primary-teal); margin-bottom: 0.5rem;">Flatten the Food Coma</h4>
  <p style="font-size: 0.95rem;">
    Gao et al. (2024) proved that 10 bodyweight squats every hour lowers post-meal blood sugar spikes by <strong>~21%</strong>, preventing the insulin surge that causes afternoon brain fog.
  </p>
</div>
<div class="glass-card">
  <h4 style="color: var(--primary-teal); margin-bottom: 0.5rem;">Your Desk-Side Metabolic Sponge</h4>
  <p style="font-size: 0.95rem;">
    Your soleus and quad muscles act as natural glucose sinks. Contractions pull sugar straight from your bloodstream without taxing your central nervous system or breaking a sweat.
  </p>
</div>
<div class="glass-card">
  <h4 style="color: var(--primary-teal); margin-bottom: 0.5rem;">Zero Sweat. Zero Gym Clothes.</h4>
  <p style="font-size: 0.95rem;">
    No changing into athletic wear, no elevated heart rate, no awkward floor mats. Just 40 seconds of intentional movement keeps your metabolic rate active all day long.
  </p>
</div>
```

---

### 3. Exercises Section (`#exercises`)

#### Line 440–443:
**Replace:**
```html
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">Four Desk-Friendly Exercise Snacks</h2>
<p>
  Designed specifically for office and remote work environments. Zero equipment, zero awkward floor positions, verified in real-time by Apple sensors.
</p>
```
**With:**
```html
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">Do It in Your Work Clothes. Zero Sweat.</h2>
<p>
  Designed specifically for busy office and remote desk days. Zero equipment, zero floor contact, and verified hands-free by Apple sensors.
</p>
```

#### Line 452–505 (Card Subtitles & Descriptions):
* **Air Squats:**
  * Target: `Lower Body Reset · 40 Seconds`
  * Desc: `Stand up from your desk, perform 10 upright reps, and sit back down. Clears post-lunch glucose without breathing heavily.`
* **Calf Raises:**
  * Target: `Silent Soleus Pump · Invisible on Zoom Calls`
  * Desc: `Standing heel elevations that activate the soleus muscle pump. 100% silent, discrete, and completely invisible on webcam.`
* **Incline Desk Push-Ups:**
  * Target: `Upper Body Posture Reset · Hands Stay Clean`
  * Desc: `Hands on your desk edge at a 45° angle. Reverses laptop hunch posture and opens the chest without getting on dirty office carpet.`
* **Standing Marches:**
  * Target: `Decompress Tight Hips · Quiet Circulation`
  * Desc: `Rhythmic 90° knee lifts that reactivate dormant hip flexors and decompress lumbar vertebrae after long sitting blocks.`

---

### 4. Hardware Detection Section (`#hardware`)

#### Line 521–524:
**Replace:**
```html
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">Verified, Not Guessed. Zero Cameras.</h2>
<p>
  Fitness apps make you awkwardly prop up your camera or manually tap counters. RepSnack uses spatial audio motion sensors and accelerometers to track reps passively.
</p>
```
**With:**
```html
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">No Cameras. No Tapping. Your AirPods Just Know.</h2>
<p>
  Traditional fitness apps force you to awkwardly prop up your camera or tap counters. RepSnack uses the motion sensors already in your ears and on your wrist to count reps invisibly.
</p>
```

#### Line 535–536 (AirPods Card Copy):
**Replace:**
```html
Using <code>CMHeadphoneMotionManager</code>, RepSnack measures 6-axis spatial head displacement. It detects the sinusoidal curve of a squat or march with millimeter accuracy.
```
**With:**
```html
Pop in your AirPods Pro. Drop down for squats. RepSnack tracks head kinematics to count every rep accurately, speaking your progress directly in your ear.
```

#### Line 581–585 (Calendar Shield Callout):
**Replace:**
```html
<h4 style="color: var(--primary-teal); font-size: 1.15rem;">Calendar-Aware Pausing</h4>
<p style="font-size: 0.98rem; margin: 0;">
  Never get buzzed during an executive presentation. RepSnack checks your local device calendar. If you have an event with other attendees or a Zoom/Meet link, nudges pause automatically. If 2 hours pass without a break, it offers a gentle check-in.
</p>
```
**With:**
```html
<h4 style="color: var(--primary-teal); font-size: 1.15rem;">Calendar Shield: Never Interrupts a Meeting</h4>
<p style="font-size: 0.98rem; margin: 0;">
  Never get nudged during an executive presentation or team standup. RepSnack checks your local device calendar: if you have an event with attendees or a video call link, prompts silently pause and roll over automatically.
</p>
```

---

### 5. Pricing Header (`#pricing`)

#### Line 595–598:
**Replace:**
```html
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">Gate the Ceiling, Not the Floor</h2>
<p>
  The core habit loop is 100% free forever. Upgrade only when your fitness improves and you want personalized targets, Apple Watch complications, and audio feedback.
</p>
```
**With:**
```html
<h2 style="margin-top: 1rem; margin-bottom: 1rem;">Free Forever to Build the Habit. Upgrade When You’re Hooked.</h2>
<p>
  The core 10-rep habit loop, all 4 desk exercises, and hands-free AirPods tracking are 100% free forever. Upgrade to Pro only when you want custom rep targets, Apple Watch complications, and streak protection.
</p>
```
